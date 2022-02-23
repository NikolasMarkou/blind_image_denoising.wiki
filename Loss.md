Describes how the loss function is composed.
# Options
* `hinge`: allow this much error before counting (per pixel)
* `mae_multiplier`: when calculating total loss multiply MAE loss by this 
  multiplier
* `mae_weighted`: if true add weighted mae (according to how much noise there is to that point)
* `mae_delta`: if true add emphasis on the deltas magnitude 
  this multiplier
* `regularization`: when calculating total loss multiple regularization loss by 
  this multiplier

#### example
```json
  "loss": {
    "hinge": 2.5,
    "mae_delta": true,
    "mae_weighted": true,
    "mae_multiplier": 1.0,
    "regularization": 0.01,
    "nae_multiplier": 10.0
  }
```