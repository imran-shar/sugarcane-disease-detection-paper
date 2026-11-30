# Sugarcane Leaf Disease Classification Results

**Dataset:** 19926 images, 6 classes.
**Leaf groups:** 3321
**Split:** Train 13944, Validation 2988, Test 2994
**Model:** MobileNetV2
**Best epoch:** 14

## Test Performance
- Accuracy: 0.8754
- Macro Precision: 0.8706
- Macro Recall: 0.8630
- Macro F1: 0.8629
- Weighted F1: 0.8745

## Per-Class Performance
| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| BacterialBlights | 0.9971 | 0.9708 | 0.9838 | 720 |
| Healthy | 0.7894 | 0.9093 | 0.8451 | 474 |
| Mosaic | 0.9223 | 0.6884 | 0.7884 | 414 |
| RedRot | 0.8388 | 0.8675 | 0.8529 | 468 |
| Rust | 0.8512 | 0.9286 | 0.8882 | 462 |
| Yellow | 0.8244 | 0.8136 | 0.8190 | 456 |

## Confusion Matrix
Rows = True labels; Columns = Predicted labels
Class order: BacterialBlights, Healthy, Mosaic, RedRot, Rust, Yellow
    699 8 6 1 4 2
    1 431 5 14 12 11
    1 67 285 11 17 33
    0 3 1 406 31 27
    0 5 4 18 429 6
    0 32 8 34 11 371

## Efficiency
{'total_params': 2422726, 'keras_size_mb': 23.71, 'latency_ms_gpu': 158.55, 'latency_ms_cpu': 247.46, 'tflite_fp32_mb': 9.55, 'tflite_quant_mb': 2.7}

## Figures
Training curves, confusion matrix and Grad-CAM figures.