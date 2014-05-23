# HSBencher Overview 

HSBencher is a benchmarking harness written in Haskell and designed to aggregate benchmark data from a distributed execution environment.  [It can be installed from Hackage.](http://hackage.haskell.org/package/hsbencher)

The goal of HSBencher is to run a bunch of benchmarks, each as a single process and as the only thing running on a machine, and then repeat this process, varying across a parameter space.  Properties of these runs (e.g. time elapsed) are recorded and then stored in some kind of database (see "backends" below), where they can be retrieved.

HSBencher works well with using systems like [Jenkins](http://jenkins-ci.org/) to launch benchmark jobs on many machines, while relying on HSBencher to aggregate the benchmark data back to a single place.

## How to use existing HSBencher-equipped benchmark suites.

 * [[Create your own Fusion table]]
 * [[Build the benchmark harness executable]] (e.g. `run-benchmarks.hs`)

## How to develop `run-benchmarks.hs` scripts

### Backends

  * [[DribbleBackend]] -- a simple backend for outputting to a local CSV file.
  * [[FusionTableBackend]] -- Upload data to a Google Fusion Table.
     Corresponds to module HSBencher.Backend.Fusion, package hsbencher-fusion.
  * [[BigQueryBackend]] -- This doesn't exist yet, but is planned for [Tableau](http://www.tableausoftware.com/) integration.

### Build Methods

  * [[BuiltInBuildMethods]] -- rudimentary cabal, ghc, and make `BuildMethod`s that ship with the core `hsbencher` package.
  * [[CustomBuildMethod_HowTo]] --

