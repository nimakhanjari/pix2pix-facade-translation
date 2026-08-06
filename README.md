# Pix2Pix Facade Translation

## Overview

This course project implements Pix2Pix from scratch to translate architectural segmentation masks into facade images. A U-Net generator preserves spatial structure through skip connections, while a PatchGAN discriminator encourages locally realistic texture.

## Objectives

- Build a paired image-to-image translation pipeline without pretrained weights.
- Combine adversarial and pixel-wise L1 losses.
- Evaluate generated facades using quantitative and visual criteria.

## Technologies Used

Python, PyTorch, Torchvision, NumPy, Pillow, Matplotlib, scikit-image, and Gradio.

## Methodology

The notebook loads paired facade/mask images, applies resizing and normalization, trains a U-Net generator against a PatchGAN discriminator, and evaluates outputs with PSNR and SSIM. It also contains a small Gradio demonstration.

## How to Run

1. Create an environment and install `requirements.txt`.
2. Download the paired Facades dataset and update the dataset path cell.
3. Open `notebooks/pix2pix_facade_translation.ipynb` and run the cells in order.

The original experiment was developed in Google Colab, so Drive-specific path cells must be adapted for local execution.

## Skills Demonstrated

Deep learning, GAN training, U-Net design, paired data pipelines, image-quality evaluation, and experiment communication.

## Attribution

This was a two-person university course project. The notebook retains the original authorship information. Contributions should be described more precisely before using the repository in an individual CV.
