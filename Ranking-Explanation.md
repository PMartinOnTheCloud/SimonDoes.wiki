## Ranking Mechanics:

Simon Does is a visual memory game time based, with a point of accuracy.

We have decided that the mechanics of our Ranking would be:
- The tries
- Time


# Levels
All levels score the same amount of points.

# Time
Each decisecond, the counter will increase by 1.

# Win
100 points.
If you press 'Try Again' when you won, the score on the previous level will not count.

# GameOver
-20 points.
* A player score cannot be negative numbers, so instead the score will be 0

# Formula
These two formulas are applied on each level:
* Score upon Winning = +100 points - (Time/2)
* Score upon Losing = -20 points

## Disclamer
The time is not fully applied, so instead we will use these formulas:
* Score upon Winning = +100 points
* Score upon Losing = -20 points