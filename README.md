# When Is the Next Token Novel? Sharp Rates for Counts and Neighborhoods

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/when-is-the-next-token-novel-sharp-rates-for-counts-and-neighborhoods.html) | [DOI](https://doi.org/10.5281/zenodo.25718103)

How likely is the next token to have appeared fewer than k times in a dependent sequence?

For n observations of a stationary finite Markov chain with mixing time at most T, the minimax mean squared error for this unconditional probability is of order min(1, kT/n). A penalized scan over window lengths adapts to unknown mixing time and gives sub-Gaussian deviations. The analysis controls the variance of statistics built from the visit pattern of each symbol by conditioning on two sparse subsequences. For estimating the probability that the next state has no previously observed neighbor within a fixed radius, the local packing number replaces the count threshold in the sharp rate.

Keywords: next-token prediction, Markov chains, rare events, missing mass, mixing time, local packing number
