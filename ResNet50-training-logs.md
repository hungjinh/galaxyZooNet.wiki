## Explored direction
(Pretrained on ImageNet)

### Transform normalization
- Transform normalization : ImageNet optimized v.s. galaxy image optimized
  - ImageNet normalization has better learning efficiency.


|     Model     |   ImageNet  |  galaxy | symmetry | 
| ------------- | ----------- | ------- | -------- | 
| **Train Acc** |    85.29%   |  85.45% |  85.31%  | 
| **Valid Acc** |    84.68%   |  84.58% |  84.70%  |
| **Test Acc**  |    84.94%   |  84.82% |  84.71%  |
| BATCH_SIZE    |      64     |    -    |     -    | 
|     lr        |     5e-5    |    -    |     -    |
|   step_size   |      5      |    -    |     -    | 
|     gamma     |     0.1     |    -    |     -    | 
|   best_epoch  |     11      |    31   |    31    | 
|   stop_epoch  |     21      |    41   |    46    | 
|    norm_mean  |**[0.485, 0.456, 0.406]**|**[0.094, 0.0815, 0.063]**|**[0.5, 0.5, 0.5]**|
|    norm_std   |**[0.229, 0.224, 0.225]**|**[0.1303, 0.11, 0.0913]**|**[0.5, 0.5, 0.5]**|
|  num_classes  |     8       |    -    |    -     |
|    log file   | [run0](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run0.log) | [run1](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run1.log) | [run4](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run4.log)

### Learning rate

- Initial learning rate  : 5e-5 v.s. 0.1

|     Model     |   5e-5  |   0.1   | 
| ------------- | ------- | ------- | 
| **Train Acc** |  85.45% |  80.62% | 
| **Valid Acc** |  84.58% |  80.74% |
| **Test Acc**  |  84.82% |  81.40% |
| BATCH_SIZE    |    64   |    -    |
|     lr        | **5e-5**| **0.1** |
|   step_size   | **5**   | **8**   | 
|     gamma     |   0.1   |   0.1   | 
|   best_epoch  |    31   |    32   | 
|   stop_epoch  |    41   |    42   | 
|    norm_mean  |[0.094, 0.0815, 0.063]| - |
|    norm_std   |[0.1303, 0.11, 0.0913]| - |
|  num_classes  |     8   |    -    |
|    log file   | [run1](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run1.log) | [run2](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run2.log)

### Number of Morphology Classes

Four different classification labels (check detail in the [catalog wiki](https://github.com/hungjinh/galaxyZooNet/wiki/Galaxy-Zoo-Catalog#class-labels)).

|     Model     |    label_8  |  label_7 |  label_3 | label_exIrr | 
| ------------- | ----------- | -------- | -------- | ----------- |
| **Train Acc** |    85.29%   |  85.31%  |  90.25%  |    84.29%   | 
| **Valid Acc** |    84.68%   |  84.96%  |  89.89%  |    84.62%   |
| **Test Acc**  |    84.94%   |  84.39%  |  89.89%  |    84.54%   |
|    catalog    |gz2_all_v2.csv |   -    |     -    | gz2_all_exIrr_v2.csv |
| class weights | [1, ...,1,..., 1] | -  |     -    |  1/Ngal weights |
| BATCH_SIZE    |      64     |    -     |     -    |        -        |
|     lr        |     5e-5    |    -     |     -    |        -        |
|   step_size   |      5      |    -     |     -    |        -        |
|     gamma     |     0.1     |    -     |     -    |        -        | 
|   best_epoch  |     11      |    15    |    13    |       14        |
|   stop_epoch  |     21      |    25    |    23    |       24        |
|    norm_mean  |[0.485, 0.456, 0.406]|-|-|-|
|    norm_std   |[0.229, 0.224, 0.225]|-|-|-|
|  num_classes  |    **8**    |   **7**  |   **3**  |       **7**     |
|    log file   | [run0](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run0.log) | [run3](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run3.log) | [run5](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run5.log) | [run7](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run7.log) |

### Class weights

Reference: [weights in nn.CrossEntropyLoss](https://stackoverflow.com/questions/61414065/pytorch-weight-in-cross-entropy-loss)

|     Model     | equal weights | 1/Ngal weights |   | 
| ------------- | ------------- | -------------- | -------- | 
| **Train Acc** |     85.29%    |     82.20%     |  %  | 
| **Valid Acc** |     84.68%    |     82.25%     |  %  |
| **Test Acc**  |     84.94%    |     81.93%     |  %  |
| BATCH_SIZE    |       64      |       -        |     -    | 
|     lr        |      5e-5     |       -        |     -    |
|   step_size   |       5       |       -        |     -    | 
|     gamma     |      0.1      |       -        |     -    | 
|   best_epoch  |      11       |       20       |        | 
|   stop_epoch  |      21       |       30       |        | 
|    norm_mean  |[0.485, 0.456, 0.406]|-|-|
|    norm_std   |[0.229, 0.224, 0.225]|-|-|
|  num_classes  |       8       |        8       |    |
|    log file   | [run0](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run0.log) | [run6](https://github.com/hungjinh/galaxyZooNet/blob/resnet50/experiment/resnet50/logs/run6.log) |
