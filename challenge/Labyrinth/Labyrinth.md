Title: "Labyrinth - Pwn"  
platform: "Hack The Box"  
category: "Pwn"  
difficulty: "Easy"  
points: 975  
status: "Completed"  
tags:

- HTB
    
- Pwn
    
- Binary-Exploitation
    
- Buffer-Overflow
    
- Ret2Win
    
- Linux
    

---



# Labyrinth

> [!info] Challenge Information
> 
> - **Platform:** Hack The Box
>     
> - **Category:** Pwn
>     
> - **Difficulty:** Easy
>     
> - **Points:** 975
>     
> - **Technique:** Stack Buffer Overflow / Ret2Win
>     
> - **Architecture:** AMD64
>     
> - **Status:** Completed
>     

## 1. Challenge Description

You find yourself trapped in a mysterious labyrinth, with only one chance to escape. Choose the correct door wisely, for the wrong choice could have deadly consequences.

## 2. Initial Reconnaissance

First, inspect the provided scenario files.

```
cd /home/kali/Desktop/CTF/Tryout

ls
file pwn_labyrinth.zip
unzip -l pwn_labyrinth.zip
```

The ZIP archive contains:

```
challenge/
├── glibc/
│   ├── ld-linux-x86-64.so.2
│   └── libc.so.6
├── labyrinth
└── flag.txt
```

Extract the challenge files:

```
unzip -o pwn_labyrinth.zip -d labyrinth_files

cd labyrinth_files/challenge
```

## 3. Binary Identification

Identify the executable:

```
file labyrinth
```

**Result:**

```
ELF 64-bit LSB executable
x86-64
Dynamically linked
Not stripped
```

Check binary protections:

```
checksec --file=labyrinth
```

**Protection Results:**




|Protection|Status|
|---|---|
|RELRO|Full RELRO|
|Stack Canary|Disabled|
|NX|Enabled|
|PIE|Disabled|

> [!important] Security Observations
> 
> - No Stack Canary: Stack corruption is not detected by a canary.
>     
> - NX Enabled: Stack execution is prevented.
>     
> - No PIE: Binary function addresses remain fixed.
>     
> - Full RELRO: GOT overwrite is not a suitable approach here.
>     

## 4. Binary Reconnaissance

Inspect available symbols:

```
nm -n labyrinth
```

Important functions:

```
0000000000401255 T escape_plan
0000000000401325 T read_num
000000000040137b T banner
00000000004013ae T setup
0000000000401405 T main
```

The most interesting function is:

```
escape_plan = 0x401255
```

Inspect available strings:

```
strings -n 4 labyrinth
```

Interesting strings:

```
Congratulations on escaping!
Here is a sacred spell to help you continue your journey:

./flag.txt

Select door:

Would you like to change the door you chose?

Fly like a bird and be free!
```

The binary contains a function that reads `flag.txt`. This suggests a possible Ret2Win attack.





