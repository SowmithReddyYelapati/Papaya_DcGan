🌿 Papaya Leaf Image Synthesis using DCGAN
📌 Project Overview

This project implements a Deep Convolutional Generative Adversarial Network (DCGAN) to generate synthetic images of papaya leaves.

The model is trained on a custom dataset of 431 papaya leaf images and learns the structural patterns, color distribution, and texture variations of real leaves to generate realistic synthetic samples.

This project demonstrates the practical application of Generative Adversarial Networks (GANs) in agricultural data augmentation and synthetic image generation.

🚀 Features

🧠 DCGAN architecture implemented using PyTorch

🎨 Generates realistic synthetic papaya leaf images

📊 Training loss visualization (Generator vs Discriminator)

🖼 Real vs Generated image comparison

💾 Model saving and checkpoint generation

🌐 Flask-based UI for:

Generate images

Save images

Download images

Clear generated outputs

🏗 Model Architecture
Generator

Input: Random noise vector (100-dimensional latent space)

Uses:

ConvTranspose2D layers

Batch Normalization

ReLU activation

Tanh output layer

Output: 64×64 RGB synthetic leaf image

Discriminator

Input: 64×64 RGB image

Uses:

Convolutional layers

Batch Normalization

LeakyReLU activation

Sigmoid output layer

Output: Probability (Real or Fake)

📂 Dataset

Total Images: 431

Image Type: PNG

Preprocessing:

Resize to 64×64

Random horizontal flip

Random rotation

Normalization to [-1, 1]

📈 Results

After training for 200 epochs:

The generator successfully learned:

Leaf shape distribution

Green color spectrum

Texture patterns

Generated images show realistic leaf-like structures.

No mode collapse observed.

Stable adversarial training behavior.

🛠 Tech Stack

Python

PyTorch

Torchvision

Matplotlib

Flask

Google Colab (Training)

VS Code (UI Development)

🎯 Applications

Agricultural dataset augmentation

Synthetic plant disease data generation

Computer vision research

GAN experimentation for small datasets

🧪 Future Improvements

Increase image resolution (128×128)

Implement WGAN-GP for improved stability

Use Diffusion Models for higher realism

Deploy as a web-based generation tool

📌 How to Run
1️⃣ Train Model (Colab)

Upload dataset ZIP

Run training notebook

Save generator.pth

2️⃣ Run Flask UI
python app.py"# Papaya_DcGan" 
