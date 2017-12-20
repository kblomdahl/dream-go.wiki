# Training Procedure
We do not have the same capability to generate data as Google does, so we need to perform some tricks to augment the data further:

* (**8N**) Each symmetry from the dihedral group is applied.
* (**?N**) ?

This allow for an 8x data augmentation, which means that assuming _200_ moves on average per game we need _2e6 / (8 * 200) = 1250_ self-play games to get two million training examples. This may overfit, especially the value head, since many of the board positions will be very similar to each other.

This requires careful monitoring, to accommodate this we will split the self-play games into two sets:

* **80%** will be used to train the model, henceforth called the _training set_.
* **20%** will be used to test the model, henceforth called the _test set_.

After each training pass we will monitor the accuracy of the _policy_ and _value head_ on both the training and test.

Initial attempts had the _value_ head overfit badly in the very early iterations, jumping to 100% accuracy almost instantly. To prevent this, we decreased the weight of the _MSE_ component in the loss function to _0.01_, this seemed to fix the instant overfitting but long term the _value head_ is still a problem since as can be seen in Table&nbsp;1 it still overfits. The _policy head_ on the other hand seems to be performing fine, with an accuracy that only differs very slightly in the _training_ and _test_ set.

<table>
<caption>Table 1: Accuracy over time for 800% data augmentation</caption>
<thead>
<tr><th rowspan="2">Iteration Count</th><th colspan="2">Training Accuracy (%)</th><th colspan="2">Test Accuracy (%)</th></tr>
<tr><th>Policy</th><th>Value</th><th>Policy</th><th>Value</th></tr>
</thead>
<tbody>
<tr><td>10,000</td><td>50.44%</td><td>62.89%</td><td>-</td><td>-</td></tr>
<tr><td>42,000</td><td>60.63%</td><td>78.11%</td><td>55.4%</td><td>53.4%</td></tr>
<tr><td>82,270</td><td>67.24%</td><td>80.98%</td><td>65.4%</td><td>56.2%</td></tr>
<tr><td>103,000</td><td>68.92%</td><td>83.93%</td><td>64.3%</td><td>56.0%</td></tr>
</tbody>
</table>

## Testing
In addition to the training and test accuracies the networks were also matched against each other using the same code (just the network weights differs between the version) using the `referee.py` tool. We played two types of matches, and one with _800_ playouts and one with _1_ playout; the first put emphasis on both the _policy_ and the _value head_, while the later only cares about the _policy head_. For these tests the engines were forbidden from resigning before move 300 to avoid the poor value estimations from resigning too early.

1. In the matches with _800_ playouts the final score was _10 - 0_ in favour of the weights trained from human games.
2. In the matches with _1_ playout the final score was _28 - 22_ in favour of the weights trained from human games.

This suggests that the _policy head_ trained from self-play is only slightly worse than the weights trained from human games but the _value head_ is dragging the quality of the search down as soon as it gets involved.

## Conclusion
There seems to be severe issues with the _value head_ overfitting with our small amount of data, and only decreasing the weight of the MSE component is not enough. The _policy head_ is also overfitting but to a much lesser degree.

I can only see two solutions to this problem:

* We generate more self-play games.
* We come up with some data augmentation that is effective against the _value head_, since the current symmetries only have limited effectiveness.