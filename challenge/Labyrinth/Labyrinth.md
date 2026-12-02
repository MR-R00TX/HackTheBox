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
