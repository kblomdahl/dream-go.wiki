# Version 0.4.0
There are currently two parameters in the _Monte Carlo Tree Search_ (MCTS) that are magical constants:

* `exploration_rate` The constant _c_ in the UCT formula.
* `rave_bias` The constant _b_ in the minimum MSE schedule used to determine the _Rapid Action Value Estimate_ (RAVE) mixing constant.

In version 0.4.0 these two are based on _best guess_ and some internal testing. But more rigorous methodology should be used to determine these values. The best candidate for doing so seems to be [CLOP](https://www.remi-coulom.fr/CLOP/), which is a widely used tool for black box optimization of game parameters.

## Opponents
To be able to determine whether a parameter configuration is better than some other configuration we need some opponents so that we can measure the win rate. These opponents needs to be of appropriate strength so that _only_ parameter tuning can make some difference. The chosen opponents for some first attempt is:

* [GNU Go 3.4](http://www.gnu.org/software/gnugo/) - As control, it should always lose.
* [Leela 0.11.0](https://www.sjeng.org/leela.html) - With OpenCL support and a playout limit of _5000_.
* [Pachi 11.0](https://github.com/pasky/pachi) - With UCT engine and a simulation limit of _10000_.

### GNU Go 3.4
```
Not yet done
```

### Leela 0.11.0
```
Not yet done
```

### Pachi 11.0
```
Not yet done
```

## Verification
To verify any change in strength we will play against _Dream Go v0.4.0_.

```
Not yet done
```