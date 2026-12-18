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
> **Flag:** `HTB{trunc4t3d_buffs_k33p_th3_r34l_l3ngth_6e2c91}`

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
