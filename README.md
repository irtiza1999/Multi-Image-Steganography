# Enhanced CNN Approaches for Multi-Image Embedding in Image Steganography

[![IEEE ICICT 2024](https://img.shields.io/badge/Conference-IEEE%20ICICT%202024-blue.svg)](https://ieeexplore.ieee.org/document/10839645)

## Overview

This project presents a novel Convolutional Neural Network (CNN)-based framework for multi-image steganography, allowing the concealment of two or three secret images into a single cover image. Our approach seeks to maximize payload capacity, minimize encoding/decoding errors, and significantly enhance security through the integration of modern cryptographic techniques (AES, ChaCha20) and architectural key integration.

---

## Features

- Hide multiple secret images (2 or 3) within a cover image invisibly.
- Multi-scale CNN encoder and modular decoder design.
- Enhanced security using AES and ChaCha20 encryption before embedding.
- Architectural key integration for key-based decryption robustness.
- High performance: 97%+ decoding accuracy and high structural similarity metrics.
- Robustness to Gaussian noise and adversarial scenarios.
- Performance validated on Tiny-ImageNet and CIFAR-10 datasets.

---

## Conference Paper

- **Title:** Enhanced CNN Approaches for Multi-Image Embedding in Image Steganography  
- **Authors:** Md. Irtiza Hossain, Farhan Ishraq Fagun, Rafi Zaman Saukhin, Samiul Kadir, Ishtiaq Samiul, Muhammad Iqbal Hossain  
- **Conference:** 2024 2nd International Conference on Information and Communication Technology (ICICT)  
- **DOI:** [10.1109/ICICT64387.2024.10839645](https://ieeexplore.ieee.org/document/10839645)

---


## Methodology

- **Encoder:** Multi-scale feature extraction using 3x3, 4x4, 5x5 convolutional layers. Capable of simultaneously processing 2 or 3 secret images along with the cover image.
- **Decoder:** Identical architectures for each secret image, leveraging Gaussian noise for generalization and multi-scale convolution for precise recovery.
- **Loss Functions:**  
  - `rev_loss(S, S') = β * ||S - S'||^2`  
  - `full_loss(C, C', S1, S1', ...) = ||C - C'||^2 + β * sum_i ||Si - Si'||^2`

- **Security:**  
  - Secret images are pre-encrypted with AES or ChaCha20.
  - Crypto-key integration at the architectural level. Incorrect key leads to high error and poor accuracy in decoded images.

---

## Datasets

- **Tiny ImageNet:** 10,000 samples (64x64 size), 200 classes. 70% train, 30% test. Subsets for multiple secrets and covers.
- **CIFAR-10:** 10,000 test images used for cross-domain validation (32x32 size, 10 classes).

---

## Results

Key findings:

- **Two-Image Steganography:**  
  - Decoding accuracy: ~97.16% and 97.28% for the two secrets.
  - Cover accuracy: ~95.16%.
  - Error per pixel (EPP) as low as 9.49.
- **Three-Image Steganography:**  
  - Decoding accuracy: S1: 96.39%, S2: 94.82%, S3: 94.76%.
  - Cover accuracy: 93.84%.
- **Activation Function:** Leaky ReLU (Lrelu) performed best compared to ReLU and TanH for both error reduction and accuracy.

---

## Security Analysis

- **AES (128-bit)** and **ChaCha20** proven effective for image-level encryption.
- Partial key knowledge leads to failed decryption and high error.
- Architectural key integration requires the correct cryptographic key for successful extraction.
- AES generally yields higher PSNR and SSIM than ChaCha20 in experiments.

---

## Key Metrics

| Metric         | Cover    | S1      | S2      | S3      |
|----------------|----------|---------|---------|---------|
| Accuracy (%)   | 91–97    | 94–98   | 94–98   | 94–97   |
| EPP            | 8–30     | 4–15    | 5–19    | 11–20   |
| SSIM           | 0.85–0.99| 0.95–0.99|0.93–0.99|0.91–0.99|
| PSNR (dB)      | 25–36    | 28–38   | 24–38   | 24–37   |

---



## Contributors

- Md. Irtiza Hossain – [md.irtiza.hossain@g.bracu.ac.bd](mailto:mohammad.irtiza.hossain@gmail.com)
- Farhan Ishraq Fagun – [farhan.ishraq.fagun@g.bracu.ac.bd](mailto:farhan.ishraq.fagun@g.bracu.ac.bd)
- Rafi Zaman Saukhin – [rafi.zaman.saukhin@g.bracu.ac.bd](mailto:rafi.zaman.saukhin@g.bracu.ac.bd)
- Samiul Kadir – [sk.samiul.kadir@g.bracu.ac.bd](mailto:sk.samiul.kadir@g.bracu.ac.bd)
- Ishtiaq Samiul – [ishtiaq.samiul@g.bracu.ac.bd](mailto:ishtiaq.samiul@g.bracu.ac.bd)
- Muhammad Iqbal Hossain – [iqbal.hossain@bracu.ac.bd](mailto:iqbal.hossain@bracu.ac.bd)

---

## License

This project is released under the [IEEE Conference Usage Policy](https://www.ieee.org/publications/index.html). For academic and research use only. For commercial or extended usage, contact the authors.
