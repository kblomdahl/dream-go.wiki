# Neural Network Architecture

Since the current neural network architecture seems to have huge trouble identifying _Life & Death_ correctly, and seems to have a tendency to memorize sequences of play instead of generalizing. I suggest we change the features, and the architecture of the neural network such that it does not contain historic data, but uses dilation, thermometer encoding, and embedded features.

# Input features

I suggest the following input features, 

* **Global properties**
  * If the current player is black
  * If the current player is white
  * If any move violates the super-ko rule
* **Board state**
  * Embedding of the 3x3 pattern around each vertex (there are at most 22,923 patterns)
* **Liberties**
  * [Thermometer encoding](https://openreview.net/forum?id=S18Su--CW) of the number of liberties of each vertex that belongs to the current player.
  * [Thermometer encoding](https://openreview.net/forum?id=S18Su--CW) of the number of liberties of each vertex that belongs to the opponent.
* **Additional features**
  * If playing at each vertex violates the _super-ko_ rule
  * If playing at each vertex is a successful ladder capture
  * If playing at each vertex is a successful ladder escape

There are a few variables that are still undecided:

* How many features to allocate to the recent moves?  (DeepMind uses 8)
* How many features to allocate to the liberty count?  (DeepMind uses 6)

This would bring us to a total of 18 + _number of embedding_ features. If we want to have the feature count be a multiple of 4 then we can use 6, 10, or 14 embedded channels.

# Neural network architecture

The overall architecture is still the same as the one used by DeepMind in their [AlphaZero article](https://deepmind.com/blog/alphago-zero-learning-scratch/), with additional layers to handle the embeddings. The network is also rather shallow comparatively to allow for faster computations (we're trying to trade-off a slightly weaker neural network for deeper tree search).

