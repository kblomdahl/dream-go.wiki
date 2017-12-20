# Version 0.5.0 (Preview) `f046595`
Running benchmarks for price analysis of commit `f046595` with the following configuration:

* `tensor-core` feature enabled
* `Deep Learning AMI with Source Code (CUDA 9, Ubuntu)` AMI on `us-east-1`
* Weights from preview of pre-release 0.5.0. [Download here](https://github.com/Chicoryn/dream-go/releases/download/untagged-913a4130bbcbefa3a2a6/dg050_weights.zip)

## Summary
<table>
<thead>
<tr>
<th colspan="2">Configuration</th>
<th colspan="2">Performance</th>
<th rowspan="2">Price per Game</th>
</tr>
<tr>
<th>Instance Type</th>
<th># Engines</th>
<th>Price / Hour</th>
<th>Games / Hour</th>
</tr>
</thead>
<tbody>
<tr>
<td>NVIDIA GTX 1080 Ti</td>
<td>1</td>
<td>$ 0</td>
<td>40.36</td>
<td>$ 0</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>1</td>
<td>$ 3.06</td>
<td>78.60</td>
<td>$ 0.0389</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>2</td>
<td>$ 3.06</td>
<td>90.02</td>
<td>$ 0.0339</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>3</td>
<td>$ 3.06</td>
<td>90.63</td>
<td>$ 0.0338</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>4</td>
<td>$ 3.06</td>
<td>92.11</td>
<td>$ 0.03322</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>5</td>
<td>$ 3.06</td>
<td>?</td>
<td>$ ?</td>
</tr>
<tr>
<td><tt>p3.2xlarge</tt></td>
<td>6</td>
<td>$ 3.06</td>
<td>?</td>
<td>$ ?</td>
</tr>
</tbody>
</table>

## NVIDIA GTX 1080 Ti ($ 0)
```
test batch_size_01 ... bench:   1,452,455 ns/iter (+/- 38,992)
test batch_size_02 ... bench:   2,002,671 ns/iter (+/- 27,326)
test batch_size_04 ... bench:   3,001,653 ns/iter (+/- 359,190)
test batch_size_08 ... bench:   4,703,958 ns/iter (+/- 95,260)
test batch_size_16 ... bench:   8,465,678 ns/iter (+/- 211,976)
test batch_size_32 ... bench:  16,194,790 ns/iter (+/- 266,742)
test batch_size_64 ... bench:  31,547,554 ns/iter (+/- 2,597,150)
```

```
test f16_128_implicitprecompgemm  ... bench:           0 ns/iter (+/- 0)
test f16_128_winogradnonfused     ... bench:           0 ns/iter (+/- 0)
test f16_256_implicitprecompgemm  ... bench:           0 ns/iter (+/- 0)
test f16_256_winogradnonfused     ... bench:           0 ns/iter (+/- 0)
test f32_128_winograd             ... bench:      21,976 ns/iter (+/- 317)
test f32_256_winograd             ... bench:      72,703 ns/iter (+/- 620)
test i8_128_implicitprecompgemm   ... bench:      31,196 ns/iter (+/- 81)
test i8_256_implicitprecompgemm   ... bench:      52,931 ns/iter (+/- 70)
test i8x4_128_implicitprecompgemm ... bench:      32,366 ns/iter (+/- 130)
test i8x4_256_implicitprecompgemm ... bench:      54,949 ns/iter (+/- 97)
test p16_128_implicitprecompgemm  ... bench:     103,313 ns/iter (+/- 264)
test p16_128_winograd             ... bench:      22,199 ns/iter (+/- 58)
test p16_256_implicitprecompgemm  ... bench:     196,970 ns/iter (+/- 3,762)
test p16_256_winograd             ... bench:      68,958 ns/iter (+/- 490)
```

```
$ time ./dream_go --self-play 5 > self_play.sgf

real	7m26,822s
user	9m21,452s
sys	1m53,883s
$ ls -lh self_play.sgf 
-rw-r--r-- 1 kalle kalle 815K dec 20 13:47 self_play.sgf
```

## AWS `p3.2xlarge` ($ 3.06)

```
test batch_size_01 ... bench:   3,045,977 ns/iter (+/- 11,225)
test batch_size_02 ... bench:   3,036,825 ns/iter (+/- 19,836)
test batch_size_04 ... bench:   3,124,715 ns/iter (+/- 27,894)
test batch_size_08 ... bench:   3,241,507 ns/iter (+/- 14,653)
test batch_size_16 ... bench:   3,692,487 ns/iter (+/- 14,756)
test batch_size_32 ... bench:   5,926,217 ns/iter (+/- 34,319)
test batch_size_64 ... bench:   9,151,382 ns/iter (+/- 62,933)
```

```
test f16_128_implicitprecompgemm  ... bench:      53,458 ns/iter (+/- 122)
test f16_128_winogradnonfused     ... bench:      53,949 ns/iter (+/- 183)
test f16_256_implicitprecompgemm  ... bench:      90,375 ns/iter (+/- 249)
test f16_256_winogradnonfused     ... bench:      92,540 ns/iter (+/- 247)
test f32_128_winograd             ... bench:      59,548 ns/iter (+/- 61)
test f32_256_winograd             ... bench:     125,820 ns/iter (+/- 397)
test i8_128_implicitprecompgemm   ... bench:      59,164 ns/iter (+/- 90)
test i8_256_implicitprecompgemm   ... bench:     107,432 ns/iter (+/- 82)
test i8x4_128_implicitprecompgemm ... bench:      59,211 ns/iter (+/- 55)
test i8x4_256_implicitprecompgemm ... bench:     107,521 ns/iter (+/- 33)
test p16_128_implicitprecompgemm  ... bench:      54,308 ns/iter (+/- 135)
test p16_128_winograd             ... bench:      67,002 ns/iter (+/- 74)
test p16_256_implicitprecompgemm  ... bench:      91,502 ns/iter (+/- 223)
test p16_256_winograd             ... bench:     142,275 ns/iter (+/- 108)
```

### 1x `dream_go`
```
$ time ./dream_go --self-play 5 > data/self_play_1_1.sgf

real	3m49.137s
user	4m59.268s
sys	3m1.660s
$ ls -lh data/self_play_1_1.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 772K Dec 20 14:19 data/self_play_1_1.sgf
```

### 2x `dream_go`
```
$ time ./dream_go --self-play 5 > data/self_play_2_1.sgf

real	6m25.830s
user	6m18.568s
sys	2m39.560s
$ ls -lh data/self_play_2_1.sgf
-rw-rw-r-- 1 ubuntu ubuntu 698K Dec 20 14:27 data/self_play_2_1.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_2_2.sgf               

real    6m56.132s
user    7m2.824s
sys     2m59.324s
$ ls -lh data/self_play_2_2.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 792K Dec 20 14:28 data/self_play_2_2.sgf
```

### 3x `dream_go`
```
$ time ./dream_go --self-play 5 > data/self_play_3_1.sgf

real	10m11.546s
user	9m0.904s
sys	3m35.940s
$ ls -lh data/self_play_3_1.sgf
-rw-rw-r-- 1 ubuntu ubuntu 800K Dec 20 14:39 data/self_play_3_1.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_3_2.sgf 

real    10m29.754s
user    9m19.856s
sys     3m52.056s
$ ls -lh data/self_play_3_2.sgf
-rw-rw-r-- 1 ubuntu ubuntu 840K Dec 20 14:40 data/self_play_3_2.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_3_3.sgf

real    9m13.262s
user    8m5.932s
sys     3m8.992s
$ ls -lh data/self_play_3_3.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 689K Dec 20 14:38 data/self_play_3_3.sgf
```

### 4x `dream_go`
```
$ time ./dream_go --self-play 5 > data/self_play_4_1.sgf

real    12m45.483s
user    10m20.968s
sys     4m10.040s
$ ls -lh data/self_play_4_1.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 739K Dec 20 14:57 data/self_play_4_1.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_4_2.sgf 

real    14m40.632s
user    12m32.908s
sys     6m26.188s
$ ls -lh data/self_play_4_2.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 995K Dec 20 14:59 data/self_play_4_2.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_4_3.sgf

real    12m48.452s
user    10m18.688s
sys     4m8.876s
$ ls -lh data/self_play_4_3.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 706K Dec 20 14:57 data/self_play_4_3.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_4_4.sgf

real    12m9.196s
user    9m51.364s
sys     3m53.160s
$ ls -lh data/self_play_4_4.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 685K Dec 20 14:56 data/self_play_4_4.sgf
```

### 5x `dream_go`
```
$ time ./dream_go --self-play 5 > data/self_play_5_1.sgf

real    18m45.299s
user    15m14.616s
sys     5m59.068s
$ ls -lh data/self_play_5_1.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 881K Dec 20 15:32 data/self_play_5_1.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_5_2.sgf 

real    11m55.281s
user    9m25.060s
sys     3m29.836s
$ ls -lh data/self_play_5_2.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 538K Dec 20 15:25 data/self_play_5_2.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_5_3.sgf

real    16m26.555s
user    13m2.060s
sys     4m56.452s
$ ls -lh data/self_play_5_3.sgf
-rw-rw-r-- 1 ubuntu ubuntu 770K Dec 20 15:30 data/self_play_5_3.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_5_4.sgf

real    17m22.123s
user    13m51.296s
sys     5m14.188s
$ ls -lh data/self_play_5_4.sgf
-rw-rw-r-- 1 ubuntu ubuntu 812K Dec 20 15:31 data/self_play_5_4.sgf
```

```
$ time ./dream_go --self-play 5 > data/self_play_5_5.sgf

real    18m4.519s
user    14m29.920s
sys     5m29.376s
$ ls -lh data/self_play_5_5.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 839K Dec 20 15:32 data/self_play_5_5.sgf
```

### 6x `dream_go`
```
```

```
```

```
```

```
```

```
```

```
```

# Version 0.4.0 `f840c89`
Performance tests of revision `f840c89` on different architectures to determine the best performance / price. All tests that were ran on the amazon cloud were ran using the `Deep Learning AMI with Source Code (CUDA 9, Ubuntu)` AMI.

## Summary
<table>
<thead><tr>
<th>Instance Type</th>
<th># Engines</th>
<th># Games per Hour</th>
<th>Price per Hour</th>
<th>Price per Game</th>
</tr></thead>
<tbody>
<tr>
<td>p2.xlarge</td>
<td>1</td>
<td>6.230529595</td>
<td>$0.9</td>
<td>$0.14445</td>
</tr>
<tr>
<td>p3.2xlarge</td>
<td>1</td>
<td>34.28571429</td>
<td>$3.06</td>
<td>$0.08925</td>
</tr>
<tr>
<td>p3.2xlarge</td>
<td>2</td>
<td>66.27824261</td>
<td>$3.06</td>
<td>$0.0461975</td>
</tr>
<tr>
<td>p3.2xlarge</td>
<td>3</td>
<td>80.99256442</td>
<td>$3.06</td>
<td>$0.03796666667</td>
</tr>
<tr>
<td>p3.2xlarge</td>
<td>4</td>
<td>83.92652651</td>
<td>$3.06</td>
<td>$0.036581875</td>
</tr>
<tr>
<td>p3.2xlarge</td>
<td>6</td>
<td>58.84844362</td>
<td>$3.06</td>
<td>$0.05243083333</td>
</tr>
</tbody>
</table>

## `p2.xlarge` ($0.9 AWS)
Because the _Tesla K80_ lacks certain compute capabilities that are requires for `f16` and `i8` some benchmarks were omitted as they would panic with an `ArchMismatch` exception.

```
test nn::ffi::type_bench::f32_conv_128       ... bench:     132,920 ns/iter (+/- 1,132)
test nn::ffi::type_bench::f32_conv_256       ... bench:     447,704 ns/iter (+/- 2,487)
test nn::tests::batch_size_01                ... bench:   6,394,636 ns/iter (+/- 54,524)
test nn::tests::batch_size_02                ... bench:  10,634,668 ns/iter (+/- 40,974)
test nn::tests::batch_size_04                ... bench:  18,565,976 ns/iter (+/- 160,652)
test nn::tests::batch_size_08                ... bench:  32,097,656 ns/iter (+/- 354,967)
test nn::tests::batch_size_16                ... bench:  59,266,825 ns/iter (+/- 342,905)
test nn::tests::batch_size_32                ... bench: 117,076,828 ns/iter (+/- 2,326,526)
test nn::tests::batch_size_64                ... bench: 234,864,734 ns/iter (+/- 4,851,868)
```

```
$ time ./target/release/dream_go --self-play 5 > self_play.sgf

real	48m9.301s
user	49m59.140s
sys	9m32.172s
$ ls -lh self_play.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 769K Dec 18 05:26 self_play.sgf
```

## `p3.2xlarge` ($3.06 AWS)
These benchmarks were ran with the `tensor-core` feature turned on.

```
test nn::ffi::type_bench::f16_conv_128       ... bench:      53,584 ns/iter (+/- 71)
test nn::ffi::type_bench::f16_conv_256       ... bench:      92,482 ns/iter (+/- 269)
test nn::ffi::type_bench::f32_conv_128       ... bench:      59,289 ns/iter (+/- 61)
test nn::ffi::type_bench::f32_conv_256       ... bench:     124,823 ns/iter (+/- 266)
test nn::ffi::type_bench::i8_conv_128        ... bench:      59,076 ns/iter (+/- 90)
test nn::ffi::type_bench::i8_conv_256        ... bench:     107,320 ns/iter (+/- 114)
test nn::tests::batch_size_01                ... bench:   3,134,272 ns/iter (+/- 20,861)
test nn::tests::batch_size_02                ... bench:   3,158,071 ns/iter (+/- 20,891)
test nn::tests::batch_size_04                ... bench:   3,276,771 ns/iter (+/- 23,734)
test nn::tests::batch_size_08                ... bench:   3,411,900 ns/iter (+/- 27,049)
test nn::tests::batch_size_16                ... bench:   3,738,877 ns/iter (+/- 24,245)
test nn::tests::batch_size_32                ... bench:   5,603,539 ns/iter (+/- 47,890)
test nn::tests::batch_size_64                ... bench:   9,310,321 ns/iter (+/- 50,862)
```

```
$ time ./target/release/dream_go --self-play 5 > self_play.sgf

real	8m45.569s
user	38m50.316s
sys	1m42.016s
$ ls -lh self_play.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 890K Dec 18 05:26 self_play.sgf
```

### 2x `dream_go` (running at the same time)
```
$ time ./target/release/dream_go --self-play 5 > self_play_9.sgf

real	9m17.883s
user	19m3.840s
sys	2m13.204s
$ ls -lh self_play_9.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 801K Dec 18 06:26 self_play_9.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_10.sgf

real	8m50.531s
user	17m24.568s
sys	2m3.472s
$ ls -lh self_play_10.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 729K Dec 18 06:26 self_play_10.sgf
```

### 3x `dream_go` (running at the same time)
```
$ time ./target/release/dream_go --self-play 5 > self_play_6.sgf

real	11m20.911s
user	16m28.460s
sys	2m39.392s
$ ls -lh self_play_6.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 723K Dec 18 06:15 self_play_6.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_7.sgf

real	12m1.133s
user	19m49.312s
sys	2m45.780s
$ ls -lh self_play_7.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 837K Dec 18 06:16 self_play_7.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_8.sgf

real	10m9.714s
user	14m34.916s
sys	2m24.296s
$ ls -lh self_play_8.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 668K Dec 18 06:14 self_play_8.sgf
```

### 4x `dream_go` (running at the same time)
```
$ time ./target/release/dream_go --self-play 5 > self_play_4.sgf

real	14m10.298s
user	17m47.460s
sys	3m2.612s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_4.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 737K Dec 18 05:43 self_play_4.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_3.sgf

real	15m47.787s
user	22m25.872s
sys	3m29.220s
$ ls -lh self_play_3.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 865K Dec 18 05:44 self_play_3.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_2.sgf

real	13m41.935s
user	16m47.504s
sys	3m0.728s
$ ls -lh self_play_2.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 703K Dec 18 05:42 self_play_2.sgf
```

```
$ time ./target/release/dream_go --self-play 5 > self_play_1.sgf

real	13m45.227s
user	17m2.452s
sys	2m59.780s
$ ls -lh self_play_1.sgf
-rw-rw-r-- 1 ubuntu ubuntu 713K Dec 18 05:42 self_play_1.sgf
```

### 6x `dream_go` (running at the same time)
```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_11.sgf

real	29m25.600s
user	27m32.328s
sys	5m58.896s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_11.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 941K Dec 18 06:58 self_play_11.sgf
```

```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_12.sgf

real	26m12.716s
user	24m55.496s
sys	5m9.864s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_12.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 858K Dec 18 06:54 self_play_12.sgf
```

```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_13.sgf

real	32m1.318s
user	30m20.356s
sys	6m55.292s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_13.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 1.1M Dec 18 07:00 self_play_13.sgf
ubuntu@ip-172-31-88-159:~/dream-go$ ls -l self_play_13.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 1149227 Dec 18 07:00 self_play_13.sgf
```

```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_14.sgf

real	29m37.089s
user	27m27.828s
sys	6m6.052s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_14.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 918K Dec 18 06:58 self_play_14.sgf
```

```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_15.sgf

real	33m38.079s
user	32m53.396s
sys	7m3.724s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_15.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 1.3M Dec 18 07:02 self_play_15.sgf
ubuntu@ip-172-31-88-159:~/dream-go$ ls -l self_play_15.sgf
-rw-rw-r-- 1 ubuntu ubuntu 1258771 Dec 18 07:02 self_play_15.sgf
```

```
ubuntu@ip-172-31-88-159:~/dream-go$ time ./target/release/dream_go --self-play 5 > self_play_16.sgf

real	34m10.871s
user	35m54.220s
sys	7m12.120s
ubuntu@ip-172-31-88-159:~/dream-go$ ls -lh self_play_16.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 1.2M Dec 18 07:03 self_play_16.sgf
ubuntu@ip-172-31-88-159:~/dream-go$ ls -l self_play_16.sgf
-rw-rw-r-- 1 ubuntu ubuntu 1255995 Dec 18 07:03 self_play_16.sgf
```

# Version 0.3.0
All benchmarks in this section were run using version 0.3.0 of _Dream Go_ using the `half` branch to take advantage of tensor cores where they are available.

Two main benchmarks were ran, the first `cargo bench` is a synthetic benchmark involving running a single convolution layer with different data types and features, as well as a single forward pass through the full network with varying batch size. The second `cargo run --release -- --self-play 5` plays five *random* games out in full, this step involves some randomness so the size of the final games are inspected at the end to get a normalization factor.

## NVIDIA GTX 1080 Ti

### `cargo bench`
```
test nn::ffi::type_bench::f16_conv_128       ... bench:   4,356,219 ns/iter (+/- 189,466)
test nn::ffi::type_bench::f16_conv_256       ... bench:  13,146,809 ns/iter (+/- 459,601)
test nn::ffi::type_bench::f32_conv_128       ... bench:      21,849 ns/iter (+/- 289)
test nn::ffi::type_bench::f32_conv_256       ... bench:      72,416 ns/iter (+/- 1,881)
test nn::ffi::type_bench::i8_conv_128        ... bench:      30,905 ns/iter (+/- 252)
test nn::ffi::type_bench::i8_conv_256        ... bench:      52,535 ns/iter (+/- 1,391)
test nn::tests::batch_size_01                ... bench:   3,519,032 ns/iter (+/- 43,776)
test nn::tests::batch_size_02                ... bench:   5,453,849 ns/iter (+/- 74,523)
test nn::tests::batch_size_04                ... bench:   7,634,851 ns/iter (+/- 71,006)
test nn::tests::batch_size_08                ... bench:  13,766,307 ns/iter (+/- 325,118)
test nn::tests::batch_size_16                ... bench:  25,861,486 ns/iter (+/- 289,308)
test nn::tests::batch_size_32                ... bench:  49,920,345 ns/iter (+/- 410,038)
test util::f16::tests::convert_from_fp16_f32 ... bench:           0 ns/iter (+/- 0)
test util::f16::tests::convert_to_fp16_f32   ... bench:           0 ns/iter (+/- 0)
```

### `cargo run --release -- --self-play 5`
```
$ time cargo run --release -- --self-play 5 > self_play.sgf 
   Compiling bitflags v0.4.0
   Compiling unicode-width v0.1.4
   Compiling encode_unicode v0.1.3
   Compiling nix v0.5.1
   Compiling rustyline v1.0.0
   Compiling dream_go v0.3.0 (file:///home/kalle/Documents/Code/dream-go)
    Finished release [optimized] target(s) in 13.92 secs
     Running `target/release/dream_go --self-play 5`

real	14m21,897s
user	18m6,790s
sys	2m28,044s
$ ls -lh self_play.sgf 
-rw-r--r-- 1 kalle kalle 796K dec 10 12:51 self_play.sgf
```

## NVIDIA TESLA V100 (`p3.2xlarge`)
All these tests were ran using the convolution algorithm **WinogradNonFused**.

### `cargo bench`
```
test nn::ffi::type_bench::f16_conv_128       ... bench:      60,164 ns/iter (+/- 3,978)
test nn::ffi::type_bench::f16_conv_256       ... bench:      92,789 ns/iter (+/- 116)
test nn::ffi::type_bench::f32_conv_128       ... bench:      59,196 ns/iter (+/- 33)
test nn::ffi::type_bench::f32_conv_256       ... bench:     125,027 ns/iter (+/- 104)
test nn::ffi::type_bench::i8_conv_128        ... bench:      59,095 ns/iter (+/- 53)
test nn::ffi::type_bench::i8_conv_256        ... bench:     107,376 ns/iter (+/- 25)
test nn::tests::batch_size_01                ... bench:   4,779,281 ns/iter (+/- 19,587)
test nn::tests::batch_size_02                ... bench:   4,853,328 ns/iter (+/- 31,923)
test nn::tests::batch_size_04                ... bench:   5,030,453 ns/iter (+/- 30,477)
test nn::tests::batch_size_08                ... bench:   5,291,429 ns/iter (+/- 28,169)
test nn::tests::batch_size_16                ... bench:   5,835,911 ns/iter (+/- 31,663)
test nn::tests::batch_size_32                ... bench:   9,695,817 ns/iter (+/- 40,138)
```

### `cargo run --release -- --self-play 5`
```
$ time cargo run --release -- --self-play 5 > self_play.sgf
   Compiling dream_go v0.3.0 (file:///home/ubuntu/dream-go)
    Finished release [optimized] target(s) in 15.2 secs
     Running `target/release/dream_go --self-play 5`

real	9m1.927s
user	14m37.220s
sys	1m38.332s
$ ls -lh self_play.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 750K Dec  9 01:08 self_play.sgf
```

## NVIDIA TESLA V100 (`p3.2xlarge`)
All these tests were ran using the convolution algorithm **WinogradNonFused** with _tensor core_ support disabled. This test was ran mostly to ensure the _tensor cores_ were properly enabled.

### `cargo bench`
```
test nn::ffi::type_bench::f16_conv_128       ... bench:      72,208 ns/iter (+/- 140)
test nn::ffi::type_bench::f16_conv_256       ... bench:     154,360 ns/iter (+/- 805)
test nn::ffi::type_bench::f32_conv_128       ... bench:      59,368 ns/iter (+/- 49)
test nn::ffi::type_bench::f32_conv_256       ... bench:     125,097 ns/iter (+/- 109)
test nn::ffi::type_bench::i8_conv_128        ... bench:      59,257 ns/iter (+/- 88)
test nn::ffi::type_bench::i8_conv_256        ... bench:     107,505 ns/iter (+/- 87)
test nn::tests::batch_size_01                ... bench:   9,134,601 ns/iter (+/- 11,032)
test nn::tests::batch_size_02                ... bench:   9,124,625 ns/iter (+/- 11,568)
test nn::tests::batch_size_04                ... bench:   9,155,555 ns/iter (+/- 28,334)
test nn::tests::batch_size_08                ... bench:  14,489,952 ns/iter (+/- 18,611)
test nn::tests::batch_size_16                ... bench:  22,160,168 ns/iter (+/- 27,257)
test nn::tests::batch_size_32                ... bench:  39,772,066 ns/iter (+/- 1,832,013)
test util::f16::tests::convert_from_fp16_f32 ... bench:           0 ns/iter (+/- 0)
test util::f16::tests::convert_to_fp16_f32   ... bench:           0 ns/iter (+/- 0)
```

### `cargo run --release -- --self-play 5`
These tests were not ran :'(

## NVIDIA TESLA V100 (`p3.2xlarge`)
All these tests were ran using the convolution algorithm **ImplicitPrecompGemm**.

### `cargo bench`
```
test nn::ffi::type_bench::f16_conv_128       ... bench:      54,000 ns/iter (+/- 117)
test nn::ffi::type_bench::f16_conv_256       ... bench:      93,423 ns/iter (+/- 234)
test nn::ffi::type_bench::f32_conv_128       ... bench:      59,246 ns/iter (+/- 33)
test nn::ffi::type_bench::f32_conv_256       ... bench:     124,333 ns/iter (+/- 99)
test nn::ffi::type_bench::i8_conv_128        ... bench:      59,231 ns/iter (+/- 38)
test nn::ffi::type_bench::i8_conv_256        ... bench:     107,496 ns/iter (+/- 38)
test nn::tests::batch_size_01                ... bench:   4,693,983 ns/iter (+/- 20,213)
test nn::tests::batch_size_02                ... bench:   4,744,662 ns/iter (+/- 18,984)
test nn::tests::batch_size_04                ... bench:   4,911,358 ns/iter (+/- 19,570)
test nn::tests::batch_size_08                ... bench:   5,583,612 ns/iter (+/- 26,015)
test nn::tests::batch_size_16                ... bench:   7,856,736 ns/iter (+/- 27,459)
test nn::tests::batch_size_32                ... bench:  13,921,681 ns/iter (+/- 32,923)
test util::f16::tests::convert_from_fp16_f32 ... bench:           0 ns/iter (+/- 0)
test util::f16::tests::convert_to_fp16_f32   ... bench:           0 ns/iter (+/- 0)
```

### `cargo run --release -- --self-play 5`
```
$ time cargo run --release -- --self-play 5 > self_play_2.sgf
   Compiling dream_go v0.3.0 (file:///home/ubuntu/dream-go)
    Finished release [optimized] target(s) in 1.70 secs
     Running `target/release/dream_go --self-play 5`

real	6m2.322s
user	10m12.032s
sys	1m0.268s
ubuntu@ip-172-31-81-233:~/dream-go$ ls -lh self_play_2.sgf 
-rw-rw-r-- 1 ubuntu ubuntu 492K Dec  9 01:18 self_play_2.sgf
```
