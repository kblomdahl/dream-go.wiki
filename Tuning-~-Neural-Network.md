# Version 0.4.0
Up to and including release v0.4.0 _Dream Go_ was used 20 blocks, and 256 channels in its neural network.

## `128` vs `256` channels
Decreasing the number of channels give roughly a _2x_ to _4x_ speed-up, but should come at a cost of accuracy. To tell how large of a decrease in strength it would be to drop from 256 channels to 128 channels the following experiment was ran.

* A new network was trained using the `bootstrap.py` script, modified to only contain _128_ channels.
* The code was modified to only use _128_ channels.
* The new binary, with the new network, was matching against v0.4.0 using the `referee.py` script.

There are a few flaws in this approach:

1. The two network were trained on slightly different data-sets (about 30% different), so any change in playing strength could be attributed to different training data.
2. The _128_ network was trained for approximately _140k_ steps with a batch size of _512_, the _256_ network was trained for approximately _240k_ steps with a batch size of _256_. This gives an advantage to the _128_ network in terms of *per weight training* (whatever that means).

```
$ python tools/referee.py 20 "./dist/dg-128" "./dist/dg-256" > puct_128_vs_puct_256.sgf 
# Played 20 games between all engines, outputting the confidence
# interval for each engine winning against every other engine.

                    vs 1. ./dist/dg-128  vs 2. ./dist/dg-256  
2. ./dist/dg-256    48% - 62%            -                    
1. ./dist/dg-128    -                    38% - 52%            
```

Looking at the exact games the final score was 11-9 in favour of _128_ (which contradict the output from the referee). This means any difference between the two networks are within the margin for error and we do not have to worry about playing strength at this point in time.

Next we will look at the performance difference between the _128_ and _256_ channel networks by playing five self-play games and then normalizing by the file size of the SGF files. This is a bit sloppy, since we would prefer to normalize by the number of moves, but is close enough.

### Self-play `128`
```
$ time dist/dg-128 --self-play 5 > self_play_128.sgf

real	6m15,664s
user	14m30,809s
sys	1m10,074s
$ ls -lh self_play_128.sgf 
-rw-r--r-- 1 kalle kalle 663K dec 10 18:05 self_play_128.sgf
```

Normalized real time is: _6.25 / 663 = 0.00942684766_

### Self-play `256`
```
$ time dist/dg-256 --self-play 5 > self_play_256.sgf

real	13m21,901s
user	18m5,763s
sys	2m14,242s
$ ls -lh self_play_256.sgf 
-rw-r--r-- 1 kalle kalle 484K dec 10 18:21 self_play_256.sgf
```

Normalized real time is: _13.3 / 484 = 0.0274793388_

### Conclusion

As can be observed from the above examples and the benchmarks dropping the number of channels from _256_ to _128_ gives about a 3x speed-up with no observable loss of strength.

## Infinite batch size
The monte carlo tree search evaluate the neural network in batch sizes up-to 8 as indicated by the _DeepMind_ paper. However this number seems a bit arbitrary, and since the neural network is the bottleneck of the search it might be better to use a bigger batch size. To this effect we test running with a batch size equal to the number of threads used (_16_ on my machine).

Changing the batch size could have two effects:

* Runtime performance, since the GPU is more saturated with a larger batch size.
* Play strength, since this may affect which nodes the MCTS pick for evaluation. However the theory is that since the bottleneck was the neural network evaluation anyway, all threads finished in-between each evaluation anyway.

If this initial experiments proves to be true, then one could change the monte carlo search algorithm to use [green threads](https://en.wikipedia.org/wiki/Green_threads) to gather all moves in the search tree that can be evaluation in parallel instead of artificially limiting ourselves to some constant. The issue with this approach would be that you might end up with a serial `Search -> Evaluate -> Search -> ...` loop instead of performing both in parallel.

To this effect some hybrid between these two approaches are probably desirable, where you use some number of green threads per real thread, say _4_, and use a larger batch size with the observation that most of the time the neural network works as I/O, to which this style of implementation has historically been applied to great effect. The choice of green threads instead of standard POSIX threads also needs to be investigated, but there are two reasons as for why I am afraid of using POSIX threads:

* Contention between spin-locks during probes into the monte carlo search tree, if a POSIX threads context-switch while holding a spin-lock.
* One can more easily regulate the impact of the program on the users system without any loss in parallelism.

### Batch size equals to the number of threads
This is the result of a playoff between two version of the program.

* `dg-cafeb18e` - `num_threads = 16`,  `batch size = 8`
* `dg` - `num_threads = 16`,  `batch size = 16`

```
Cooking at the moment
```