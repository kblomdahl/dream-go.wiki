```
UCT = value + prior * exp_bonus * sqrt(total_n) / (count + 1)

UCT_1 = value_1 + prior_1 * exp_bonus * sqrt(n + count_1 + count_2) / (count_1 + 1)
UCT_2 = value_2 + prior_2 * exp_bonus * sqrt(n + count_1 + count_2) / (count_2 + 1)
```

UCT_2 > UCT_1
