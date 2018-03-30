# Reinforcement Learning (Round 2)

Introduction to be written

## Distributed Environment

The distributed training environment is setup across AWS and my local home network, the main cost comes from the workers running on `NVIDIA TESLA V100`, but using spot requests one can run two for the price of one and they do not seem to be in very high demand at the moment:

| Instance | Role | Cost per Hour |
| --- | --- | ---: |
| `t2.nano` | Database | $0.007 |
| `gtx 1080 ti` | Trainer | $0.000 |
| `p3.2xlarge` | Worker | $1.163 |
| `p3.2xlarge` | Worker | $1.163 |

## Initial weights

The initial weights were trained from human games over a total of 245,760 steps using a batch size of 512. This gave a policy accuracy of 56.51% and a value accuracy of 70.49%. This is good compared to the previous attempt where the value accuracy was about 5 percentage units lower. It fails the _dead dragon_ tests, but succeeds in all other unit tests we use to detect bad network behaviour:

```
     Running target/debug/deps/network_sanity-affe154ff53e3e83

running 7 tests
test ladder_2 ... ok
test ladder_1 ... ok
test ladder_3 ... ok
test dead_dragon_1 ... FAILED
test dead_dragon_3 ... FAILED
test dead_dragon_2 ... FAILED
test end_1 ... ok
```

During some non-scientific sanity checks it beat _GNU Go_, _Ray_, and _Leela 0.11_ in an even match-up, due to the non-scientific nature of these tests we cannot draw any conclusions from this other than the fact that it knows how to play Go and that the tree search works properly.