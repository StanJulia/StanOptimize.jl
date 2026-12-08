# StanOptimize

StanOptimize.jl wraps `cmdstan`'s `optimize` method to find the posterior
mode (or penalized maximum likelihood estimate) of a Stan Language Program.

`CMDSTAN_HOME` is taken from the environment variable `CMDSTAN` (or
`JULIA_CMDSTAN_HOME`); use `set_cmdstan_home!` to set it otherwise.
StanOptimize re-exports StanBase.

## API

```@autodocs
Modules = [StanOptimize]
```
