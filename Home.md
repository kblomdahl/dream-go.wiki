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

Six planes are used to encode the number of liberties of the group each vertex on the board belongs to. The first plane indicates whether a vertex has exactly one liberty, the second plane whether the vertex has exactly two liberties, etc.
</li>
<li value="9">
<b>Our liberties after move</b>

This is a one move look-a-head to make the engine able to detect ladders. The number if encoded as six binary planes similar to <b>our liberties</b>.
</li>
<li value="15">
<b>Our territory (closest to our vertex)</b>

Whether the closest stone to this (empty) vertex is our colour. This plane exists to help the engine with scoring, but might be too simplistic.
</li>
<li value="16">
<b>Our vertices</b>

The vertices of the current, and the five previous board, that contains a stone of our colour.
</li>
<li value="22">
<b>Opponent liberties</b>
</li>
<li value="28">
<b>Opponent territory (closest to opponent vertex)</b>
</li>
<li value="29">
<b>Opponent vertices</b>
</li>
</ol>