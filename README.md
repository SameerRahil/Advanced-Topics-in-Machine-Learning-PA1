# Inductive Bias in Vision: Discriminative, Generative, and Contrastive Models through the Lens of OOD Generalization

**Group 1:** Zain Abdullah Ahmad, Sameer Rahil, Talha Asif (equal contribution)  
Department of Computer Science, Lahore University of Management Sciences (LUMS)  
Advanced Topics in Machine Learning (Prof. Muhammad Tahir), Fall 2025, Programming Assignment 1

This was a group assignment. The code and the report are the joint work of all three members.

## Abstract

Modern vision models carry different inductive biases that guide what they learn and how they perform outside the training distribution. We study these biases across three settings: discriminative (ResNet-50 vs. ViT-S/16), generative (VAE vs. GAN), and contrastive (CLIP). Using lightweight datasets and controlled changes, we test how models handle semantic cues (shape, texture, colour) and architectural factors (locality, positional sensitivity). For discriminative models, we compare clean accuracy and robustness under grayscale, stylization, cue-conflict, translations, patch shuffling, occlusion, and domain shift with PACS. For generative models, we examine fidelity vs. diversity, latent smoothness, and out-of-distribution behavior. For CLIP, we assess zero-shot classification, retrieval, and style robustness. Results show CNNs rely more on texture, while ViTs and CLIP use shape and semantics, improving robustness to shifts. VAEs trade fidelity for coverage, while GANs emphasize sharper outputs but fail more on unseen cases. There were some interesting false positives and odd results that we will cover as well, which are crucial to understand for anyone interested in these vision models. Overall, adding human-like biases through architecture or data improves OOD generalization.

## Contents

| File | What it covers |
|---|---|
| `ATML_PA1_Task_1.ipynb` | Task 1, discriminative models: ResNet-50 vs. ViT-S/16 under grayscale, stylization, cue-conflict, translation, patch shuffling and occlusion |
| `PA1_Task1_Domain_Generalization.ipynb` | Task 1, PACS domain shift for the discriminative models |
| `ATML_PA1_Task2.ipynb` | Task 2, generative models: VAE vs. GAN on visual quality, diversity, latent structure and OOD behavior |
| `ATML_PA1_Task3.ipynb` | Task 3, CLIP: zero-shot classification, PACS domain generalization, image-text retrieval and representation analysis |
| `Assignment 1.pdf` | Assignment handout |

## Acknowledgements

Thank you Dr. Tahir, Associate Professor at the EE Department at Lahore University of Management Sciences, Lahore, Pakistan, and the TAs for their guidance, namely Abdullah Bin Faisal and Haseeb Tahir.
