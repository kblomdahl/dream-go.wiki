# Weights File Format

The weights of the network are stored in a JSON file, with the following schema:

```json
{
    "$name": {"s": "$scale", "v":"$value"}
}
```

Where `$name` is the name (as given in `contrib/trainer/dream_tf/__main__.py`) of the weights and `$value` is a [base 85](https://en.wikipedia.org/wiki/Ascii85) (RFC 1924) encoded array of half precision numbers (in network byte order).

The values has one of the following dimension orders:

* `[out, in, h, w]` for convolution filters
* `[in, out]` for feed-forward weights
* `[inout]` for bias and batch normalization variables.


## Variable names

* Upscale block
  * `01_upsample/conv_1:0`
  * `01_upsample/conv_1/scale:0`
  * `01_upsample/conv_1/offset:0`
  * `01_upsample/conv_1/mean:0`
  * `01_upsample/conv_1/variance:0`

* Residual block. There are 9 of these just replace `02` with a value between 2 and 10.
  * `02_residual/conv_1:0`
  * `02_residual/conv_1/scale_1:0`
  * `02_residual/conv_1/offset_1:0`
  * `02_residual/conv_1/mean_1:0`
  * `02_residual/conv_1/variance_1:0`
  * `02_residual/conv_2:0`
  * `02_residual/conv_2/scale_2:0`
  * `02_residual/conv_2/offset_2:0`
  * `02_residual/conv_2/mean_2:0`
  * `02_residual/conv_2/variance_2:0`

* Value head
  * `11v_value/conv_1:0`
  * `11v_value/conv_1/scale:0`
  * `11v_value/conv_1/offset:0`
  * `11v_value/conv_1/mean:0`
  * `11v_value/conv_1/variance:0`
  * `11v_value/linear_1:0`
  * `11v_value/linear_1/offset:0`
  * `11v_value/linear_2:0`
  * `11v_value/linear_2/offset:0`

* Policy head
  * `11p_policy/conv_1:0`
  * `11p_policy/conv_1/scale:0`
  * `11p_policy/conv_1/offset:0`
  * `11p_policy/conv_1/mean:0`
  * `11p_policy/conv_1/variance:0`
  * `11p_policy/linear_1:0`
  * `11p_policy/linear_1/offset:0`
