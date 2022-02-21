# [Mastering Atari Games with Limited Data](https://arxiv.org/pdf/2111.00210.pdf) (EfficientZero)

This paper introduces three new techniques into the MuZero pipeline, unfortunately only SimSiam seems to be applicable to Go as the rest has to do with minor variations in the value bootstrapping.

# [Model Based Reinforcement Learning for Atari](https://arxiv.org/pdf/1903.00374) (SimPLe)

This paper separate the policy and _world model_ (what mu-zero calls the dynamics functions), and makes use of PPO (which is policy gradient based) to train the policy based on rollouts of the _world model_. This approach is pretty orthogonal to mu-zero, and has historically proven to be not as strong post-training.

# [Bootstrap your own latent: A new approach to self-supervised learning](https://proceedings.neurips.cc/paper/2020/file/f3ada80d5c4ee70142b17b8192b2958e-Paper.pdf) (BYOL)

This provides an alternative to SimSiam, which is an positive contrastive method, that uses a previous checkpoint (or moving average) of itself to predict the representation. This is supposed to prevent a collapse during learning by forcing iterative improvement of the representation.

It is unclear if this approach makes sense if you do not encounter collapse problems, which we have not observed so far in Go.

# [Mastering atari with discrete world models](https://arxiv.org/pdf/2010.02193.pdf) (DreamerV2)

Introduces additional networks to mu-zero (but removes the search, as it is described as too expensive). The _image_ and _transition_ predictor are purely for regularization, while the GRU acts as a transition. The _world_ model is trained separately from the policy, but it is unclear if this is necessary.

- GRU, which takes an initial hidden state from the representation model and combines a sequence of actions to predict the next state. During training one representation per frame is needed for regularization.
- Image predictor, which predicts the next frame from the previous frames representation and an action.
- Transition predictor, which predicts the next representation from the previous representation and an action.

This could be used as a drop-in replacement for mu-zero's representation and dynamics network.

# [Exploring simple siamese representation learning](https://arxiv.org/pdf/2011.10566.pdf) (SimSiam)

This introduces siamese regularization, which is a simplification of BYOL according to the original paper. We have already implemented this, and saw little improvement during supervised learning. But the main claim is that this stability reinforcement learning, so this is probably worth including.
