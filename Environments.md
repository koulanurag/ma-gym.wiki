## Environments
#### CrossOver
It's a grid world environments having 2 agents (red and blue) where each agent wants to move their corresponding home location ( marked in boxes outlined in same colors).
The challenging part of the game is to pass through the narrow corridor through which only one agent can pass through at a time. A reward of +5 is given to each agent for reaching their home cell.
The episode ends when both agent has reached their home state or for a maximum of 100 steps in environment.
The episode ends when the pole is more than 15 degrees from vertical, or the cart moves more than 2.4 units from the center.

Action Space:
```
0: Down
1: Left
2: Up
3: Right
4: Noop
```

#### PredatorPrey


Action Space:
```
0: Down
1: Left
2: Up
3: Right
4: Noop
```