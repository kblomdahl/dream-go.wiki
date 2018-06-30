# Reinforcement Learning (Round 2)

Introduction to be written

## Distributed Environment

The distributed training environment is setup on my local home network, with the trainer and evaluator sharing the same GPU.

| Instance | Role | Cost per Hour |
| --- | --- | ---: |
| `t2.nano` | Database | $0.007 |
| `gtx 1080 ti` | Evaluator | $0.000 |
| `gtx 1080 ti` | Trainer | $0.000 |
| `gtx 1080 ti` | Worker | $0.000 |

## Initial weights

The initial weights were trained from human games over a total of 79,700 steps using a batch size of 1024. This gave a policy accuracy of 51.12% and a value accuracy of 68.46%. The weights fails most of the network sanity tests. This is expected since the human games contains very few examples of huge dead dragons (and ladders):

```
     Running target/debug/deps/network_sanity-f960aed8fe82ec1b

running 13 tests
test ladder_1 ... ok
test ladder_2 ... ok
test ladder_3 ... ok
test dead_dragon_1 ... ok
test dead_dragon_2 ... FAILED
test dead_dragon_3 ... FAILED
test dead_dragon_4 ... FAILED
test seki_1 ... FAILED
test seki_2 ... FAILED
test seki_3 ... FAILED
test seki_4 ... FAILED
test end_1 ... FAILED
test bent_four_1 ... FAILED
```
