Done sets the length of your simulation. In reinforcement learning terminology, the length of your simulation is also known as an "episode" (more details [here](https://github.com/PathmindAI/nativerl/wiki/Configuring-NativeRL-in-Your-AnyLogic-Simulation)).

By default, Pathmind automatically ends an episode when your simulation is finished. In AnyLogic terminology, this is when `getEngine().getState() == Engine.State.FINISHED`.

Here are a couple of ways in which you can end a simulation.

## Model Time

![done_condition](images/training_configuration/define_done_0.png)

You can opt to set a "stop" time in your simulation properties. In the example below, the simulation is set to run for one year.

## Goal

![done_condition](images/training_configuration/define_done_1.png)

You can also end your simulation when a goal is reached. To do so, call `finishSimulation();` anywhere in your AnyLogic model whenever the objective is met.

## Never Ending

![done_condition](images/training_configuration/define_done_2.png)

In some cases, you may want your simulation to run indefinitely. To do so, set your "stop" time to "never". Pathmind will automatically end the episode after 20,000 steps (i.e. [actions triggered](https://github.com/PathmindAI/nativerl/wiki/Triggering-Actions)) in this scenario.

## Conclusion

Shorter episodes tend to be better as they provide faster feedback, which helps the reinforcement learning algorithm learn. We strongly recommend limiting episodes to less than 5,000 steps at most.

Follow [these instructions](https://github.com/PathmindAI/nativerl/wiki/Pathmind-Helper-Debug-Mode) to audit your episode length.