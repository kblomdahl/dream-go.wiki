# Progressive upscaling of the problem
It might be possible to train a network faster by using a small initial board size, and once it converges increase the board size while keeping as many of the neural network weights as possible.

Possible workflow to accomplish this:

1. Start from scratch with a 5x5 board.
2. Learn from self-play fairly, This should be quick since a 5x5 board only has, at most, _25_ valid moves meaning the number of monte carlo simulations can be significantly lower, the average number of moves per game is a lot lower, and the neural network has a smaller image to process.
2. The _policy heads_ feed forward weights (which are the only weights that depends on board size) are stretched so that they contain duplicates of of the _centre_ weights.
3. Repeat from step two.

Idea was coined by [Arne Andersson](http://user.it.uu.se/~arnea/) during a break at work.