
## Basics

_Let's begin by importing the basic packages_


```python
>>> import gym
>>> import ma_gym 
```

We have registered all the new multi agent environments


```python
>>> env = gym.make('Switch2-v0')
```

_How many agents does this environment has?_

```python
>>> env.n_agents
>>> 2
```

_What's the action space of each agent?_


```python
>>> env.action_space
>>> [Discrete(5), Discrete(5)]
```

_What do these actions mean?_
```python
>>> env.get_action_meanings() # action meaning of each agent
[['DOWN', 'LEFT', 'UP', 'RIGHT', 'NOOP'], ['DOWN', 'LEFT', 'UP', 'RIGHT', 'NOOP']]
>>> env.get_action_meanings(0) # action meaning of agent '0'
['DOWN', 'LEFT', 'UP', 'RIGHT', 'NOOP']
```

_How do we sample action for each agent? ( much like open-ai gym)_

```python
>>> env.action_space.sample()
>>> [0, 2]
```

```python
>>> env.reset()
>>> [[0.3333333333333333, 0.2857142857142857],[0.3333333333333333, 0.8571428571428571]]
```

_Let's step into the environment with a random action_

```python
>>> obs_n, reward_n, done_n, info = env.step(env.action_space.sample())
```

_Upon step, we get a list of local observation for each agent_
```python
>>> obs_n
>>> [[0.6666666666666666, 0.2857142857142857], [0.3333333333333333, 1.0]]
```


_Upon step, We get reward for each agent_
```python
>>> reward_n
>>> [-0.1, -0.1]

```

_Also, An episode is considered to be done when all agents die._

```python
>>> episode_terminate = all(done_n)
```

_And, team reward is simply sum of all local rewards_


```python
>>> team_reward = sum(reward_n)
```

## Customizing an environment


```python
import gym

gym.envs.register(
    id='MySwitch2-v0',
    entry_point='ma_gym.envs.switch:Switch',
    kwargs={'n_agents': 2, 'full_observable': False, 'step_cost': -0.2} 
    # It has a step cost of -0.2 now
)
```


```python
env = gym.make('MySwitch2-v0')
```

For more usage details , refer to : [https://github.com/koulanurag/ma-gym/blob/master/ma_gym/__init__.py](https://github.com/koulanurag/ma-gym/blob/master/ma_gym/__init__.py)

## Monitoring

Please note that the following Monitor package is imported from ```ma_gym```


```python
>>> from ma_gym.wrappers import Monitor
```


```python
>>> env = gym.make('Switch2-v0')
>>> env = Monitor(env, directory='recordings')
```
This helps in saving video files in the `recordings` folder

```Tip:```

Save video of every episode:
```python
>>> env = Monitor(env, directory='recordings',video_callable=lambda episode_id: True)
```

Save video of every _10th_ episode
```python
>>> env = Monitor(env, directory='recordings',
...               video_callable=lambda episode_id: episode_id%10==0)
```