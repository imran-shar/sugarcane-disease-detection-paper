# Explanation-guided training: results

**Method:** Both models use the same MobileNetV2 backbone, CAM-compatible head, leakage-free split, class weights and augmentation. Baseline uses cross-entropy only. Guided training uses cross-entropy plus explanation consistency loss (lambda=0.5). Seed: 42.

**Explanation metrics:** CAM consistency and deletion drop.

| Model | Lambda | Test Acc | Macro F1 | Best Val Loss | Epochs | H-flip | V-flip | CAM Drop | Random Drop |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 0.0 | 0.8570 | 0.8421 | 0.4127 | 15 | 0.814 | 0.701 | 0.254 | 0.171 |
| Explanation-guided | 0.5 | 0.8928 | 0.8842 | 0.3362 | 20 | 0.126 | 0.070 | 0.256 | 0.252 |

**Main MobileNetV2 experiment:** Test accuracy 0.8754, Macro F1 0.8629.

**Figure:** gradcam_compare.png (Baseline vs Explanation-guided)