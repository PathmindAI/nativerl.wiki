## Step 1

Inspect the `ExperimentCompletionReport.txt` generated in your PPO folder. This will tell you where the best policy is located.

[screenshot]

## Step 2

Navigate to the folder specified in the `ExperimentCompletionReport.txt` and locate the model folder.

[screenshot]

Zip up all the files in the model folder. 

[screenshot]

## Step 3

Finally, load this zip file back in AnyLogic as explained [here]().

## Optional

If your training is interrupted, you can still obtain a copy of your RL policy. In your PPO folder, you will notice a folder called checkpoint_model.

[screenshot]

NativeRL will generate an RL policy at each checkpoint interval. The checkpoint interval is defined when you start training. Simply zip these files up and load them in AnyLogic to test the policy.

[screenshot]