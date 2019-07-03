
## 1. Basics

_Let's begin by importing the basic packages_


```python
import gym
```


```python
import ma_gym 
```

We have registered all the new multi agent environments


```python
env = gym.make('CrossOver-v0')
```

_How many agents does this environment has?_


```python
env.n_agents
```




    2



We get a list of action_space of each agent.


```python
env.action_space
```




    [Discrete(5), Discrete(5)]



Following samples an action for each agent ( much like open-ai gym)


```python
env.action_space.sample()
```




    [4, 1]




```python
env.reset()
```




    [[1.0, 0.375, 0.0], [1.0, 0.75, 0.0]]



Let's step into the environment with a random action


```python
obs_n, reward_n, done_n, info = env.step(env.action_space.sample())
```


```python
obs_n
```




    [[1.0, 0.375, 0.01], [1.0, 0.75, 0.01]]




```python
reward_n
```




    [0, 0]



An episode is considered to be done when all agents die.


```python
episode_terminate = all(done_n)
```

Also, team reward is simply sum of all local rewards


```python
team_reward = sum(reward_n)
```

## 2. Customizing an environment


```python
gym.envs.register(
    id='MyCrossOver-v0',
    entry_point='gym.envs.classic_control:MountainCarEnv',
    max_episode_steps=250,      # MountainCar-v0 uses 200
    reward_threshold=-110.0,
)
```


```python
env = gym.make('MyCrossOver-v0')
```

For more usage details , refer to : https://github.com/koulanurag/ma-gym/blob/master/ma_gym/__init__.py

## 3. Monitoring

Let's begin by importing. Please note that following Monitor package is different from the regular gym package.


```python
from ma_gym.wrappers import Monitor
```


```python
env = gym.make('CrossOver-v0')
env = Monitor(env, directory='recordings', force=True)
```

This helps in saving video files in the `recordings` folder
