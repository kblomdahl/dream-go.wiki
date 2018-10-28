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

If we store the six most recent moves, and up to six liberties for each thermometer encoding then we get a total of 32 input features. This is a nice number that is a multiple of four, as required by DP4A, and eight, as required by TC.

### Data augmentation

During training we perform two independent augmentations for the data:

- _Symmetry_, for each training example a random symmetry is picked and applied to the example (and answer).
- _History Erasure_, each training example has a chance to get its history features erased or shuffled:
  - 10% change to get its history features erased.
  - 5% chance to get its history features shuffled.

This totals up to a **24x** data augmentation.

### ~~Adversarial networks~~

~~There are some features of the game that we do not want the network to discover, as they represent bias in the training data. These properties include:~~

1. ~~Whether the current player is black, or white based on the win rate.~~

~~We add an adversarial network in order to avoid the network learning these properties. The training procedure is roughly the following [[1]](https://papers.nips.cc/paper/6699-learning-to-pivot-with-adversarial-networks):~~

- ~~**3x** We train the adversarial network to minimise the loss where the network can accurately predict the given properties.~~
- ~~**1x** We train the main network to minimise its loss, and maximise the loss where the network can accurately predict the given properties.~~