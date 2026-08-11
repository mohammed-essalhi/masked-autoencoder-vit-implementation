##  Overview
This repository contains a from-scratch PyTorch implementation of a **Masked Autoencoder (MAE)** based on the Vision Transformer (ViT) 
architecture. The project demonstrates how self-supervised pre-training can efficiently scale ViTs by learning robust, 
holistic representations without relying on massive labeled datasets.

##  Architecture & Methodology
* **Asymmetric Encoder-Decoder:** The heavy ViT encoder processes only the visible 25% of the image patches, drastically reducing computational cost and memory footprint. A lightweight Transformer decoder then reconstructs the full image.
* **Extreme Masking (75%):** By randomly masking a high ratio of patches, the model cannot rely on simple local extrapolation. It is forced to learn global structural and semantic understanding.
* **Pixel-Level Reconstruction:** The model uses raw pixels as the reconstruction target, bypassing the need for a complex visual tokenizer.

##  Hyperparameter Optimization
Instead of blindly applying ImageNet parameters, the training was specifically optimized for the **CIFAR-10** dataset:
* **Epochs:** 400 (Identified as the optimal sweet spot for convergence and computational efficiency, compared to the 800+ epochs typically required for larger datasets).
* **Batch Size:** 256 (Chosen as the best trade-off for gradient stability and generalization).

##  Benchmarking & Results
To evaluate the quality of the learned latent representations, the pre-trained MAE encoder was tested against a baseline Standard ViT using three distinct approaches:

| Methodology | Accuracy | Description |
| :--- | :---: | :--- |
| **Fine-Tuning** | **84.89%** | Unfreezing and updating all weights (Encoder + Classification Head). Proves the MAE provides a highly powerful initialization. |
| **Standard ViT** | **69.83%** | Training an identical ViT strictly from scratch (random initialization). |
| **Linear Probing** | **41.95%** | Freezing the MAE encoder and training only the classification head. Expectedly lower, as MAE reconstructs raw pixels rather than discrete semantic tokens, making raw features less linearly separable. |

**Conclusion:** The ~15% accuracy gain during fine-tuning over the standard ViT confirms that the MAE pre-training successfully learns robust, reusable representations, making it a powerful initialization engine for downstream Computer Vision tasks.

##  Repository Structure
* `01_MAE_Optimization.ipynb`: Details the hyperparameter tuning phase (Epochs and Batch Size optimization).
* `02_MAE_Benchmarking.ipynb`: Contains the core implementation, training, reconstruction visualizations, and the comparative analysis (Linear Probing vs. Fine-Tuning vs. Scratch).
* `MAE.pdf` & `prensentation.pdf`: Project presentations and theoretical background.

##  Author
**Mohammed Essalhi**
* [LinkedIn](https://linkedin.com/in/mohammed-essalhi-23794b24b)