The current architecture is pretty bad at actually playing the game, and mostly works because of the _brute force_ of the neural network size. But purely relying on the size of the neural network does not address any of the main concerns:

- The architecture does not actually understand what the score of the game is, nor how to score the game.
- The architecture does not actually understand what moves are valid, since we prune them from the policy.
- The interpretation of the _policy head_ output is not well understood.
- The interpretation of the _value head_ output is not well understood.
  - MCTS is designed to work with a percentage chance to win, which the _value head_ does not represent.

# Oracle Architecture

```
 ╭─────────────────────────────────────────────────────────────────╮
 │   ╔═════════════╗                                               │
 │   ║ Board State ║                                               │
 │   ╟─────────────╢                           ╭───▶ Policy        │
 ╰─▶ ║   Policy    ║          ╔══════════╗     │                   │
     ╟─────────────╢ ───────▶ ║  Oracle  ║ ────┼───▶ Next Policy ──╯
 ╭─▶ ║  Territory  ║          ╚══════════╝     │
 │   ╟─────────────╢                           ╰───▶ Territory ────╮
 │   ║     ???     ║                                               │
 │   ╚═════════════╝                                               │
 ╰─────────────────────────────────────────────────────────────────╯
```

This architecture will feed it's output into the next move, in a recursive manner. This will allow us to train it in the same way an LSTM can be trained by unrolling it 8 steps at a time and fitting the _policy_, and the _next policy_ to the one recorded in the game, and the _territory_ to the final territory of the game.

During tree search the _policy_ and the _territory_ can be read from the parent node.