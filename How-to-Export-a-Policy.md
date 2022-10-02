## Step 1

Inspect the `ExperimentCompletionReport.txt` generated in your `PPO` folder. This will tell you where the best policy is located.

![export_policy](images/training/export_policy_1.png)

## Step 2

Navigate to the folder specified in the `ExperimentCompletionReport.txt` and locate the model folder.

![export_policy](images/training/export_policy_2.png)

Zip up all the files in the model folder. 

![export_policy](images/training/export_policy_3.png)

## Step 3

Finally, load this zip file back in AnyLogic as explained [here](https://github.com/PathmindAI/nativerl/wiki/Running-RL-Policies-Back-in-AnyLogic).

## Optional

If your training is interrupted or if you wish to test policies during training, you can still obtain a copy of your RL policy. In your `PPO` folder, you will notice a folder called `checkpoint_model`.

![export_policy](images/training/export_policy_4.png)

NativeRL will generate an RL policy at each checkpoint interval which you can set before starting training (see [here](https://github.com/PathmindAI/nativerl/wiki/Run-Commands)). Simply zip these files up and load them in AnyLogic to test the policy.

![export_policy](images/training/export_policy_5.png)