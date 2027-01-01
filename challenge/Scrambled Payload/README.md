# HTB - Scrambled Payload

|Information|Details|
|---|---|
|Platform|Hack The Box|
|Challenge|Scrambled Payload|
|Category|Reversing|
|Difficulty|Very Easy|
|Points|100 XP|
|Author|Leeky|
|Release Date|6 June 2025|

## Challenge Description

During a recent malware campaign, multiple machines were compromised. The final payload was recovered, but executing it appeared to do nothing.

The objective is to reverse engineer the obfuscated Visual Basic Script (VBS), understand its execution logic, and recover the hidden flag.

## 1. Initial Enumeration

First, inspect the provided ZIP archive.

```
ls
unzip -l a12c7371-5cb8-4901-a25f-9efa8b4b4179.zip
```

The archive contains:

```
payload.vbs
```

Extract the file:

```
unzip a12c7371-5cb8-4901-a25f-9efa8b4b4179.zip
```

Identify the file type and inspect its contents:

```
file payload.vbs
head -c 500 payload.vbs
```

The file is an ASCII text file containing a large, obfuscated VBScript payload.

**Note:** Do not execute the suspicious VBS file. All analysis can be performed statically.


## 2. First Layer - Chr() Decoding

The initial obfuscation uses VBScript `Chr()` expressions.

For example:

```
Chr((211*95)mod 256)
Chr((187*169)mod 256)
Chr(109)
```

These expressions generate characters using multiplication and modulo operations.

The decoding formula is:

```
decoded = (number1 * number2) % 256
```

For direct character values:

```
decoded = number % 256
```

A Python script can decode these expressions without executing the VBScript:

```
import re

data = open("payload.vbs").read()

def decode(m):
    if m.group(3):
        value = int(m.group(3))
    else:
        value = (int(m.group(1)) * int(m.group(2))) % 256

    return '"' + chr(value).replace('"', '""') + '"'

data = re.sub(
    r'Chr\(\s*\(\s*(\d+)\s*\*\s*(\d+)\s*\)\s*mod\s*256\s*\)|Chr\(\s*(\d+)\s*\)',
    decode,
    data,
    flags=re.I
)

open("stage1.vbs", "w").write(data)
```

After decoding, the script reveals a Base64-encoded string stored in `A.text`.

## 3. Second Layer - Base64 Decoding

The decoded VBScript contains:

```
A.text = "ZD0iIjpmb3I..."
```

Extract and decode the Base64 content:

```
import re
import base64

data = open("stage1.vbs").read()

match = re.search(r'A\.text\s*=\s*"([^"]+)"', data)

decoded = base64.b64decode(match.group(1)).decode("latin1")

open("layer2.txt", "w").write(decoded)

print(decoded[:1500])
```

This reveals another obfuscation layer containing multiple `Array()` decoding routines.

## 4. Third Layer - Array Decoding

The payload contains nine decoding blocks.

Each block uses an arithmetic operation to decode an array of integers.

Example:

```
d=""
For i=0 To 267
    d=d+Chr((Array(...)(i)+196) Mod 256)
Next
Execute d
```

The decoding operations include:

|Operation|Decoding Formula|
|---|---|
|Addition|`(value + key) % 256`|
|Multiplication|`(value * key) % 256`|
|XOR|`value ^ key`|

The nine blocks use these operations:

```
Block 1: +196
Block 2: +241
Block 3: *117
Block 4: *65
Block 5: *103
Block 6: XOR 183
Block 7: *33
Block 8: *119
Block 9: *23
```

These blocks reconstruct fragments of the actual VBScript.

Importantly, `Execute d` should not be run. Instead, decode the arrays and save their resulting strings for static analysis.


## 5. Fourth Layer - Nested Chr() Expressions

After decoding the arrays, additional `Chr()` expressions remain.

For example:

```
Chr((201*185)mod 256)
Chr((228*153)mod 256)
Chr(97)
```

Decode these expressions using the same multiplication and modulo technique.

The reconstructed script reveals the underlying functionality:

1. Read the Windows computer name.
    
2. Convert the computer name into Base64.
    
3. Create three regular expression validation patterns.
    
4. Check whether the Base64-encoded computer name matches all three patterns.
    
5. Display `Correct!` when all conditions are satisfied.
    

## 6. Fifth Layer - Regex Analysis

The important part of the challenge is the three regular expression patterns.

Each pattern contains 36 character classes.

For example, the first three positions are:

```
Pattern 1:
[MSy][FfK][ERT]

Pattern 2:
[{Sp][F7H][R1t]

Pattern 3:
[WoS][cFe][_yR]
```

Each position allows multiple possible characters.

However, the correct character must appear in all three character classes at the same position.

For the first position:

```
Pattern 1: M S y
Pattern 2: { S p
Pattern 3: W o S

Common character: S
```

Repeating this process for all 36 positions reconstructs the hidden Base64 string.

## 7. Recover the Base64 String

The reconstructed string is:

```
SFRCe1NjUjRNQkwzXXXXXXXXXXXXXXXXXXXXXXXXXXXxUFQxTkd9
```

Decode it using Python:

```
python3 -c "import base64; print(base64.b64decode('SFRCe1NjUjRNQkwzXXXXXXXXXXXXXXXXXXXXXXXXXxUFQxTkd9').decode())"
```

## 8. Final Flag

```
HTB{ScR4MBL3D_XXXXXXXXXXXXXXXXX}
```

## 9. Key Takeaways

- Basic VBScript reverse engineering.
    
- Understanding `Chr()`-based obfuscation.
    
- Base64 decoding.
    
- Reversing arithmetic-based array encoding.
    
- Static analysis of suspicious scripts.
    
- Extracting hidden information through regular expression intersection.
    

**Challenge Completed!**

