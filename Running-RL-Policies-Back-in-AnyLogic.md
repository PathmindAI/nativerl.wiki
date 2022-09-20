After you train a policy with NativeRL, you can execute the policy in AnyLogic to validate its performance.

## Step 1

Save policy files as a zip file. See [here](https://github.com/PathmindAI/nativerl/wiki/How-to-Export-a-Policy) for instructions.

## Step 2 

Select the policy file back in AnyLogic.

Inside the Pathmind Helper properties, switch the **Mode** to `Use Policy`. A field called **PolicyFile** should appear.

![running-policies](images/inference/running_policies.png)

Next, click `Browse...` and select the policy zip file provided by NativeRL. Run your simulation in AnyLogic to see that policy in action.