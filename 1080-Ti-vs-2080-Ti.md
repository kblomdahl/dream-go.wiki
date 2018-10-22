# Setup

* CPU: Intel 7900x
* Motherboard: ASUS WS x299 PRO 
* NVIDIA Driver: 410.48
* CUDA 10.0.130
* cuDNN 7.3.1

## 1080 Ti

* Founders Edition + EKWB Waterblock
* 16x PCI-E Lane
* No overclocking

## 2080 Ti

* Founders Edition
* 4x PCI-E Lane + Riser Cable
* No overclocking

The 4x PCI-E slot used is probably routed thought the PCH, which would introduce a significant latency. So take any results for small matrices with a grain of salt, as it is probably dominated by the DMA latency.

# TLDR Conclusion

The 2080 Ti is about 30% faster when using `Int8x4` then the 1080 Ti, which corresponds to its pure compute performance improvements. cuDNN does not seem to have implemented proper support for the Turing architecture yet as it is using the Volta kernels, and does not have support for `Int8x32` (which the Turing cards are advertised to support).

We should expect a 2x speed-up when NVIDIA adds support for `Int8x32` for Turing based on extrapolation from the `Float16` performance improvements?

# Experiment 1

```bash
export CUDA_VISIBLE_DEVICES=x
cargo bench --bench batch_sizes
```

## 1080 Ti

```
running 9 tests
test batch_size_001 ... bench:     797,610 ns/iter (+/- 117,773)
test batch_size_002 ... bench:     802,474 ns/iter (+/- 35,317)
test batch_size_004 ... bench:     805,148 ns/iter (+/- 51,021)
test batch_size_008 ... bench:   1,916,557 ns/iter (+/- 24,270)
test batch_size_016 ... bench:   3,162,973 ns/iter (+/- 36,768)
test batch_size_032 ... bench:   2,238,479 ns/iter (+/- 23,573)
test batch_size_064 ... bench:   3,958,176 ns/iter (+/- 46,411)
test batch_size_128 ... bench:   7,532,032 ns/iter (+/- 145,248)
test batch_size_256 ... bench:  14,260,496 ns/iter (+/- 206,223)

test result: ok. 0 passed; 0 failed; 0 ignored; 9 measured; 0 filtered out
```

## 2080 Ti

```
running 9 tests
test batch_size_001 ... bench:     987,965 ns/iter (+/- 22,139)
test batch_size_002 ... bench:     995,846 ns/iter (+/- 40,896)
test batch_size_004 ... bench:   1,001,547 ns/iter (+/- 25,262)
test batch_size_008 ... bench:   1,017,700 ns/iter (+/- 25,774)
test batch_size_016 ... bench:   1,081,215 ns/iter (+/- 25,041)
test batch_size_032 ... bench:   1,983,069 ns/iter (+/- 32,455)
test batch_size_064 ... bench:   3,153,387 ns/iter (+/- 31,875)
test batch_size_128 ... bench:   5,969,930 ns/iter (+/- 112,806)
test batch_size_256 ... bench:  10,960,895 ns/iter (+/- 155,395)

test result: ok. 0 passed; 0 failed; 0 ignored; 9 measured; 0 filtered out
```

Unclear on why the GPU is slower for batch sizes smaller than 32. Maybe because of bandwidth limitations?

# Experiment 2

```bash
export CUDA_VISIBLE_DEVICES=x
nvprof cargo bench --bench batch_sizes
```

The 2080 Ti does not seem to be using the _tensor cores_, instead it relies on the DP4A implementation for Volta (?).

## 1080 Ti

```
            Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 GPU activities:   68.76%  13.9075s    139669  99.575us  17.824us  740.35us  implicit_gemm_int8x4_icudnn_int8x4_128x128_relu_small_nn
                   24.91%  5.03915s      3002  1.6786ms  1.0447ms  2.0817ms  void conv2d_grouped_direct_kernel<char, char, char, int, float, bool=1, bool=1, int=2, int=0, int=0>(cudnnTensorStruct, char const *, cudnnFilterStruct, char const *, cudnnConvolutionStruct, cudnnTensorStruct, char*, float, float, cudnn::reduced_divisor, cudnn::reduced_divisor, cudnn::reduced_divisor, cudnn::reduced_divisor, cudnn::reduced_divisor, int, char const *, float const *, cudnnActivationStruct)
                    1.70%  343.43ms      7575  45.337us     608ns  384.75us  [CUDA memcpy HtoD]
                    1.44%  292.03ms     15018  19.445us  7.3290us  77.570us  implicit_gemm_fp32_icudnn_int8x4_128x32_relu_interior_nn
                    1.23%  248.17ms    154687  1.6040us     896ns  13.313us  cudnn::maxwell::gemm::computeOffsetsKernel(cudnn::maxwell::gemm::ComputeOffsetsParams)
                    0.37%  74.955ms      7806  9.6020us  5.8880us  22.401us  void gemmSN_NN_kernel<float, float, float, int=128, int=2, int=4, int=8, int=4, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.32%  64.864ms      5412  11.985us  3.9360us  37.217us  sgemm_32x32x32_NN
                    0.27%  54.369ms      3903  13.930us  12.672us  16.000us  void gemmSN_NN_kernel<float, float, float, int=256, int=4, int=2, int=8, int=4, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.23%  45.825ms     15018  3.0510us     704ns  47.778us  [CUDA memcpy DtoH]
                    0.22%  44.618ms     22527  1.9800us  1.3120us  9.3450us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=0, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=0>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.18%  36.626ms      7509  4.8770us  4.1600us  10.400us  void cudnn::detail::softmax_fw_kernel_resident<int=2, float, float, int=256, int=1, int=0, int=0, int=32, int=0>(cudnnTensorStruct, float const *, cudnn::detail::softmax_fw_kernel_resident<int=2, float, float, int=256, int=1, int=0, int=0, int=32, int=0>, float*, int, float, float*, int, int)
                    0.09%  18.262ms      7509  2.4320us  1.3120us  4.2560us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=7, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=1>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.08%  15.942ms      7509  2.1230us  1.2480us  4.8640us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=8, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=1>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.08%  15.337ms      2703  5.6740us  1.8240us  12.513us  void gemv2N_kernel_val<float, float, float, int=128, int=32, int=4, int=4, int=1, cublasGemvParams<cublasGemvTensor<float const >, cublasGemvTensor<float>, float>>(float, float, float const )
                    0.08%  15.198ms      1802  8.4340us  5.7920us  11.457us  void gemmSN_NN_kernel<float, float, float, int=128, int=2, int=4, int=8, int=2, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.06%  11.143ms       901  12.367us  11.872us  22.848us  void gemmSN_NN_kernel<float, float, float, int=256, int=4, int=2, int=8, int=2, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.00%  107.94us       121     892ns     576ns  2.3360us  [CUDA memset]
                    0.00%  10.176us         9  1.1300us  1.0880us  1.4720us  void scalePackedTensor_kernel<float, float>(cudnnTensor4dStruct, float*, float)

      API calls:   81.24%  15.3796s     22575  681.27us  3.1420us  13.210ms  cudaMemcpyAsync
                   10.89%  2.06232s    379966  5.4270us  4.2060us  3.8351ms  cudaLaunchKernel
                    4.19%  793.86ms        99  8.0188ms  4.1750us  790.95ms  cudaStreamCreateWithFlags
                    1.17%  222.06ms       237  936.97us     927ns  218.29ms  cudaFree
                    1.00%  190.12ms        48  3.9608ms  3.8390us  186.69ms  cudaMallocHost
                    0.59%  111.15ms    105126  1.0570us     804ns  302.13us  cudaEventRecord
                    0.35%  66.430ms     97653     680ns     577ns  299.55us  cudaGetDevice
                    0.28%  52.736ms    534653      98ns      71ns  320.41us  cudaGetLastError
                    0.12%  22.607ms     15018  1.5050us  1.0960us  17.516us  cudaStreamSynchronize
                    0.08%  14.791ms     15018     984ns     714ns  301.42us  cudaStreamWaitEvent
                    0.03%  6.2839ms       223  28.178us  3.6600us  319.78us  cudaMalloc
                    0.01%  2.2463ms       282  7.9650us     271ns  437.18us  cuDeviceGetAttribute
                    0.01%  2.0831ms        57  36.546us  3.0180us  310.25us  cudaFreeHost
                    0.01%  1.1971ms       135  8.8670us  1.5630us  305.87us  cudaStreamDestroy
                    0.00%  921.15us        36  25.587us  4.1980us  376.25us  cudaStreamCreateWithPriority
                    0.00%  709.73us       121  5.8650us  2.2080us  20.304us  cudaMemsetAsync
                    0.00%  414.32us       405  1.0230us     811ns  3.1470us  cudaEventCreateWithFlags
                    0.00%  399.64us         3  133.21us  108.41us  175.37us  cuDeviceGetName
                    0.00%  361.36us         3  120.45us  110.79us  130.11us  cuDeviceTotalMem
                    0.00%  309.33us       405     763ns     624ns  2.9950us  cudaEventDestroy
                    0.00%  303.14us         9  33.682us  19.108us  42.852us  cudaHostAlloc
                    0.00%  225.45us       342     659ns     532ns  1.8710us  cudaDeviceGetAttribute
                    0.00%  184.66us        18  10.258us  8.8190us  12.553us  cudaMemcpy
                    0.00%  87.423us        45  1.9420us  1.6970us  3.0900us  cudaDeviceSynchronize
                    0.00%  13.473us         9  1.4970us  1.3960us  1.6220us  cudaHostGetDevicePointer
                    0.00%  13.113us         9  1.4570us  1.3230us  1.8050us  cudaDeviceGetStreamPriorityRange
                    0.00%  2.6750us         9     297ns     163ns     618ns  cudaGetDeviceCount
                    0.00%  2.3540us         1  2.3540us  2.3540us  2.3540us  cuDeviceGetPCIBusId
                    0.00%  2.3110us         5     462ns     266ns     777ns  cuDeviceGetCount
                    0.00%  1.9500us         4     487ns     305ns     614ns  cuDeviceGet
                    0.00%  1.6700us         2     835ns     801ns     869ns  cuInit
                    0.00%  1.1130us         3     371ns     359ns     394ns  cuDeviceGetUuid
                    0.00%     677ns         2     338ns     299ns     378ns  cuDriverGetVersion
```

## 2080 Ti

```
      Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 GPU activities:   85.49%  8.04148s     85671  93.864us  14.239us  516.19us  volta_int8x4_icudnn_int8x4_128x128_relu_small_nn_v1
                    6.71%  631.22ms      4575  137.97us     672ns  969.69us  [CUDA memcpy HtoD]
                    2.24%  210.85ms     94689  2.2260us     927ns  18.911us  cudnn::gemm::computeOffsetsKernel(cudnn::gemm::ComputeOffsetsParams)
                    2.07%  194.33ms      9018  21.548us  9.8870us  95.551us  volta_fp32_icudnn_int8x4_128x128_relu_interior_nn_v1
                    1.13%  106.62ms      4509  23.647us  21.311us  43.296us  volta_sgemm_128x64_nn
                    0.80%  74.987ms      9018  8.3150us     767ns  125.66us  [CUDA memcpy DtoH]
                    0.42%  39.782ms      2408  16.520us  7.5830us  35.808us  volta_sgemm_32x32_sliced1x4_nn
                    0.26%  24.265ms      2103  11.538us  9.5360us  15.744us  void gemmSN_NN_kernel<float, float, float, int=256, int=4, int=2, int=8, int=4, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.24%  22.384ms     13527  1.6540us  1.0240us  15.520us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=0, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=0>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.21%  19.836ms      2103  9.4320us  7.4560us  13.152us  void gemmSN_NN_kernel<float, float, float, int=128, int=2, int=4, int=8, int=4, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.15%  13.711ms      4509  3.0400us  2.1110us  6.6240us  void cudnn::detail::softmax_fw_kernel_resident<int=2, float, float, int=256, int=1, int=0, int=0, int=32, int=0>(cudnnTensorStruct, float const *, cudnn::detail::softmax_fw_kernel_resident<int=2, float, float, int=256, int=1, int=0, int=0, int=32, int=0>, float*, int, float, float*, int, int)
                    0.08%  7.6248ms      1802  4.2310us  2.6560us  9.0240us  void gemv2N_kernel_val<float, float, float, int=128, int=32, int=4, int=4, int=1, cublasGemvParams<cublasGemvTensor<float const >, cublasGemvTensor<float>, float>>(float, float, float const )
                    0.07%  6.8649ms      4509  1.5220us     960ns  8.5760us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=8, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=1>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.06%  5.8478ms      4509  1.2960us  1.0550us  8.5120us  void op_generic_tensor_kernel<int=2, float, float, float, int=256, cudnnGenericOp_t=7, cudnnNanPropagation_t=0, cudnnDimOrder_t=0, int=1>(cudnnTensorStruct, float*, cudnnTensorStruct, float const *, cudnnTensorStruct, float const *, float, float, float, float, dimArray, reducedDivisorArray)
                    0.03%  2.7339ms       301  9.0820us  8.5440us  10.463us  void gemmSN_NN_kernel<float, float, float, int=256, int=4, int=2, int=8, int=2, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.02%  2.1836ms      2529     863ns     608ns  10.464us  [CUDA memset]
                    0.02%  2.0570ms       301  6.8330us  6.7520us  7.3920us  void gemmSN_NN_kernel<float, float, float, int=128, int=2, int=4, int=8, int=2, int=4>(cublasGemmSmallNParams<float, float, float>, float const *, float const *, float, float, int)
                    0.00%  13.888us         9  1.5430us  1.2480us  3.3280us  void scalePackedTensor_kernel<float, float>(cudnnTensor4dStruct, float*, float)

   API calls:   63.97%  6.18658s     13575  455.73us  3.3830us  9.5564ms  cudaMemcpyAsync
                   14.58%  1.41035s        99  14.246ms  4.7110us  1.40770s  cudaStreamCreateWithFlags
                   13.36%  1.29217s    229968  5.6180us  4.3780us  333.59us  cudaLaunchKernel
                    3.44%  333.19ms       237  1.4058ms     874ns  330.26ms  cudaFree
                    2.60%  251.14ms        48  5.2321ms  3.9580us  248.06ms  cudaMallocHost
                    0.70%  68.177ms     65534  1.0400us     815ns  298.10us  cudaEventRecord
                    0.42%  40.412ms     58653     689ns     570ns  303.85us  cudaGetDevice
                    0.35%  33.705ms    324801     103ns      71ns  323.58us  cudaGetLastError
                    0.14%  13.277ms      9018  1.4720us  1.0950us  303.56us  cudaStreamSynchronize
                    0.11%  10.439ms      2529  4.1270us  2.3390us  26.850us  cudaMemsetAsync
                    0.09%  8.4996ms      9018     942ns     713ns  289.39us  cudaStreamWaitEvent
                    0.06%  6.1951ms       223  27.780us  4.0960us  535.84us  cudaMalloc
                    0.05%  4.6932ms      3612  1.2990us     798ns  7.6870us  cudaEventQuery
                    0.03%  2.9884ms      2408  1.2410us  1.0180us  5.4780us  cudaOccupancyMaxActiveBlocksPerMultiprocessorWithFlags
                    0.02%  2.3436ms        57  41.115us  3.2880us  366.08us  cudaFreeHost
                    0.02%  1.7905ms       282  6.3490us     272ns  408.92us  cuDeviceGetAttribute
                    0.02%  1.6105ms      1368  1.1770us     850ns  3.2490us  cudaFuncSetAttribute
                    0.01%  1.0804ms       135  8.0030us  1.5880us  225.61us  cudaStreamDestroy
                    0.01%  717.44us        36  19.928us  4.6110us  256.41us  cudaStreamCreateWithPriority
                    0.00%  471.58us         9  52.398us  21.404us  67.306us  cudaHostAlloc
                    0.00%  431.76us         3  143.92us  113.54us  181.00us  cuDeviceTotalMem
                    0.00%  417.05us       405  1.0290us     808ns  3.6010us  cudaEventCreateWithFlags
                    0.00%  319.81us       405     789ns     619ns  11.660us  cudaEventDestroy
                    0.00%  253.68us         3  84.559us  49.202us  150.59us  cuDeviceGetName
                    0.00%  222.32us       342     650ns     535ns  1.8920us  cudaDeviceGetAttribute
                    0.00%  207.34us        18  11.518us  9.8050us  12.683us  cudaMemcpy
                    0.00%  88.546us        45  1.9670us  1.7380us  3.0560us  cudaDeviceSynchronize
                    0.00%  14.311us         9  1.5900us  1.4270us  2.0370us  cudaHostGetDevicePointer
                    0.00%  13.608us         9  1.5120us  1.2970us  1.8900us  cudaDeviceGetStreamPriorityRange
                    0.00%  2.6250us         9     291ns     210ns     520ns  cudaGetDeviceCount
                    0.00%  2.5670us         1  2.5670us  2.5670us  2.5670us  cuDeviceGetPCIBusId
                    0.00%  2.3160us         2  1.1580us  1.1580us  1.1580us  cuInit
                    0.00%  2.2610us         5     452ns     296ns     798ns  cuDeviceGetCount
                    0.00%  2.1280us         4     532ns     386ns     724ns  cuDeviceGet
                    0.00%  1.1040us         3     368ns     357ns     382ns  cuDeviceGetUuid
                    0.00%     731ns         2     365ns     296ns     435ns  cuDriverGetVersion
```

# Experiment 3

Re-write of the code base to use `INT8x32` instead of `INT8x4`.

```bash
export CUDA_VISIBLE_DEVICES=x
cargo bench --bench batch_sizes
```

## 1080 Ti

Not applicable

## 2080 Ti

```
I! CuDNN (v7301) function cudnnSetTensor4dDescriptor() called:
i!     format: type=cudnnTensorFormat_t; val=CUDNN_TENSOR_NCHW_VECT_C (2);
i!     dataType: type=cudnnDataType_t; val=CUDNN_DATA_INT8x32 (8);
i!     n: type=int; val=8;
i!     c: type=int; val=32;
i!     h: type=int; val=19;
i!     w: type=int; val=19;
i! Time: 2018-10-22T19:14:52.875088 (0d+0h+0m+1s since start)
i! Process=18014; Thread=18165; GPU=NULL; Handle=NULL; StreamId=NULL.

thread '<unnamed>' panicked at 'cuda call failed -- BadParam', src/nn/graph.rs:268:9
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

Not supported?

# Experiment 4

Tensorflow training performance in batches per second, each batch is 256 elements. These results will probably be heavily biased by the available bandwidth on the 16x / 4x PCI-E lane.

* Image is `nvcr.io/nvidia/tensorflow:18.09-py3`

## 1080 Ti

```
3.243
```

## 2080 Ti

```
5.407
```

# Experiment 5

```
export CUDA_VISIBLE_DEVICES=x
nvprof cargo bench --bench cudnn_types
```

Using _tensor cores_ seems to give about a 2x speed-up for 16-bit floating point, and 16-bit pseudo-floating point (32-bit accumulator).

## 1080 Ti

```
running 14 tests
test f16_128_implicitprecompgemm  ... bench:           0 ns/iter (+/- 0)
test f16_128_winogradnonfused     ... bench:           0 ns/iter (+/- 0)
test f16_256_implicitprecompgemm  ... bench:           0 ns/iter (+/- 0)
test f16_256_winogradnonfused     ... bench:           0 ns/iter (+/- 0)
test f32_128_winograd             ... bench:     163,672 ns/iter (+/- 2,438)
test f32_256_winograd             ... bench:     604,563 ns/iter (+/- 13,270)
test i8_128_implicitprecompgemm   ... bench:      53,304 ns/iter (+/- 184)
test i8_256_implicitprecompgemm   ... FAILED
test i8x4_128_implicitprecompgemm ... bench:      54,970 ns/iter (+/- 214)
test i8x4_256_implicitprecompgemm ... FAILED
test p16_128_implicitprecompgemm  ... bench:     192,762 ns/iter (+/- 139)
test p16_128_winograd             ... bench:     160,959 ns/iter (+/- 3,085)
test p16_256_implicitprecompgemm  ... bench:     741,697 ns/iter (+/- 353)
test p16_256_winograd             ... bench:     591,095 ns/iter (+/- 17,682)
```

## 2080 Ti

```
running 14 tests
test f16_128_implicitprecompgemm  ... bench:      81,088 ns/iter (+/- 490)
test f16_128_winogradnonfused     ... bench:      53,041 ns/iter (+/- 706)
test f16_256_implicitprecompgemm  ... bench:     217,978 ns/iter (+/- 2,155)
test f16_256_winogradnonfused     ... bench:     134,705 ns/iter (+/- 1,564)
test f32_128_winograd             ... bench:     180,352 ns/iter (+/- 3,665)
test f32_256_winograd             ... bench:     667,589 ns/iter (+/- 12,293)
test i8_128_implicitprecompgemm   ... bench:      46,615 ns/iter (+/- 18,760)
test i8_256_implicitprecompgemm   ... FAILED
test i8x4_128_implicitprecompgemm ... bench:      45,529 ns/iter (+/- 422)
test i8x4_256_implicitprecompgemm ... FAILED
test p16_128_implicitprecompgemm  ... bench:      99,476 ns/iter (+/- 176)
test p16_128_winograd             ... bench:     259,373 ns/iter (+/- 2,207)
test p16_256_implicitprecompgemm  ... bench:     287,484 ns/iter (+/- 376)
test p16_256_winograd             ... bench:   1,039,926 ns/iter (+/- 10,280)
```