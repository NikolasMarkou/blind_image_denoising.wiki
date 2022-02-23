Describes the type and characteristics of model.

# Options
* `filters`: the number of filters per conv operations
* `clip_values`: if true clip output values to [-0.5, 0.5]
* `no_layers`: number of layers per level
* `min_value`: the minimum value 
* `max_value`: the maximum value
* `kernel_size`: the kernel size of the convolution filter
* `type`: type of mode (`resnet`, `sparse_resnet`, `gatenet`)
* `batchnorm`: use batch normalization between layers
* `stop_grads`: if true stop gradients from flowing to upper levels
* `activation`: convolution activation
* `shared_model`: if true use a shared model across scales 
* `local_normalization`: integer, if > 0 then applies a local normalization 
  kernel before top level, if == 0 applies global normalization, if < 0 does 
  nothing
* `output_multiplier`: multiply output with this value to avoid saturation before going to `final_activation`
* `kernel_regularizer`: kernel regularization (`l1`, `l2`, `l1_l2`) 
* `final_activation`: final activation at the end of the model
* `input_shape`: the input shape (minus the batch)
* `kernel_initializer`: kernel initializer 
* `pyramid`:
  * `levels`: how many multiscale levels to build.
  * `type`: type of laplacian (*laplacian*, *gaussian*, *none*)
  * `xy_max`: expansion of the normal distribution
  * `kernel_size`: size of each level's convolution kernel
* `inverse_pyramid`:
  * `levels`: how many multiscale levels to build.
  * `type`: type of laplacian (*inverse_laplacian*, *inverse_gaussian*, *none*)
  * `xy_max`: expansion of the normal distribution
  * `kernel_size`: size of each level's convolution kernel

# example
```json
"model": {
    "filters": 16,
    "no_layers": 5,
    "min_value": 0,
    "max_value": 255,
    "kernel_size": 3,
    "type": "resnet",
    "batchnorm": true,
    "clip_values": false,
    "activation": "relu",
    "shared_model": true,
    "local_normalization": 0,
    "output_multiplier": 1.0,
    "kernel_regularizer": "l1",
    "final_activation": "tanh",
    "input_shape": ["?", "?", 1],
    "kernel_initializer": "glorot_normal",
    "pyramid": {
      "levels": 5,
      "type": "gaussian",
      "xy_max": [2.0, 2.0],
      "kernel_size": [7, 7]
    },
    "inverse_pyramid": {
      "levels": 5,
      "type": "inverse_gaussian",
      "xy_max": [2.0, 2.0],
      "kernel_size": [7, 7]
    }
}