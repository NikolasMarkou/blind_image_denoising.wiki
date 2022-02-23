Describes how to train the model.

# Options
* `epochs`: how many epochs to run the training
* `total_steps`: how many steps to run the training (set negative to ignore)
* `iterations_choice`: how many times to run the model on the same input (if 
  not sure set to `[1]`)
* `checkpoints_to_keep`: how many checkpoints to keep
* `checkpoint_every`: how many iterations before a checkpoint 
* `visualization_number`: how many visualizations to show
* `visualization_every`: show visualizations every this many iterations
* `random_batch_iterations`: how many times to run the denoiser model on the 
  random batch
* `random_batch_size`: how big the random patch will be
* `random_batch_min_difference`: minimum difference between iterations in 
  the random batch before stopping
* `optimizer`:
  * `decay_rate`: how much (percentage wise) to decay the learning rate
  * `decay_steps`: learning rate is decayed (decay_rate) every this many steps
  * `learning_rate`: initial learning rate
  * `gradient_clipping_by_norm`: clip gradient norm to this value
* `prune`:
  * `strategy`: pruning strategy 
    * `NONE`: do nothing (for debugging)
    * `MINIMUM_THRESHOLD`: every weight in a conv2d below a threshold becomes zero
    * `MINIMUM_THRESHOLD_BIFURCATE`: every weight in a conv2d below a threshold becomes random re-assigned
    * `MINIMUM_THRESHOLD_SHRINKAGE`: every weight in a conv2d below a threshold gets shrunk by shrink percentage
  * `shrinkage_threshold`: threshold at which to apply shrinkage
  * `minimum_threshold`: threshold at which to zero out 
  * `shrinkage`: how much to shrink the weights that are selected
  * `start_epoch`: at which epoch to start pruning

# Example
```json
train: {
    "epochs": 20,
    "total_steps": -1,
    "iterations_choice": [1],
    "checkpoints_to_keep": 3,
    "checkpoint_every": 10000,
    "visualization_number": 5,
    "visualization_every": 100,
    "random_batch_iterations": 20,
    "random_batch_size": [512, 512, 3],
    "random_batch_min_difference": 0.01,
    "optimizer": {
        "decay_rate": 0.9,
        "decay_steps": 50000,
        "learning_rate": 0.001,
        "gradient_clipping_by_norm": 1.0
    },
    "prune": {
      "start_epoch": 0,
      "shrinkage": 0.75,
      "minimum_threshold": 0.00005,
      "shrinkage_threshold": 0.0001,
      "strategy": "minimum_threshold_shrinkage"
    }
 }
```
