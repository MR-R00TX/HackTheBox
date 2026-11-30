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
