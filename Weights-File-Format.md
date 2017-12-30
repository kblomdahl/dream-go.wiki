# Weights File Format

The weights of the network are stored in a JSON file, with the following schema:

```json
{
    "$name": {"data":"$value", "shape": "$shape"}
}
```

Where `$name` is the name (as given in `tools/bootstrap.py`) of the weights and `$value` is a [base 85](https://en.wikipedia.org/wiki/Ascii85) (RFC 1924) encoded array of half precision numbers (in network byte order).

The values has one of the following dimension orders:

* `[out, in, h, w]` for convolution filters
* `[in, out]` for feed-forward weights
* `[inout]` for bias and batch normalization variables.


## Variable names
* Upscale block
  * `01_upsample/weights:0`
  * `01_upsample/scale:0`
  * `01_upsample/offset:0`
  * `01_upsample/mean:0`
  * `01_upsample/variance:0`

* Residual block. There are 19 of these just replace `02` with a value between 2 and 19.
  * `02_residual/weights_1:0`
  * `02_residual/scale_1:0`
  * `02_residual/offset_1:0`
  * `02_residual/mean_1:0`
  * `02_residual/variance_1:0`
  * `02_residual/weights_2:0`
  * `02_residual/scale_2:0`
  * `02_residual/offset_2:0`
  * `02_residual/mean_2:0`
  * `02_residual/variance_2:0`

* Value head
  * `21v_value/downsample:0`
  * `21v_value/scale:0`
  * `21v_value/offset:0`
  * `21v_value/mean:0`
  * `21v_value/variance:0`
  * `21v_value/weights_1:0`
  * `21v_value/weights_2:0`
  * `21v_value/bias_1:0`
  * `21v_value/bias_2:0`

* Policy head
  * `21p_policy/downsample:0`
  * `21p_policy/scale:0`
  * `21p_policy/offset:0`
  * `21p_policy/mean:0`
  * `21p_policy/variance:0`
  * `21p_policy/weights:0`
  * `21p_policy/bias:0`
