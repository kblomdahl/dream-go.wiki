# Training Procedure
To alleviate our lack of data when in training the _value head_, I suggest a two stage training procedure that splits the training of the two heads into separate, but interleaved steps:

1. Train both the _policy_ and _value head_ from scratch on the augmented data generated from full self-play.
2. Re-train only the _value head_, while keeping the _intermediate tower_ and _policy head_ weights from step 1 constant, on non-augmented policy-only self-play games.

This should work better because, as can be observed in _Training Procedure (Try 1)_, the _policy head_ did not overfit too badly even for relatively small data-sets of only about 2,000 self-play games, and even though the _value head_ overfits the data the _intermediate tower_ has now been forced to incorporate the features necessary to score a game into its representation.

In step 2 we will throw away the _value head_, and force it to learn a new representation based on sufficient (but lower quality) data from the learned policy. This new _value head_ should learn something useful since it only contains about 93,162 weights and generating that many policy self-play games is fairly easy (would take about 6 to 13 hours).

If step 2 does not produce anything useful it might be useful to relax the constraint on the _intermediate tower_ during step 2 as well, but that would require more policy self-play games since we now have many more weights (about 23,592,960) we must avoid overfitting. However we probably do not need the full amount of policy self-play games since we could perform some data augmentation and pluck multiple positions and symmetries from each game.

## Separate policy and value networks
If one takes this approach, it brings up the question of whether the policy and value networks should not just be split into completely separate towers instead, since we are now training them individually. I believe they should still share the same network for two reasons:

* As observed by DeepMind the dual head approach serves as regularization, and we are optimizing for both the value and policy head during both steps (even if the weights are constant) so we should still get this regularization effect.
* Performance wise it should be better to have a merged network instead of two network that does almost the same thing.

## Experiment on human games
To test this hypothesis with known _good_ data that the policy head will not overfit, we decided to try it on human games before attempting it on self-play. To this effect a dataset containing 1,507,788 human expert games was used for step 1 resulting in about a 49.9% accuracy for the _policy head_ and a 64.2% accuracy for the _value head_ when tested post-training against a completely different set of professional games.

``` The rest of the experiment has not yet concluded ```