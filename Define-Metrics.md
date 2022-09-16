Metrics are the building blocks for the reward function. Metrics can embody important simulation metrics such as revenue and cost. These metrics are likely what you directly seek to optimize. 

Step 1 - Open the Pathmind Helper properties and locate the Metrics field.

[screenshot]

Step 2 - Input your metrics.
class Reward {
	double reward_0 = rew0;
	double reward_1 = rew1;
	double reward_2 = rew2;
}

This should output an array that looks something like: [0.0, 0.0, 0.0]. The values 0.0  are just placeholders; in actuality, they will contain varied values from your rewards.

Finally, you can inspect your metrics by following the instructions [here](https://360simmodeling.atlassian.net/wiki/spaces/SM/pages/688150). 
Why do we need metrics?
Metrics alone serve no purpose. These metrics will become the building blocks for your reward function.