
# EdgeAI: Linear Regression, SVM Classifier, and MLP Classifier on RISC-V

## Overview

This repository documents a set of EdgeAI projects that implement **Linear Regression**, an **SVM Classifier**, and an **MLP Classifier** under strict memory constraints.
The linear regression models are used to predict **startup profit** and **student scores**, while the MLP classifier is trained on the **MNIST dataset** to recognize handwritten digits.

All models undergo **8-bit post-training quantization**, and the corresponding **C header files** (weights and biases) are generated using Python. The inference code is written in C and tested using the Dev C++ compiler. Memory usage is computed using `sizeof()` and optimized to fit within **16 KB of SRAM**, making the deployment suitable for the **VSDSquadron PRO board** powered by the **SiFive FE310-G002 RISC-V SoC**.

This work is part of the learning journey in the **VLSI System Design (VSD) RISC-V Edge AI course**, demonstrating a complete *lab-to-fabric* Edge AI pipeline capable of running MNIST digit classification within extreme hardware constraints.

---

## Project Objectives

The primary aim is to build a complete embedded system capable of MNIST digit recognition on a highly resource-limited microcontroller. The key objectives include:

1. **Develop an SVM Classifier**
   Train a Support Vector Machine classifier to distinguish MNIST digits (0–9).

2. **Optimize for Edge Deployment**
   Apply aggressive post-training quantization to convert the floating-point model into an **8-bit integer** (int8) representation suitable for microcontroller inference.

3. **Generate Bare-Metal Compatible Files**
   Convert the quantized model into C header files containing weights, biases, and scaling factors.

4. **C-Based Inference Implementation**
   Develop a lightweight C inference engine capable of performing MNIST classification, achieving an accuracy of approximately **95%**.

---

## The Edge AI Challenge: Fitting an SVM Classifier in 16 KB SRAM

Typical Keras floating-point models require several megabytes of memory. In contrast, the target hardware provides only **16 KB of SRAM**. This project tackles the challenge through:

* **8-Bit Quantization**
  All model parameters and activations are quantized from 32-bit floating-point to 8-bit integers, achieving a ~4× reduction in memory footprint.

* **Optimized C Inference Engine**
  A minimal bare-metal C implementation is used to compute inference using integer-scale operations. This avoids floating-point libraries and keeps compute overhead extremely low.

---

## Repository Highlights

* Linear Regression for startup profit and student score prediction
* SVM classifier and MLP classifier for MNIST digit recognition
* Python scripts for quantization and header generation
* Memory-optimized inference C code (<16 KB SRAM)
* Verification using Dev C++
* Designed for deployment on **VSDSquadron PRO (SiFive FE310-G002)**

---

## Acknowledgments

* **VLSI System Design (VSD)** – for course material, mentorship, and project guidance
* **SiFive** – for FE310-G002 RISC-V SoC documentation and architecture details

---

If you want, I can also help you add:
✅ Badges
✅ Project structure section
✅ Build instructions
✅ Usage examples
Just tell me!
