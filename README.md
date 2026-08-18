# YOLOv1210: NMS-Free Attention-Centric Real-Time Object Detector

YOLOv1210 is an end-to-end object detector that combines the **attention-centric backbone and neck of YOLOv12** with the **NMS-free detection head and label-assignment strategy of YOLOv10**.

The architecture is designed to retain the global modelling capabilities of YOLOv12 while eliminating Non-Maximum Suppression (NMS) from the inference pipeline.

YOLOv1210 is also referred to as **YOLO Floridsdorf**.

## Architecture

YOLOv1210 consists of:

* **Backbone:** YOLOv12
* **Neck:** YOLOv12
* **Detection head:** YOLOv10 end-to-end detection head
* **Post-processing:** no NMS required
* **Detection paradigm:** one-stage, end-to-end object detection
* **Model variants:** nano (`n`), small (`s`), medium (`m`), large (`l`) and extra-large (`x`)

The YOLOv12 backbone and neck contain attention-centric components, including **Area Attention** and Residual-Efficient Layer Aggregation Network (**R-ELAN**) structures.

During training, YOLOv1210 follows the dual label-assignment approach used by YOLOv10:

* a **one-to-many branch** provides dense supervision during training;
* a **one-to-one branch** is trained for end-to-end prediction.

The one-to-many branch is discarded after training. Inference is performed exclusively through the one-to-one detection head, producing final object detections directly without an NMS post-processing stage.

## Model variants

| Model       | Parameters |   FLOPs | COCO mAP | RTX A6000 latency |
| ----------- | ---------: | ------: | -------: | ----------------: |
| YOLOv1210-n |      2.6 M |   6.5 G |   39.94% |           1.34 ms |
| YOLOv1210-s |      9.2 M |  21.3 G |   46.94% |           1.85 ms |
| YOLOv1210-m |     20.1 M |  67.4 G |   51.91% |           2.88 ms |
| YOLOv1210-l |     26.3 M |  88.7 G |   53.57% |           4.40 ms |
| YOLOv1210-x |     59.0 M | 198.7 G |   55.07% |           6.07 ms |

COCO accuracy is reported using COCO-style **mAP@0.50:0.95**.

Latency measurements were performed on an **NVIDIA RTX A6000** after exporting the models to **FP16 TensorRT**, using batch size 1. Pre-processing latency is excluded. Each configuration was benchmarked ten times and the mean inference latency is reported.

## Comparison with YOLOv12

The primary architectural difference between YOLOv1210 and YOLOv12 is the detection head.

YOLOv12 uses a conventional detection head requiring NMS during inference, whereas YOLOv1210 replaces it with the end-to-end YOLOv10 detection head.

Measured latency reductions relative to YOLOv12 were largest for smaller model variants:

| Variant | YOLOv12 | YOLOv1210 | Reduction |
| ------- | ------: | --------: | --------: |
| n       | 1.45 ms |   1.34 ms |      7.6% |
| s       | 1.96 ms |   1.85 ms |      5.6% |
| m       | 2.98 ms |   2.88 ms |      3.4% |
| l       | 4.48 ms |   4.40 ms |      1.8% |
| x       | 6.23 ms |   6.07 ms |      2.6% |

The relative benefit of removing NMS decreases as model size increases because the neural-network forward pass accounts for an increasingly large proportion of total inference latency.

## COCO training

All YOLOv1210 variants were trained on the **MS COCO training split**.

Training configuration:

* **Input resolution:** 640 × 640 px
* **Epochs:** 600
* **Batch size:** 128
* **Framework:** Ultralytics-based training pipeline
* **Precision / attention implementation:** Flash Attention was used for the attention layers

Hardware:

* `n`, `s`, `m`: 4 × NVIDIA RTX 3090
* `l`, `x`: 4 × NVIDIA RTX A6000

Approximate training time ranged from **38 hours for the nano variant** to **152 hours for the extra-large variant**.

## Training augmentation

Augmentation intensity was scaled with model size.

| Variant | scale | mixup | copy_paste |
| ------- | ----: | ----: | ---------: |
| n       |   0.5 |  0.00 |       0.10 |
| s       |   0.9 |  0.05 |       0.15 |
| m       |   0.9 |  0.15 |       0.40 |
| l       |   0.9 |  0.15 |       0.50 |
| x       |   0.9 |  0.20 |       0.60 |

Larger variants therefore received progressively stronger MixUp and Copy-Paste augmentation.

## Intended use

YOLOv1210 is intended for research on:

* real-time object detection;
* end-to-end / NMS-free detection;
* attention-centric object detectors;
* latency–accuracy trade-offs;
* edge and resource-constrained deployment;
* comparison of convolutional and attention-based detection architectures.

The five model scales allow evaluation across a wide range of computational budgets, from lightweight edge-oriented configurations to high-capacity GPU deployment.
