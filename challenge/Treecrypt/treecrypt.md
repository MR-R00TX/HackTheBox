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
