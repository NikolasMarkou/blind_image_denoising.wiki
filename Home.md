The training configuration is in the form of a `json` file that follows the schema:

```json
{
    "model": {

    },
    "train": {

    },
    "loss": {
    
    },
    "dataset": {
    
    }
}
```

## Full examples
* [simple resnet configuration example](https://raw.githubusercontent.com/NikolasMarkou/blind_image_denoising/main/bfcnn/configs/resnet_color_1x5_non_shared_bn_16x3x3_128x128.json)
* [multiscale resnet configuration example](https://raw.githubusercontent.com/NikolasMarkou/blind_image_denoising/main/bfcnn/configs/resnet_color_laplacian_3x10_non_shared_bn_16x3x3_256x256_residual.json)