# Training configuration

The training configuration is in the form of a json file that follows the schema:

```json
{
    "model": {
        "pyramid": {
          
        },
        "inverse_pyramid": {
          
        }
    },
    "train": {
        "optimizer": {
    
        },
        "prune": {
          
        }
    },
    "loss": {
    
    },
    "dataset": {
    
    }
}
```

## Full examples
* [resnet configuration example](bfcnn/configs/resnet_5x5_bn_3x3.json)
* [gatenet configuration example](bfcnn/configs/gatenet_5x5_bn_3x3.json)
* [sparse resnet configuration example](bfcnn/configs/sparse_resnet_5x5_bn_3x3.json)