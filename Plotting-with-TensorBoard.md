# Experiments
### What are they?
In Marlo, when we use the term "experiment" we refer to a suite of operations to be performed using a given agent/environment combination, using a given set of parameters, in an automatic fashion, with various purposes, such as training, evaluating or testing agents. A set of training-related experiments will be provided with Marlo, featuring simple episodic runs of a given environment with a given agent. Using these built-in experiments is entirely optional; the way these work will be briefly touched on below - you are more than welcome and in fact encouraged to provide your own experiments and routines for your agents.

### Usage
Using our experiments is simple: you simply need to import the experiments folder and then call one of the training functions: 
```python3
import marlo
from marlo import experiments
```

Using an experiment (excerpt from guide on [PPO agent](https://github.com/crowdAI/marLo/wiki/A-PPO-Agent-Tutorial)):
```python3
# Start training/evaluation
experiments.train_agent_with_evaluation(
   agent=agent,
   env=env,
   eval_env=env,
   outdir=outdir,
   steps=steps,
   eval_n_runs=eval_n_runs,
   eval_interval=eval_interval,
   max_episode_len=timestep_limit,
   step_hooks=[
   	lr_decay_hook,
   	clip_eps_decay_hook,
   ],
)
```

### How it works
The main function used in our train_agent experiment set is, unsurprisingly, the train_agent function. This takes a set of parameters: the agent, environment, maximum number of steps, results directory, maximum episodes length, step offset, evaluator to be used in evaluation (if any is provided), score to measure success, hooks to be used per step (if any provided, such as is the case for PPO0, maximum number of resets, and a logger object (if any exists).

The underlying functionality is simple. At the beginning of a training, the environment is reset:
```python3
    obs = env.reset()
    num_resets -= 1
    r = 0
    t = step_offset
    if hasattr(agent, 't'):
        agent.t = step_offset

    episode_len = 0
```

Following this, a main experiment loop is entered, which runs the experiment until an exit condition is met:
```python3
        while t < steps or num_resets > 0:
            # Use the agent's act_and_train function
            action = agent.act_and_train(obs, r)

            # Step the environment and save the returned values
            obs, r, done, info = env.step(action)

            # Advance the timestep and the episode rewards
            t += 1
            episode_r += r
            episode_len += 1

            # Stopping conditions, calling evaluation where necessary, field resetting...
            # ...
```

If the environment returns that the episode must be stopped, if the episode is too long or if the max number of steps has been reached, if an evaluator is present, then an evaluation is performed and everything is logged in the logging directory:
```python3
if evaluator is not None and num_resets > evaluator.n_runs:
    evaluated, score = evaluator.evaluate_if_necessary(t=t, episodes=episode_idx + 1)
```

This script is truncated for space preservation reasons; its full length can be found in the [source code](https://github.com/crowdAI/marLo/blob/master/marlo/experiments/train_agent.py).

# Tensorboard
For the purpose of Marlo, we decided to use [Tensorboard](https://www.tensorflow.org/guide/summaries_and_tensorboard) for plotting and displaying data related to the agent's training. However, Tensorboard is a tool designed for use with [Tensorflow](https://www.tensorflow.org/), meaning it would not be very straightforward to use in a ChainerRL environment such as ours. Turns out, it is in fact rather straightforward!

For the purposes of this, we are using neka-nat's Tensorboard-Chainer, which is an 
