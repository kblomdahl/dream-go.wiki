# Training Procedure
We do not have the same capability to generate data as Google does, so we need to perform some tricks to augment the data further:

* (**8N**) Each symmetry from the dihedral group is applied.
* (**?N**) ?

This allow for an 8x data augmentation, which means that assuming _200_ moves on average per game we need _2e6 / (8 * 200) = 1250_ self-play games to get two million training examples. This may overfit, especially the value head, since many of the board positions will be very similar to each other.

This requires careful monitoring, to accommodate this we will split the self-play games into two sets:

* **80%** will be used to train the model, henceforth called the _training set_.
* **20%** will be used to test the model, henceforth called the _test set_.

After each training pass we will monitor the accuracy of the _policy_ and _value_ head on both the training and test set. The accuracy for data augmentation ratios between 100% to 800% and its effect on the accuracy of the test and training set can be seen in chart 1.

Chart 1: Cooking at the moment
