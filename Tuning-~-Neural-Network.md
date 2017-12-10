# Version 0.4.0
Up to and including release v0.4.0 _Dream Go_ was used 20 blocks, and 256 channels in its neural network.

## `128` vs `256` channels
Decreasing the number of channels give roughly a _2x_ to _4x_ speed-up, but should come at a cost of accuracy. To tell how large of a decrease in strength it would be to drop from 256 channels to 128 channels the following experiment was ran.

* A new network was trained using the `bootstrap.py` script, modified to only contain _128_ channels.
* The code was modified to only use _128_ channels.
* The new binary, with the new network, was matching against v0.4.0 using the `referee.py` script.

There are a few flaws in this approach:

1. The two network were trained on slightly different data-sets (about 30% different), so any change in playing strength could be attributed to different training data.
2. The _128_ network was trained for approximately _140k_ steps with a batch size of _512_, the _256_ network was trained for approximately _240k_ steps with a batch size of _256_. This gives aa advantage to the _128_ network in terms of *per weight training* (whatever that means).

```
$ python tools/referee.py 20 "./dist/dg-128" "./dist/dg-256" > puct_128_vs_puct_256.sgf 
# Played 20 games between all engines, outputting the confidence
# interval for each engine winning against every other engine.

                    vs 1. ./dist/dg-128  vs 2. ./dist/dg-256  
2. ./dist/dg-256    48% - 62%            -                    
1. ./dist/dg-128    -                    38% - 52%            
```

Looking at the exact games the final score was 11-10 in favour of _128_ (which contradict the output from the referee). This means any difference between the two networks are within the margin for error and we do not have to worry about playing strength at this point in time.