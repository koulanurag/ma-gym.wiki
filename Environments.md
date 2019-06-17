## Environments

### CrossOver
It's a grid world environments having 2 agents (red and blue) where each agent wants to move their corresponding home location ( marked in boxes outlined in same colors).
The challenging part of the game is to pass through the narrow corridor through which only one agent can pass at a time. They need to coordinate to not block he pathway for the other. A reward of +5 is given to each agent for reaching their home cell.
The episode ends when both agent has reached their home state or for a maximum of 100 steps in environment.

Action Space: ``` 0: Down, 1: Left, 2: Up , 3: Right, 4: Noop```

Versions

|Name|Description|
|----|-----------|
|CrossOver-v0||
|CrossOver-v1||


### PredatorPrey


Action Space: ``` 0: Down, 1: Left, 2: Up , 3: Right, 4: Noop```

|Name|Description|
|----|-----------|
|PredatorPrey5x5-v0||
|PredatorPrey5x5-v1||
|PredatorPrey5x5-v2||
|PredatorPrey5x5-v3||

Same goes for ```PredatorPrey7x7```