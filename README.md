# Lossless Compression of Malaria-Infected Erythrocyte Images Using Vision Transformer and Deep Autoencoders

Code and materials for:

> **Md Firoz Mahmud†, Zerin Nusrat†, W. David Pan.** "Lossless Compression of Malaria-Infected Erythrocyte Images Using Vision Transformer and Deep Autoencoders." *Computers* 2025, 14(4), 127. https://doi.org/10.3390/computers14040127
>
> † These authors contributed equally to this work. Open access (CC BY 4.0).

## Overview

Lossless compression lets medical images be shared quickly for remote diagnosis while every pixel is recovered exactly, which matters for telemedicine in regions affected by malaria. This work uses machine learning to make that compression more efficient:

1. **Classify.** A pre-trained Vision Transformer (ViT), fine-tuned on our data, sorts red blood cell images into malaria-infected and uninfected classes.
2. **Compress by class.** A separate deep autoencoder is trained for each class. Each autoencoder learns the structure that images in its class share and represents each image compactly.
3. **Code the residual.** The difference between each image and its autoencoder reconstruction is encoded with Huffman coding, so the original image is reconstructed exactly (lossless).

## Results (UAB dataset, bits per pixel; lower is better)

| Method | Infected cells | Uninfected cells |
|---|---|---|
| **Proposed (ViT + class-specific deep autoencoders + Huffman)** | **4.20** | **4.48** |
| CALIC | 4.79 | 4.75 |
| JPEG-LS | 4.93 | 4.90 |
| JPEG 2000 | 5.74 | 5.50 |

On infected cells, the proposed method reduces the bit rate by 12.3%, 14.7% and 26.8% compared with CALIC, JPEG-LS and JPEG 2000; on uninfected cells, by 5.7%, 8.6% and 18.5%. See the paper for the NIH dataset, classifier accuracy, the effect of misclassification and timing.

## Datasets

- **UAB malaria cell image dataset**, from the University of Alabama at Birmingham (see the paper for details).
- **NIH Malaria Cell Images dataset** (Malaria Screener), National Library of Medicine, National Institutes of Health.

The datasets are not redistributed here; please obtain them from their original sources.

## Code

The implementation (ViT classifier, class-specific deep autoencoders and Huffman residual coding) will be added to this repository.

## Related work

- Joint pattern classification and compression of red blood cell images: [Lossy-Compression](https://github.com/firozmahmud10/Lossy-Compression) (*Electronics* 2025, 14(8), 1556)
- Image deduplication with perceptual hashing and deep embeddings: [image-deduplication](https://github.com/firozmahmud10/image-deduplication) (*Electronics* 2026, 15(7), 1493)

## Citation

```bibtex
@article{mahmud2025lossless,
  author  = {Mahmud, Md Firoz and Nusrat, Zerin and Pan, W. David},
  title   = {Lossless Compression of Malaria-Infected Erythrocyte Images Using Vision Transformer and Deep Autoencoders},
  journal = {Computers},
  volume  = {14},
  number  = {4},
  pages   = {127},
  year    = {2025},
  doi     = {10.3390/computers14040127}
}
```
