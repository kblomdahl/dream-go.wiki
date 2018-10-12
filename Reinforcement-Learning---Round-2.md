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

The initial weights were trained from human games from FoxWQ over a total of 115,100 steps using a batch size of 512. This gave a policy accuracy of 51.46% and a value accuracy of 66.27%:

```
     Running target/debug/deps/network_sanity-dda8ac09dcf71d3c

running 13 tests
test ladder_2 ... ok
test ladder_1 ... ok
test ladder_3 ... ok
test seki_1 ... FAILED
test seki_4 ... ok
test seki_3 ... FAILED
test seki_2 ... ok
test bent_four_1 ... ok
test end_1 ... FAILED
test dead_dragon_4 ... ok
test dead_dragon_1 ... ok
test dead_dragon_2 ... ok
test dead_dragon_3 ... ok
```
