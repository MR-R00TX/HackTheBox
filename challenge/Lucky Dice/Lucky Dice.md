# HTB - Lucky Dice

## Challenge Information

| Field      | Details                |
| ---------- | ---------------------- |
| Platform   | Hack The Box           |
| Challenge  | Lucky Dice             |
| Category   | Misc                   |
| Difficulty | Very Easy              |
| Author     | gramthanos             |
| Target     | `46.101.101.203:31969` |
| Status     | Solved                 |

## 1. Challenge Overview

The challenge presents a dice game where multiple players roll dice, and the player with the highest total score wins each round.

The objective is to correctly identify the winner across **100 consecutive rounds** to receive the flag.

At first glance, the game seems simple. However, the challenge introduces a strict input timeout of only 0.3 seconds, making manual interaction impractical.

The solution is to analyze the provided Python source code and automate the game using Python sockets.

## 2. Source Code Analysis

After downloading and extracting the challenge archive, we find:

```text
misc_lucky_dice/
└── challenge.py
```

The important variables are:

```python
rounds = 100
player_nr = random.randint(8, 13)
timeout = 0.3
```

This tells us:

- There are 100 rounds.
- The number of players is randomly selected between 8 and 13.
- We have only 0.3 seconds to submit each answer.

### Dice Generation

The number of dice increases with every round:

```python
dice_nr = rnd * 2 + 2
```

Each player rolls the generated number of dice, and their results are added together:

```python
dice_res[rpd] = int(random.randint(1, 6))
dice_list.append(dice_res[rpd])
dice_sum[rp] += dice_res[rpd]
```

Most importantly, the server displays every player's dice results before asking us to identify the winner.

### Winner Calculation

The original challenge calculates the winner using:

```python
result = sorted(
    dice_sum.items(),
    key=lambda x: x[1]
)[-1][0][1].split('_')[1]
```

This selects the player with the highest total score.

Since Python sorting is stable and players are inserted in ascending order, the last player wins when multiple players have the same score.

We can reproduce this logic with:

```python
winner = max(scores, key=lambda p: (scores[p], p))
```

### Input Timeout

The most important part is:

```python
start = time.time()
answer = input('> ')

if time.time() - start > timeout:
    print("Mate... your are too slow!")
    return False
```

The timer starts immediately after the player list is printed.

This means we should send our calculated answer as soon as the server displays:

```text
Who wins this round?
```

The answer is buffered by the socket before the server reaches its input operation.

## 3. Exploitation - Python Socket Automation

Instead of playing manually, we create a Python client that:

1. Connects to the remote challenge server.
2. Starts the game.
3. Reads each player's dice results.
4. Calculates the total score for every player.
5. Determines the winner.
6. Sends the answer automatically.
7. Repeats the process for all 100 rounds.
8. Receives the final flag.

### Step 1 - Create the Exploit Script

Create a file named `lucky_dice.py`:

```python
#!/usr/bin/env python3

import socket
import re
import sys

HOST = "46.101.101.203"
PORT = 31969
ROUNDS = 100

sock = socket.create_connection((HOST, PORT), timeout=10)
sock.settimeout(10)

stream = sock.makefile("rb")


def read_until(marker):
    data = bytearray()

    while not data.endswith(marker):
        ch = stream.read(1)

        if not ch:
            raise ConnectionError("Server closed connection")

        data.extend(ch)

    return bytes(data)


try:
    # Start the game
    read_until(b"> ")
    sock.sendall(b"1\n")

    print("[+] Game started!")

    for rnd in range(1, ROUNDS + 1):

        scores = {}

        # Read player dice results
        while True:

            line = stream.readline()

            if not line:
                raise ConnectionError(
                    "Connection closed unexpectedly"
                )

            match = re.match(
                rb"Player\s+(\d+):\s*(.*)",
                line
            )

            if match:
                player = int(match.group(1))

                dice = [
                    int(x)
                    for x in match.group(2).split()
                ]

                scores[player] = sum(dice)

            # Calculate the winner as soon as the question appears
            if b"Who wins this round?" in line:

                # Highest score wins.
                # Last player wins in case of a tie.
                winner = max(
                    scores,
                    key=lambda p: (scores[p], p)
                )

                # Submit the answer
                sock.sendall(
                    f"{winner}\n".encode()
                )

                print(
                    f"[+] Round {rnd:03}/{ROUNDS}: "
                    f"Player {winner} | "
                    f"Score {scores[winner]}",
                    flush=True
                )

                break

    print(
        "\n[+] All 100 answers sent. Waiting for flag...\n"
    )

    # Receive final server response
    while True:

        line = stream.readline()

        if not line:
            break

        print(
            line.decode(errors="replace"),
            end="",
            flush=True
        )

except Exception as e:
    print(f"\n[!] Error: {e}")

finally:
    stream.close()
    sock.close()
```

### Step 2 - Execute the Script

Run the automation:

```bash
python3 lucky_dice.py
```

The script automatically processes all rounds without requiring manual input.

### Step 3 - Successful Execution

The output confirms that the automation successfully completed all 100 rounds.

Example:

```text
[+] Game started!

[+] Round 001/100: Player 9 | Score 9
[+] Round 002/100: Player 6 | Score 19
[+] Round 003/100: Player 2 | Score 29
[+] Round 004/100: Player 8 | Score 34

...

[+] Round 098/100: Player 11 | Score 717
[+] Round 099/100: Player 5 | Score 741
[+] Round 100/100: Player 5 | Score 741

[+] All 100 answers sent. Waiting for flag...

Yes.. Correct!

Nice job!
Here is your prize:
HTB{r0LL1ng-1n-t43_D33P-b0t_n3Txxxxxxxxxxxxxx}
```

## 4. Flag

```text
HTB{r0LL1ng-1n-t43_D33P-b0t_n3T-xxxxxxxxxxxxx}
```

## 5. Key Takeaways

This challenge demonstrates several useful concepts:

- Python source code analysis.
- TCP socket programming.
- Automated interaction with remote services.
- Parsing server responses using regular expressions.
- Calculating results dynamically.
- Understanding Python sorting and tie-breaking behavior.
- Handling strict input timeouts.

The main lesson is that understanding the target application's logic can be more effective than trying to interact with it manually.

**Challenge Status: SOLVED - 100/100 Rounds Completed.**
