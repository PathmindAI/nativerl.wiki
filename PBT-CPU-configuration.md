We set the number of Samples to 4.

**Workers** = Essentially sets how many episodes we can pack into each training iteration. More data seemed to help with learning.
**CPUs** = Number of parallel CPUs to speed up training.

**NUM_WORKERS=3
NUM_CPUS=1**

```
((1 CPUs per worker x 3 workers) + 1 CPUs per driver) x Total Samples
((1 x 3) + 1) x 4 = 16 CPUs
```

**NUM_WORKERS=2
NUM_CPUS=4**

```
((4 CPUs per worker x 2 workers) + 1 CPUs per driver) x Total Samples
((4 x 2) + 1) x 4 = 36 CPUs
```

The left side of "total samples" above is the number of CPUs required to execute one PBT sample.

I believe each sample requires 1 CPU by default (CPUs per driver). And each worker also requires 1 CPU by default (CPUs per worker).

So with the constraint that I wanted at least 2 workers per PBT sample (seemed to work best), how many CPUs can we leverage to speed up training in a way that fully utilizes every CPU? That's how I got the numbers above.

Might change later with the new Ray version cuz there are new features that we can take advantage of.

(From @ejunprung)

[An example of how these values are set can be seen here](https://github.com/SkymindIO/nativerl/pull/67)
