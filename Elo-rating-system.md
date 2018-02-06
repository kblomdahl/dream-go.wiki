It might be interesting to plot the strength of different weights. This can be done using the [Elo rating system](https://en.wikipedia.org/wiki/Elo_rating_system), where `Wₓₕ` is a win for player `x` over player `h` and `Rₓ` is the elo rating of player `x`:

```
E(W₀₁|R) = 1 / (1 + 10^((R₁ - R₀) / 400))
```

The true value of `E(W|R)` can be computed given a collection of games by simply enumerating the winner of each game. And given a matrix of expected win rates `W` we can compute the expected difference `Dₓₕ` between player `x` and player `h` in Elo rating:

```
E(D₁₀|W) = 400 * log (1 / E(W₀₁|R) - 1) / log 10
```

The absolute Elo rating of each player can then be calculated by setting up a collection of linear equations:

```
R₀ = R₁ + D₀₁
R₀ = R₂ + D₀₂
R₀ = R₃ + D₀₃
...
R₁ = R₂ + D₁₂
R₁ = R₃ + D₁₃
...
```

This will almost certainly not be solvable using Gaussian elimination. But it should be fairly trivial to solve using a maximum likelihood estimate [[1]](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation).
One can also anchor the final Elo ratings by fixing the Elo rating of some player to a constant, this might be useful in order to be able to compare it to other sources:

```
R₂ = 1800
```