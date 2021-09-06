## Explored direction
(Pretrained on ImageNet)

### Transform normalization
- Transform normalization : ImageNet optimized v.s. galaxy image optimized
  - ImageNet normalization has better learning efficiency.

|     Model     |   ImageNet  |  galaxy |  0.1 lr | 
| ------------- | ----------- | ------- | ------- | 
| **Train Acc** |    85.29%   |  85.45% |  80.62% | 
| **Valid Acc** |    84.68%   |  84.58% |  80.74% |
| **Test Acc**  |    84.94%   |  84.82% |  81.40% |
| BATCH_SIZE    |      64     |    -    |     -   | 
|     lr        |     5e-5    |    -    |    0.1  |
|   step_size   |      5      |    -    |     8   | 
|     gamma     |     0.1     |    -    |     -   | 
|   best_epoch  |     11      |    31   |    32   | 
|   stop_epoch  |     21      |    41   |    42   | 
|    norm_mean  |[0.485, 0.456, 0.406]|[0.094, 0.0815, 0.063]| - |
|    norm_std   |[0.229, 0.224, 0.225]|[0.1303, 0.11, 0.0913]| - |
|    log file   | [run0](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run0.log) | [run1](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run1.log) | [run2](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run2.log)

### Learning rate

- Initial learning rate  : 5e-5 v.s. 0.1

|     Model     |   5e-5  |  0.1 lr | 
| ------------- | ------- | ------- | 
| **Train Acc** |  85.45% |  80.62% | 
| **Valid Acc** |  84.58% |  80.74% |
| **Test Acc**  |  84.82% |  81.40% |
| BATCH_SIZE    |    64   |    -    |
|     lr        |   5e-5  |   0.1   |
|   step_size   |    5    |     8   | 
|     gamma     |   0.1   |   0.1   | 
|   best_epoch  |    31   |    32   | 
|   stop_epoch  |    41   |    42   | 
|    norm_mean  |[0.094, 0.0815, 0.063]| - |
|    norm_std   |[0.1303, 0.11, 0.0913]| - |
|    log file   | [run1](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run1.log) | [run2](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run2.log)