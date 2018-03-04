# Neural Network Architecture

Since the current neural network architecture seems to have huge trouble identifying _Life & Death_ correctly, and seems to have a tendency to memorize sequences of play instead of generalizing. I suggest we change the features, and the architecture of the neural network such that it does not contain historic data, but 


# Input features

I suggest the following input features, 

* **Global properties**
  * If the current player is black
  * If the current player is white
  * If any move violates the super-ko rule
  * Embedding of the number of moves played (capped at 250)
* **Board state**
  * Embedding of the 3x3 pattern around each vertex (there are at most 22,923 patterns)
  * Embedding of the number of liberties of each vertex (maximum number of liberties any one group can have is 211)
* **Additional features**
  * If playing at each vertex violates the _super-ko_ rule
  * If playing at each vertex is a successful ladder capture
  * If playing at each vertex is a successful ladder escape
  * If playing at each vertex is a valid move
* **Playout**
  * If each vertex belonged to the current player at the end of the playout
  * If each vertex belonged to the opponent at the end of the playout

The number of elements to use in each embedding is also interesting, since we will use 128 channels in the residual blocks it would be convenient if the input features ended up as such. There are nine non-embedded input features, so that leaves us with 119 channels:

* **number of moves** ???
* **3x3 pattern** ???
* **liberties** ???

# Neural network architecture

The overall architecture is still the same as the one used by DeepMind in their [AlphaZero article](https://deepmind.com/blog/alphago-zero-learning-scratch/), with additional layers to handle the embeddings. The network is also rather shallow comparatively to allow for faster computations (we're trying to trade-off a slightly weaker neural network for deeper tree search).

