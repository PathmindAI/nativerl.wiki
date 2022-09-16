The reward function is configured using the snippet below from the [run commands](). You will need to reset this for each training.

```
export REWARD_TERMS_SNIPPET='rewardTermsRaw[0] = after.goalReached - 0.1;'
```

[screenshot]

As you can see, it can be tedious to write complex reward functions using this interface. Unfortunately, this is the only option with NativeRL.