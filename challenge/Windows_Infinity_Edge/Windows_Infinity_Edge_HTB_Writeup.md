
# Window's Infinity Edge — HTB Write-up

**Difficulty:** Hard  
**Challenge type:** Network forensics / Windows post-exploitation  
**Capture:** `2019-11-12_21:00:30-EXT07.pcap`

## 1. Initial PCAP triage

The supplied ZIP contained one PCAP file. After extracting it, I checked the capture metadata and protocol statistics:

```bash
mkdir -p windows_infinity_edge
unzip -o a12c734e-d925-46d8-a9b0-44b8619bd3e6.zip -d windows_infinity_edge

capinfos windows_infinity_edge/2019-11-12_21:00:30-EXT07.pcap

tshark -r windows_infinity_edge/2019-11-12_21:00:30-EXT07.pcap \
  -q -z io,phs -z conv,ip
```

The capture contained **4,403 packets** over **164.57 seconds**. The main conversation was between:

- `109.70.100.19` — external host
- `192.168.200.8` — internal Windows server, HTTP on port 80

The HTTP `Host` header was `130.25.106.147`. The traffic was almost entirely TCP, with HTTP requests embedded in the stream.

## 2. Identify the webshell upload

I listed the HTTP requests to see which endpoints were being accessed:

```bash
tshark -r windows_infinity_edge/2019-11-12_21:00:30-EXT07.pcap \
  -Y 'http.request' \
  -T fields \
  -e frame.number -e tcp.stream -e ip.src -e ip.dst \
  -e http.request.method -e http.host -e http.request.uri
```

The first interesting requests were:

```text
GET  /webapp/upload.aspx
POST /webapp/upload.aspx
POST /webapp/shell.aspx
```

The upload POST contained a file named `shell.aspx`. The following stream repeatedly sent POST requests to `/webapp/shell.aspx`, with a multipart form field named `data`.

I inspected the upload stream:

```bash
tshark -r windows_infinity_edge/2019-11-12_21:00:30-EXT07.pcap \
  -q -z follow,tcp,ascii,1 | head -100
```

The uploaded ASP.NET source showed that the webshell:

1. Receives `Request.Form["data"]`.
2. Rebuilds an embedded binary from two `ulong[]` arrays.
3. Loads that binary with `Assembly.Load()`.
4. Instantiates the `SharPy` class and calls its `Run()` method through reflection.

## 3. Rebuild and decompile the embedded .NET assembly

The source reconstructed the binary with this operation:

```csharp
int_arr[i] = (int_arr[i] * 345300 + int_arr_r[i]);
```

It then copied the 64-bit array into a byte buffer using `Buffer.BlockCopy`. I reproduced the unsigned 64-bit arithmetic and little-endian byte layout with Python:

```python
value = (x * 345300 + y) & 0xffffffffffffffff
payload.extend(struct.pack("<Q", value))
```

The result was a **6,144-byte PE32 .NET assembly**. Its SHA256 was:

```text
1dca73a86e1d9e7b19fba53541d7c6ef367741a9fbd51eedeba3e2c75518f047
```

Strings in the binary included `SharPy`, `AESDec`, `AESEnc`, `Rijndael`, `CSharpCodeProvider`, and `CompileAssemblyFromSource`. These indicated an encrypted, runtime-compiled webshell. I decompiled it with ILSpy rather than executing it:

```bash
dotnet tool install --tool-path ./tools ilspycmd --version 7.2.1.6856

./tools/ilspycmd -p \
  -o windows_infinity_edge/decompiled \
  windows_infinity_edge/runtime_compiler_aes.dll
```

The decompiled `SharPy.cs` established the HTTP encryption scheme:

- The request field is Base64-decoded.
- The decoded bytes are AES-decrypted.
- The key is obtained by hex-decoding the 64-character `p` string in `shell.aspx` (32 bytes):

```text
4d65bdbad183f00203b1e80cf96fba549663dabeab12fab153a921b346975cdd
```

- The IV is the 16-byte ASCII string `infinity_edgehtb`.
- The decrypted text is C# source, compiled in memory, and its `SharPyShell.ExecRuntime()` method is invoked.
- The result is AES-encrypted and Base64-encoded before being returned.

This explained why following the TCP stream showed apparently random Base64 data rather than readable commands.

## 4. Export and decrypt the HTTP objects

I exported the HTTP objects from the PCAP:

```bash
mkdir -p windows_infinity_edge/http_objects

tshark -r windows_infinity_edge/2019-11-12_21:00:30-EXT07.pcap \
  --export-objects http,windows_infinity_edge/http_objects
```

The objects included the initial `shell.aspx` upload and the repeated encrypted shell requests. I extracted the multipart `data` fields and decrypted them offline with the recovered AES key and IV. I also decrypted the Base64 response bodies using the same configuration.

**Important:** the exported filenames (`shell(2).aspx`, `shell(10).aspx`, and so on) are not lexicographically chronological. I sorted them by their numeric suffix when building the request/response timeline.

The decrypted requests revealed an interactive SharPyShell session. The responses were especially useful because they exposed the command output returned by the compromised server.

## 5. Decode the PowerUp stage

The attacker created a temporary staging directory:

```text
C:\Windows\Temp\x1fvogijp5pyzn7
```

A large PowerShell module was appended to a temporary file in several requests. A second small file contained the command:

```powershell
;Invoke-PrivescAudit -Format List
```

The PowerShell loader read both files and XOR-decoded them using the UTF-8 bytes of the 64-character key string. It concatenated the resulting PowerShell source and executed it in memory. The decoded module identified itself as **PowerUp**, a Windows privilege-escalation auditing script.

The server response showed:

```text
Privilege   : SeImpersonatePrivilege
Attributes  : SE_PRIVILEGE_ENABLED_BY_DEFAULT, SE_PRIVILEGE_ENABLED
ProcessId   : 2492
```

No other useful PowerUp findings were returned. The enabled `SeImpersonatePrivilege` was the key lead for the next stage.

## 6. JuicyPotato and SYSTEM-level execution

A later request injected a large x64 PE into `cmd.exe`. Static strings identified it as **JuicyPotato**:

```text
JuicyPotato.dll
C:\Users\Pino\Desktop\test\JuicyPotato\Release\x64\JuicyPotato.pdb
```

The PE was 348,672 bytes and imported token-related APIs such as `QuerySecurityContextToken`, `GetTokenInformation`, `AdjustTokenPrivileges`, and `CreateProcessWithTokenW`.

I decompressed the request's `threadParametersBase64` field without executing it. The recovered parameters included a command that created the `admin_infinity` account, added it to the local Administrators group, and wrote an 8-byte key to `C:\xor.k`. The command can be recovered from the parameter blob with a small offline parser:

```python
import base64, gzip, re
from pathlib import Path

src = Path("request_15.cs").read_text()
b64 = re.search(r'threadParametersBase64\s*=\s*"([^"]+)"', src).group(1)
params = gzip.decompress(base64.b64decode(b64))
command = params[params.find(b"cmd /c "):].split(b"\x00", 1)[0]
print(command.decode())
```

The recovered command was:

```text
cmd /c "net user /add admin_infinity ""Password2!"" /Y & net localgroup Administrators admin_infinity /add & echo xGk89_Ew > C:\xor.k"
```

This is evidence recovered from the capture—not a command to run during analysis.

The decrypted server response confirmed successful SYSTEM-level execution:

```text
[+] authResult: 0
{4991d34b-80a1-4291-83b6-3328366b9097}: NT AUTHORITY\SYSTEM

[+] CreateProcessWithTokenW OK
Payload length: 402
WriteProcessResult: 1; lpnumber: 402
```

The attacker then used the `admin_infinity` credentials to inspect the account context and enumerate `explorer.exe`. The response identified:

```text
name        : explorer.exe
commandline : "C:\Windows\Explorer.EXE" /LOADSAVEDWINDOWS
processid   : 136
```

## 7. Inspect the Explorer process injection

The next request injected a **501-byte x64 shellcode** into the existing `explorer.exe` process (PID 136). The decompiled injector used `VirtualAllocEx`, `WriteProcessMemory`, and `CreateRemoteThread`. The server response confirmed:

```text
Allocated memory RWX for code of 1024 bytes
Code written into remote process. Bytes written: 1024
Using CreateRemoteThread...
Remote Thread started!
Code executed left in background as an async thread
in the process 'explorer.exe' with pid 136
```

The shellcode contained the path `C:\xor.k`. Static disassembly showed that it reads an 8-byte value from that file and uses it as a repeating XOR key for an embedded data block.

The key recovered from the earlier JuicyPotato thread parameters was:

```text
xGk89_Ew
```

I decompressed the shellcode from the encrypted request and XOR-decoded the available data beginning at offset `0x17c`. This short offline snippet extracts the command from the decoded bytes; it does not run the payload:

```python
from pathlib import Path

data = Path("explorer_injected_payload.bin").read_bytes()
key = b"xGk89_Ew"
ciphertext = data[0x17c:]
plain = bytes(b ^ key[i % len(key)] for i, b in enumerate(ciphertext))
command = plain[plain.find(b"cmd.exe"):].split(b"\x00", 1)[0]
print(command.decode("ascii"))
```

The decoded command was:

```text
cmd.exe /c echo HTB{F1n4lly_y0u_cr0ss3d_th3_edg3!} > C:\windows\temp\infinity_edge\flag.txt
```

This is the actual flag-writing command recovered from the injected second stage.

## 8. Avoid the decoy flags

Two other flag-like strings appeared in the session, but both were planted decoys:

```text
HTB{0K_TH1s_1s_4_TR011!}
HTB{TH1s_1s_N0t_4_TRo11}
```

The first was written to `C:\windows\temp\flag.txt` by a PowerShell command. The second was printed with an `echo` command from the webshell's working directory. The second string was returned in an HTTP response, but it was not the flag written by the Explorer-stage payload.

The correct value was found by statically decrypting the injected shellcode—not by submitting either decoy.

## 9. Timestomping and cleanup

Before finishing, the attacker copied the timestamps from `upload.aspx` onto `shell.aspx`:

- `CreationTime`
- `LastAccessTime`
- `LastWriteTime`

The directory listings showed `shell.aspx` initially had a newer timestamp. After the timestamp-changing requests, its displayed time matched `upload.aspx`. This was timestomping intended to make the webshell look older and less suspicious.

The final cleanup request deleted the staged module file and its temporary directory:

```text
File Removed-->C:\Windows\Temp\x1fvogijp5pyzn7\tbyjzt4vw6y
Directory Removed-->C:\Windows\Temp\x1fvogijp5pyzn7
```

That cleanup did not undo the already-started thread in `explorer.exe`, and it did not remove the `shell.aspx` webshell from the web directory. This explains how the server could appear cleaned on disk while malicious activity remained in memory.

## 10. Flag

```text
HTB{F1n4lly_y0u_cr0ss3d_th3_edg3!}
```

## Key takeaways

- Encrypted webshell traffic can still be reconstructed when the loader and its key handling are recovered from the uploaded source.
- `SeImpersonatePrivilege` was the important privilege-escalation finding in the PowerUp output.
- JuicyPotato was used to obtain a SYSTEM context.
- Process injection into `explorer.exe` left an asynchronous thread running after temporary-file cleanup.
- Timestomping changed the webshell's timestamps to resemble the legitimate upload page.
- Always validate flag-like strings against their context. The two obvious strings in this capture were decoys; the real flag was inside the XOR-decoded second-stage payload.

**Analysis note:** All binaries and recovered commands were inspected statically/offline. They were not executed during this investigation.
