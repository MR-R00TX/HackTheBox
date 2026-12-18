title: "HTB - True Length"  
platform: Hack The Box  
category: PWN  
difficulty: Medium  
status: Solved  
tags:

- HTB
    
- PWN
    
- Buffer-Overflow
    
- ROP
    
- Information-Leak
    
- PIE
    
- ASLR
    
- Libc-Leak
    

---

# HTB - True Length (Medium)

> [!success] Challenge Solved  
> **Flag:** `HTB{xxxxxxxxxxxxxxxxxxxxxxxxx}`

## 1. Challenge Information

|Property|Value|
|---|---|
|Platform|Hack The Box|
|Challenge|True Length|
|Category|PWN|
|Difficulty|Medium|
|Target IP|`154.57.164.78`|
|Target Port|`37126`|
|Architecture|AMD64|
|Binary|`true-length`|
|Status|Solved|

### Files

```
pwn_true_length/
├── true-length
├── true_length.c
├── libc.so.6
└── Makefile
```


## 2. Initial Reconnaissance

First, inspect the binary security protections.

```
checksec --file=./true-length
```

Observed protections:

|Protection|Status|
|---|---|
|Full RELRO|Enabled|
|Stack Canary|Disabled|
|NX|Enabled|
|PIE|Enabled|

### What this means

- **No Canary:** Stack buffer overflow is easier because there is no stack canary to bypass.
    
- **NX:** Stack memory cannot directly execute injected shellcode.
    
- **PIE:** Binary addresses change because of ASLR.
    
- **Full RELRO:** GOT overwrite is not a suitable exploitation approach.
    

Because NX is enabled, use ROP rather than traditional stack shellcode.

