# HTB Reversing Challenge — Treecrypt

| Field | Value |
|---|---|
| Challenge | Treecrypt |
| Category | Reversing |
| Difficulty | Easy |
| XP | 260 |
| Binary | `treecrypt` |
| Architecture | ELF 64-bit, x86-64 |
| Result | Solved |

## 1. Challenge Scenario

A licence validator recovered from a TreeGuard firmware image stores its licence text encrypted. It does not keep the decryption key; instead, it reconstructs the key from the licence key entered by the user.

The objective is to reverse the validator, recover the correct licence key, and decrypt the licence text to obtain the flag.


## 2. Extract the Challenge Files

Move to the working directory and extract the supplied archive. `unzip` prompts for the archive password; use the password provided on the challenge page.

```bash
cd /home/kali/Desktop/CTF/butterfly
unzip -o a34cbb96-8f5e-423b-887d-ec96b22692af-1795499600.zip
cd rev_treecrypt
```

The archive contains one executable:

```bash
ls -lah
file treecrypt
```

Observed file type:

```text
treecrypt: ELF 64-bit LSB executable, x86-64, statically linked,
for GNU/Linux 3.2.0, stripped
```

## 3. Check Binary Protections

```bash
checksec --file=treecrypt
```

Observed properties:

- Partial RELRO
- No stack canary
- NX enabled
- No PIE
- No symbols

The executable is stripped, but it is not PIE, so its code and data addresses remain fixed and can be used during static analysis.



## 4. Inspect Strings and Runtime Behaviour

Search for application-related strings:

```bash
strings -a -n 4 -t x treecrypt | grep -Ei \
'licen|key|invalid|valid|HTB|decrypt|encrypt|tree|password|secret|flag|AES|SHA|RSA'
```

The useful strings were:

```text
0x7900e  Licence key:
0x79021  Invalid licence key.
0x79036  Licence: %s
```

Run the program with empty input to confirm its interface:

```bash
timeout 3s ./treecrypt </dev/null
```

Output:

```text
Licence key: Invalid licence key.
```

> **False lead:** `strings` also displayed a fragment resembling `HTB{uMH` at file offset `0x1c42`. This was not the flag. It came from bytes in the executable's machine code. Do not treat every flag-looking `strings` result as valid without checking its context.

## 5. Identify `main()` and the Validation Logic

Get the ELF entry point and section layout:

```bash
readelf -hW treecrypt | grep -E 'Type:|Entry point'
readelf -SW treecrypt | head -30
```

Relevant observations:

- ELF type: `EXEC` (non-PIE)
- Entry point: `0x401d20`
- `.text`: starts at `0x401100`
- `.rodata`: starts at `0x479000`

Use radare2 to find cross-references to the application strings:

```bash
r2 -A -q -c 'axt @ 0x47900e; axt @ 0x479021; axt @ 0x479036' treecrypt
```

The references lead to `main`, which radare2 located at `0x401740`.

Disassemble it:

```bash
r2 -A -q -c 'afl~main; pdf @ main' treecrypt
```

The relevant validation code is near `0x401c28`:

```asm
0x401c28  movdqa xmm0, xmmword [rsp + rax + 0x70]
0x401c2e  pxor   xmm0, xmmword [rdx + rax]
0x401c33  movaps xmmword [rsi + rax], xmm0
0x401c37  add    rax, 0x10
0x401c3b  cmp    rax, 0x30
0x401c3f  jne    0x401c28
0x401c41  cmp    dword [rsp + 0x30], 0x7b425448
0x401c49  jne    0x401c98
```

Important deductions:

1. The loop XORs `0x30` bytes (48 bytes) to produce the decrypted licence text.
2. `0x7b425448`, interpreted in little-endian byte order, is the ASCII sequence `HTB{`.
3. The program checks that the decrypted plaintext begins with `HTB{`.
4. On success, it prints the plaintext using `Licence: %s`.

## 6. Identify the Stream Cipher
