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
