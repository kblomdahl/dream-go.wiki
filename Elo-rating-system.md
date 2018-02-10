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

This will almost certainly not be solvable using Gaussian elimination. But it should be fairly trivial to solve using a least squares.
One can also anchor the final Elo ratings by fixing the Elo rating of some player to a constant, this might be useful in order to be able to compare it to other sources:

```
R₂ = 1800
```

## Bayesian estimate

The previous method has some significant drawbacks, some other authors has suggested a Bayesian approach.

To compute this we need to estimate the probability given some elo difference `D` of winning as black `P(B₊|D)`, losing as black `P(B₋|D)`, winning as white `P(W₊|D)`, and losing as white `P(W₋|D)`. Given these probabilities and and a game record with 6 black wins, 4 white wins, 2 black loses, and 1 white loses the expected result `P(R|D)` is:

```
P(R|D) = binom(13, 10) P(B₊|D)⁶ P(W₊|D)⁴ P(W₋|D)¹ P(B₋|D)²
```

One can then pick `D` such that the difference between the expected and the observed winrate is minimized for each match-up. For the sake of simplicity one can assume compute `P(B₊|D)` and `P(W₋|D)` using the standard elo formula, and then set the loses as the inverse:

```
P(B₊|D) = 1 / (1 + 10^(D / 400))
P(B₋|D) = 1 - P(B₊|D)
P(W₊|D) = 1 / (1 + 10^(D / 400))
P(W₋|D) = 1 - P(W₊|D)
```

We can further simplify this if we assume the komi is perfect, i.e. `P(B₊|D) = P(W₊|D)`. If this is not the case then the elo difference between playing as black and white has to be determined empirically.