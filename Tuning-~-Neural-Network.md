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

## Larger batch size
The monte carlo tree search evaluate the neural network in batch sizes up-to 8 as indicated by the _DeepMind_ paper. However this number seems a bit arbitrary, and since the neural network is the bottleneck of the search it might be better to use a bigger batch size. To this effect we test running with a batch size equal to the number of threads used (_16_ on my machine).

Changing the batch size could have two effects:

* Runtime performance, since the GPU is more saturated with a larger batch size.
* Play strength, since this may affect which nodes the MCTS pick for evaluation. However the theory is that since the bottleneck was the neural network evaluation anyway, all threads finished in-between each evaluation anyway.

If this initial experiments proves to be true, then one could change the monte carlo search algorithm to use [green threads](https://en.wikipedia.org/wiki/Green_threads) to gather all moves in the search tree that can be evaluation in parallel instead of artificially limiting ourselves to some constant. The issue with this approach would be that you might end up with a serial `Search -> Evaluate -> Search -> ...` loop instead of performing both in parallel.

To this effect some hybrid between these two approaches are probably desirable, where you use some number of green threads per real thread, say _4_, and use a larger batch size with the observation that most of the time the neural network works as I/O, to which this style of implementation has historically been applied to great effect. The choice of green threads instead of standard POSIX threads also needs to be investigated, but there are two reasons as for why I am afraid of using POSIX threads:

* Contention between spin-locks during probes into the monte carlo search tree, if a POSIX threads context-switch while holding a spin-lock.
* One can more easily regulate the impact of the program on the users system without any loss in parallelism.

### Batch size equals to the number of threads
This is the result of a playoff between different versions of the program. The expected result is that they are all hovering around 50% win rate.

* `dg-16-8` - `num_threads = 16`,  `batch size = 8`
* `dg-16-16` - `num_threads = 16`,  `batch size = 16`
* `dg-64-16` - `num_threads = 64`,  `batch size = 16`
* `dg-64-32` - `num_threads = 64`,  `batch size = 32`

As can be observed from the benchmarks, there is a minimal performance improvement beyond a batch size of 16 (may be platform specific). But it seems beneficial to increase the default number of threads to 64 and the batch size to 16 as the change in playing strength is within the margin of error.

```
# Played 178 games between all engines, outputting the confidence
# interval for each engine winning against every other engine.

                      vs 1. ./dist/dg-16-8   vs 2. ./dist/dg-16-16  vs 3. ./dist/dg-64-16  vs 4. ./dist/dg-64-32  
2. ./dist/dg-16-16    61% - 72%              -                      32% - 42%              57% - 67%              
3. ./dist/dg-64-16    41% - 52%              58% - 68%              -                      50% - 61%              
1. ./dist/dg-16-8     -                      28% - 39%              48% - 59%              48% - 59%              
4. ./dist/dg-64-32    41% - 52%              33% - 43%              39% - 50%              -                      
```

### Benchmark `NUM_THREADS=16` `BATCH_SIZE=8`
```
real	6m13,626s
user	13m18,485s
sys	0m59,207s
-rw-r--r-- 1 kalle kalle 554K dec 16 19:51 t.sgf
```

Benchmark result is 0,01122142

### Benchmark `NUM_THREADS=16` `BATCH_SIZE=16`
```
real	5m40,573s
user	14m33,657s
sys	0m57,821s
-rw-r--r-- 1 kalle kalle 534K dec 16 19:45 t.sgf
```

Benchmark result is 0.0106

### Benchmark `NUM_THREADS=64` `BATCH_SIZE=16`
```
real	8m23,176s
user	21m43,256s
sys	1m41,127s
-rw-r--r-- 1 kalle kalle 834K dec 16 20:00 t.sgf
```

Benchmark result is 0.010051958

### Benchmark `NUM_THREADS=64` `BATCH_SIZE=32`
```
real	6m1,256s
user	15m42,888s
sys	1m11,523s
-rw-r--r-- 1 kalle kalle 577K dec 16 20:06 t.sgf
```

Benchmark result is 0.010427499

## Transposition Table
A transposition table was implemented to avoid computing the neural network for the same input twice. This can happen because of transposition, e.g. because playing `d4 q16 d16` is the same as playing `d16 q16 d4`.

This may result is slightly different play compared to before because we lose entropy introduced by symmetry. Previously each evaluation of the same position may use a different symmetry, however now, due to memoization, the same symmetry is always used for the same board position so long as the entry is still in the transposition table.

This should result in a performance improvement, especially during long self-play sessions where especially the first few opening moves are largely the same:

```
$ time ./target/release/dream_go --self-play 5 > self_play.sgf 

real	6m30,723s
user	19m22,639s
sys	1m21,313s
$ ls -lh self_play.sgf 
-rw-r--r-- 1 kalle kalle 675K dec 17 21:35 self_play.sgf
```

This gives a benchmark result of 0.00962963, which is 4% better than without the table (which can be observed from the previous section).

## `7` vs `19` intermediate layers
Another approach to decrease the network size is to decrease the number of intermediate residual blocks in the network from the original 19 to something smaller. Doing this has several potentially problematic side-effects:

* It reduces the peripheral vision of the network since it can now only see _x_ steps around each vertex instead of the entire board (as with _19_ layers).
* It means the network has less room to store embedded patterns.

Overall it means such a small network should be significantly weaker than a full _19_ layer network. The question is how much weaker, since as benchmarks shows such a network is also significantly faster.

### Benchmark with `7` intermediate layers
```
test batch_size_01 ... bench:     783,793 ns/iter (+/- 55,443)
test batch_size_02 ... bench:     892,485 ns/iter (+/- 3,457)
test batch_size_04 ... bench:   1,231,796 ns/iter (+/- 19,759)
test batch_size_08 ... bench:   1,897,265 ns/iter (+/- 11,329)
test batch_size_16 ... bench:   3,427,214 ns/iter (+/- 51,939)
test batch_size_32 ... bench:   6,542,586 ns/iter (+/- 54,605)
test batch_size_64 ... bench:  12,515,124 ns/iter (+/- 92,716)
```

### Playing strength
To test this a network with `7` intermediate layers was trained to achieve a 50% policy accuracy and 67% value accuracy on a testing dataset of profession games. These results are similar to the accuracy that our `19` layer network achieved on paper.

When match against each other, the final score between the two network were 7 - 1 in favour of the `19` layer network. This suggests that it is too small to contain the information necessary for a high leve of play.