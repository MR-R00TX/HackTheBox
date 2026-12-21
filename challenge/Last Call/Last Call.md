HTB - Last Call (Easy)

Category: Reverse Engineering / Pwn
Architecture: x86-64
Binary: last_call
Target: 154.57.164.77:32233

1. Challenge Overview

The challenge presents an arcade leaderboard containing 10 slots. The objective is to discover how the cabinet remembers its real champion and trigger the hidden vault function.

The binary contains an out-of-bounds access vulnerability that allows us to overwrite adjacent global data.

2. Initial Enumeration

First, inspect the downloaded challenge archive:

unzip -l challenge.zip
unzip challenge.zip
file last_call
checksec --file=last_call

Binary security properties:

Full RELRO

Stack Canary

NX enabled

PIE enabled

Debug symbols available

Not stripped

Run the binary:

./last_call

The application displays four options:

1) Submit a high score
2) View a leaderboard slot
3) Closing time
4) Walk away

3. Binary Analysis

Identify important functions:

nm -C last_call | grep -E 'main|cabinet|submit_score|view_slot|closing_time|open_vault_for_real'

Important functions:

Function

Address (ELF offset)

default_jingle

0x8999

closing_jingle

0x89b3

open_vault_for_real

0x89cd

submit_score

0x8c21

view_slot

0x8cf6

closing_time

0x8de1

main

0x8ed5

3.1 Discovering the Out-of-Bounds Access

Disassemble view_slot:

objdump -d -M intel --disassemble=view_slot last_call

The function accepts slot numbers from 0 through 10:

cmp input, 0
jl invalid_slot

cmp input, 10
jle valid_slot

However, the leaderboard contains only 10 legitimate slots: 0–9.

The same boundary condition exists in submit_score:

objdump -d -M intel --disassemble=submit_score last_call

It accepts slot 10 and reads exactly 48 raw bytes into the selected slot.

This creates an out-of-bounds read and write vulnerability.


4. Understanding the Global Memory Layout

Inspect the global variable:

nm -CS last_call | grep cabinet

Output:

00000000000d31e0 0000000000000230 b cabinet

Each leaderboard entry occupies 0x30 (48) bytes.

Ten entries occupy:

10 * 0x30 = 0x1e0

Therefore, slot 10 begins at:

cabinet + 0x1e0

The adjacent memory contains important state:

Offset

Purpose

+0x1e0

Closing-time trigger

+0x1e8

Function pointer

+0x1f0

Adjacent cleared memory


