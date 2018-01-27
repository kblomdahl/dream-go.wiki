Welcome to the dream-go wiki!

## Neural Network Architecture
The neural network architecture is exactly the same as the one used by AlphaGo Zero, with the exception that is only has 128 channels, and has 34 (binary) input features planes:

<ol>
<li value="1">
<b>A constant plane filled with ones</b>

This exists to make it easier for the network to detect whether a move occurred at the border of the board as otherwise there is no real way for the network to get a spatial context of the given move.
</li>
<li value="2">
<b>A constant plane filled with ones if we are black</b>

This is necessary because White gets a 7.5 points handicap, and this needs to be accounted for in the scoring.
</li>
<li value="3">
<b>Our liberties</b>

Six planes are used to encode the number of liberties of our group has. The first plane indicates whether a group has exactly one liberty, the second plane whether the vertex has exactly two liberties, etc.
</li>
<li value="9">
<b>Our liberties after move</b>

This is a one move look-a-head to make the engine able to detect ladders. The number is encoded as six binary planes similar to <b>our liberties</b>.
</li>
<li value="15">
<b>Our vertices</b>

The vertices of the current, and the five previous board, that contains a stone of our colour.
</li>
<li value="21">
<b>Opponent liberties</b>
</li>
<li value="27">
<b>Opponent vertices</b>
</li>
<li value="33">
<b>Is ladder capture</b>

Whether playing at each vertex captures the stone it gives atari to in a ladder.
</li>
<li value="34">
<b>Is ladder escape</b>

Whether playing at each vertex creates a broken ladder.
</li>
</ol>