The reward function is set using the environment variable below (see [run commands](https://github.com/PathmindAI/nativerl/wiki/Run-Commands)). 

```
export REWARD_TERMS_SNIPPET='rewardTermsRaw[0] = after.goalReached - before.goalReached;'
```

![setting_reward_function](images/training/setting_reward_function.png)

Please keep the following in mind:
1. You will need to set this manually for each training.
2. You may utilize [Java math classes](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html) in the reward function.
3. You can also stack rewards (e.g. multiple reward variables) as you wish.

As you can see, it can be tedious to write complex reward functions using this interface. Unfortunately, this is the only option with NativeRL at the moment.