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

Once the _value head_ was thrown away and re-trained based on policy play from the network generated in step 1 we got an accuracy of 57.8% for the _value head_ (the policy head was not changed so it remains the same) on the test set of professional games. This is lower than in step 1, which is somewhat expected since the original dataset was large enough to not overfit the _value head_ but suggests that this might be a viable approach.

```
$ cargo run -- --policy-play > policy_play.sgf
$ ./tools/sgf2balance.py < policy_play.sgf > policy_play_bal.sgf
$ cargo run -- --dataset policy_play_bal.sgf > policy_play.bin
$ python tools/bootstrap.py --reset --reset-lr --only-value policy_play.bin 
$ python tools/bootstrap.py --verify test.bin 
```

### Tournament between the different versions
We now have three different weights that are worth investigating, the original weights trained only using supervised learning for a long time (`dg-4623b5b`), the new supervised weights from step 1 (`dg-next`), and the ones with a re-trained _value head_ (`dg-nnext`).

```
                   vs 1. ./dg-4623b5b  vs 2. ./dg-next     vs 3. ./dg-nnext    
1. ./dg-4623b5b    -                   8 - 12              13 - 7              
3. ./dg-nnext      7 - 13              13 - 7              -                   
2. ./dg-next       12 - 8              -                   7 - 13              
```

The results, which suggest that `dg-4623b5b` > `dg-nnext` > `dg-next` > `dg-4623b5b` suggests that they are essentially the same, or that the difference is sufficiently small that 20 games between each engine are too few. This implies that the _value head_ trained from pure policy play is no weaker than one learned from supervised games **when it does not overfit**.

This suggest that training a network with the two step process is viable.

## Experiments with self-play games
TODO