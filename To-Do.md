For the system implementation:

- Gather examples. For each example, we need:
    - An algorithm.
    - Distributions of inputs.
    - A set of distribution tests for the input.
    - Desired properties for the output distributions.
- An input *generator* for the application's inputs.
- A run-time checker that implements the distribution test on the input distribution.

For the "paper":

- Theory about the guarantees for fuzz testing.
- Experiments:
    - How often we correctly catch bad distributions (i.e., showing our guarantees empirically).
    - The overhead (cost) of run-time checking.