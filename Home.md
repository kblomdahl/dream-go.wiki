Welcome to the dream-go wiki!

# Neural Network Architecture

Since the neural network architecture suggested by DeepMind seems to have huge trouble identifying _Life & Death_ correctly, and seems to have a tendency to memorize sequences of play instead of generalizing. We suggest an alternative set of input features that seeks to include more domain information, and helps to solve some of these problems.

## Input features

I suggest the following input features:

* **Global properties**
  * If the current player is black
  * If the current player is white
  * If any move violates the super-ko rule
* **Board state**
  * Our vertices
  * Opponent vertices
  * The most recent moves (one-hot)
* **Liberties**
  * [Thermometer encoding](https://openreview.net/forum?id=S18Su--CW) of the number of liberties of each vertex that belongs to the current player.
  * [Thermometer encoding](https://openreview.net/forum?id=S18Su--CW) of the number of liberties a stone would have it is was played by the current player.
  * [Thermometer encoding](https://openreview.net/forum?id=S18Su--CW) of the number of liberties of each vertex that belongs to the opponent.
* **Additional features**
  * If playing at each vertex violates the _super-ko_ rule
  * If playing at each vertex is a successful ladder capture
  * If playing at each vertex is a successful ladder escape

If we store the six most recent moves, and up to six liberties for each thermometer encoding then we get a total of 32 input features. This is a nice number that is a multiple of four, as required by DP4A.

## Layers

The overall architecture is mostly the same as the one used by DeepMind in their [AlphaZero article](https://deepmind.com/blog/alphago-zero-learning-scratch/), except each residual block has additional layers that takes care of dilation and global properties. The network is also rather shallow comparatively to allow for faster computations (since we have a lot of additional dilations and global properties):

```
input
  │
  C₀
  ├───┬───┬───┐         ⌇
  │   │   │   │         ⌇
  R₀  Rₘ  Rₙ  Rₚ───┐    ⌇
  │   │   │   │    │    ⌇  These layers are what is called a "residual block"
  │   │   │  max  avg   ⌇  They are repeated nine times, or 40 times as in AlphaZero.
  ├───┴───┴───┴────┘    ⌇
  Rₜ                    ⌇
  │                     ⌇
 ... ──────┐
  │        │
  Cₚ       Cₓ
  │        │
 ...      ...
  │        │
policy   value
```