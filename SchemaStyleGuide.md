Once you've figured out how to upload data to the fusion table of your choice, there's a big remaining question: *how do you use all those fields in the table?*

However, before thinking about what any of these fields mean, you must know two things:

 * __HSBencher runs multiple trials per row it actually uploads__ - thus each row represents a "complete benchmark result" not an individual program execution.
 * __HSBencher has way too many builtin fields__ -- Early versions of hsbencher did not have the ability to extend the schema with custom fields on a per-project basis, so the builtin set became very bloated.  By and large these extra columns are harmless and you can hide them in the fusion table view, and not bother downloading them when you fetch data.  This bloated set of builtins remains in there as of version 1.20, but the plan is to deprecate them and then cut that set way down in a 2.0 release.

## A note on multiple trials per benchmark

Because of the multiple-trials setup, one can reasonably ask of any field "which trial did this correspond to", for which the answer is:

 1. constant: many fields like `PROGNAME` are constant across trials.
 2. all of them: some fields *accumulate* data from all trials, we tend to use `ALLTIMES` for a space separated list of the list of all tmes
 3. the "median run": unless otherwise specified all *scalar* fields (other than `MINTIME`, `MAXTIME`) correspond to the run whose time was `MEDIANTIME`.  Time is implicitly the main measurement and this median run is the 

If you have any problems with this (admittedly inflexible) scheme, the quickest fix is just to run with TRIALS=1 and run multiple rounds of complete the benchmark suite.  Then do the aggregation of trials yourself later on.

## Intended use of core fields

Here are some of the core fields and what they are used for.  First, the independent variables:

 * `PROGNAME`, `ARGS` -- generally benchmarks with the same name and arguments are *comparable* in the sense that they compute the same thing / do the same amount of work, albeit possibly in different ways.

 * `VARIANT`, `THREADS`, `RUNTIME_FLAGS`, `COMPILER`, `COMPILE_FLAGS`, `ENV_VARS` -- these describe exactly which implementation strategy was used to run the benchmark.  Generally looking at different settings for these is what you want to plot when analyzing a given benchmark.

 * TRIALS - how many times each benchmark is run (for statistical rigor).  

Then dependent variables:

 * MINTIME, MEDIANTIME, MAXTIME -- the main outcome of most benchmarking runs.  How long did it take.
 * MEDIANTIME_PRODUCTIVITY -- this is the productivity 

 * RETRIES -- this measures how many times the benchmark had to be rerun if it crashed or failed to run succesfully.


## Naming tips


## Version control tips

Always run your benchmarks from the same git module.  Everything should be included in there or be a submodule.  

