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
