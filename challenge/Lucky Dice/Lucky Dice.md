HTB - Lucky Dice

Challenge Information

Field

Details

Platform

Hack The Box

Challenge

Lucky Dice

Category

Misc

Difficulty

Very Easy

Author

gramthanos

Target

46.101.101.203:31969

Status

Solved

1. Challenge Overview

The challenge presents a dice game where multiple players roll dice, and the player with the highest total score wins each round.

The objective is to correctly identify the winner across 100 consecutive rounds to receive the flag.

At first glance, the game seems simple. However, the challenge introduces a strict input timeout of only 0.3 seconds, making manual interaction impractical.

The solution is to analyze the provided Python source code and automate the game using Python sockets.

2. Source Code Analysis

After downloading and extracting the challenge archive, we find:

misc_lucky_dice/
└── challenge.py

The important variables are:

rounds = 100
player_nr = random.randint(8, 13)
timeout = 0.3

This tells us:

There are 100 rounds.

The number of players is randomly selected between 8 and 13.

We have only 0.3 seconds to submit each answer.

Dice Generation

The number of dice increases with every round:

dice_nr = rnd * 2 + 2

Each player rolls the generated number of dice, and their results are added together:

dice_res[rpd] = int(random.randint(1, 6))
dice_list.append(dice_res[rpd])
dice_sum[rp] += dice_res[rpd]

Most importantly, the server displays every player's dice results before asking us to identify the winner.

Winner Calculation

The original challenge calculates the winner using:

result = sorted(
    dice_sum.items(),
    key=lambda x: x[1]
)[-1][0][1].split('_')[1]

This selects the player with the highest total score.

Since Python sorting is stable and players are inserted in ascending order, the last player wins when multiple players have the same score.

We can reproduce this logic with:
