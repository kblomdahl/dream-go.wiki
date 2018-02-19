Welcome to the dream-go wiki!

## Neural Network Architecture

The neural network architecture is exactly the same as the one used by AlphaGo Zero, with the exception that is only has 128 channels, and has 36 (binary) input features planes. The percentage after the title indicates accuracy loss if said feature is set to zero:

<ol>
<li value="1">
<b>A constant plane filled with ones</b> (policy -39.1%, value -9.8%)

This exists to make it easier for the network to detect whether a move occurred at the border of the board as otherwise there is no real way for the network to get a spatial context of the given move.
</li>
<li value="2">
<b>A constant plane filled with ones if we are black</b> (policy 0.0%, value -2.4%)

This is necessary because White gets a 7.5 points handicap, and this needs to be accounted for in the scoring.
</li>
<li value="3">
<b>Our liberties</b> (policy -12.5%, value -10.9%)

Six planes are used to encode the number of liberties of our group has. The first plane indicates whether a group has exactly one liberty, the second plane whether the vertex has exactly two liberties, etc.
</li>
<li value="9">
<b>Our liberties after move</b> (policy -36.4%, value -11.0%)

This is a one move look-a-head to make the engine able to detect ladders. The number is encoded as six binary planes similar to <b>our liberties</b>.
</li>
<li value="15">
<b>Our vertices</b> (policy -35.9%, value -11.0%)

The vertices of the current, and the five previous board, that contains a stone of our colour.
</li>
<li value="21">
<b>Opponent liberties</b> (policy -18.3%, value -9.8%)
</li>
<li value="27">
<b>Opponent vertices</b> (policy -24.5%, value -9.1%)
</li>
<li value="33">
<b>Is ladder capture</b> (policy -0.0%, value -0.0%)

Whether playing at each vertex captures the stone it gives atari to in a ladder.
</li>
<li value="34">
<b>Is ladder escape</b> (policy +0.1%, value +0.1%)

Whether playing at each vertex creates a broken ladder.
</li>
<li value="35">
<b>Is point only reachable from our vertices</b> (policy -0.0%, value +0.1%)

Whether each vertex belongs to the us according to the TT-rules.
</li>
<li value="36">
<b>Is point only reachable from opponent vertices</b> (policy -0.3%, value -0.3%)

Whether each vertex belongs to the opponent according to the TT-rules.
</li>
</ol>

As an additional test, removing all historic planes from the input reduce the accuracy of the policy head by 30.8% and the value head by 11.0%.
