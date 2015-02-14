Once you've figured out how to upload data to the fusion table of your choice, there's a big remaining question: *how do you use all those fields in the table?*

However, before thinking about what any of these fields mean, you must know two things:

 * __HSBencher runs multiple trials per row it actually uploads__ - thus each row represents a "complete benchmark result" not an individual program execution.
 * __HSBencher has way too many builtin fields__

# Intended use of core fields

Here are some of the core fields.  First, the independent variables:

 * `PROGNAME`, `ARGS` -- generally benchmarks with the same name and arguments are *comparable* in the sense that they compute the same thing / do the same amount of work, albeit possibly in different ways.

 * `VARIANT`, `THREADS`, `RUNTIME_FLAGS`, `COMPILER`, `COMPILE_FLAGS`, `ENV_VARS` -- these describe exactly which implementation strategy was used to run the benchmark.  Generally looking at different settings for these is what you want to plot when analyzing a given benchmark.

 * TRIALS - how many times each benchmark is run (for statistical rigor)

Then dependent variables:

 * MINTIME, MEDIANTIME, MAXTIME -- the main outcome of most benchmarking runs.  How long did it take.
 * MEDIANTIME_PRODUCTIVITY -- 

 * RETRIES -- this measures how many times the benchmark had to be rerun if it crashed or failed to run succesfully.

# Version control tips

Always run your benchmarks from the same git module.  Everything should be included in there or be a submodule.  

