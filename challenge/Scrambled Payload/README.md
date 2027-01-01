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
