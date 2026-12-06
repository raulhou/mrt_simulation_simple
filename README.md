A small learning project comparing the WCLS estimator (MRTAnalysis) with a random-intercept mixed model (lme4) in simulated micro-randomised trials of 15 to 50 people, under fixed and state-dependent randomisation. It reports bias, 95% interval coverage and power.

The code was written with an AI coding assistant; I have worked through every line.

The current report in the repo was run with n_reps <- 5 due to time constraints. 

# Usage
knit mrt_simulation_simple.Rmd in R.
Change n_reps <- 500 to run different numbers of simulations.

