# Pokémon Image Generation with VAE and GAN

## Project Overview

This project explores deep generative learning through the implementation and comparison of two neural network architectures:

- **Variational Autoencoder (VAE)**
- **Generative Adversarial Network (GAN)**

The main objective is to generate synthetic Pokémon images and investigate the impact of latent space dimensionality, learning rate, and training duration on image quality, convergence, and training stability.

This project was conducted as part of the Master 2 VMI Generative AI practical lab.

## Dataset and Preprocessing

The dataset consists of Pokémon sprites.

The preprocessing pipeline includes:

- Image resizing to 64 × 64 pixels.
- RGB tensor conversion.
- Normalization to the [-1, 1] range.
- Batch size of 256 images.
- Data shuffling during training.

## Model Architectures

### Variational Autoencoder (VAE)

The VAE learns a probabilistic latent representation of the input images and generates new samples from this latent space.

The architecture includes:

- Convolutional encoder.
- ReLU activation functions.
- Latent mean and log variance.
- Reparameterization trick.
- Decoder based on transposed convolutions.
- Reconstruction loss and Kullback–Leibler divergence.
- Adam optimizer.

### Generative Adversarial Network (GAN)

The GAN consists of two neural networks trained through an adversarial learning process:

- **Generator:** Generates synthetic images from random latent vectors.
- **Discriminator:** Learns to distinguish real images from generated images.

The architecture uses:

- Convolutional and transposed convolutional layers.
- Batch normalization.
- ReLU, LeakyReLU, and Tanh activation functions.
- Binary cross-entropy loss with logits.
- Adam optimizer.

## Experimental Configurations

### VAE Configurations

| Configuration | Latent Dimension | Learning Rate | Epochs |
|---------------|------------------|---------------|--------|
| Configuration 1 | 128 | 0.001 | 50 |
| Configuration 2 | 256 | 0.0005 | 100 |
| Configuration 3 | 64 | 0.001 | 50 |

### GAN Configurations

| Configuration | Latent Dimension | Learning Rate | Epochs |
|---------------|------------------|---------------|--------|
| Configuration 1 | 100 | 0.0002 | 50 |
| Configuration 2 | 128 | 0.0005 | 30 |

## Results and Observations

### VAE Results

- Configuration 2 achieved the most stable convergence and the clearest reconstructions, with a reported final loss of 834.75.
- Configuration 3 produced blurrier reconstructions and less diverse generated samples.
- The VAE demonstrated relatively stable training across the tested configurations.

### GAN Results

- Configuration 1 maintained a relatively balanced adversarial training process.
- Configuration 2 exhibited significant training instability.
- The discriminator loss approached zero, while the generator loss exceeded 6.
- These results highlight the importance of maintaining a balance between the generator and the discriminator.

Since multiple hyperparameters were modified simultaneously, their individual effects cannot be isolated from these experiments alone.

## Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib
- Jupyter Notebook
- Kaggle
- Deep Learning
- Computer Vision
- Generative AI

## Repository Structure

| File | Description |
|------|-------------|
| `tp_gan.ipynb` | Complete notebook containing the source code and recorded experimental results. |
| `tp_gan_light.ipynb` | Lightweight version containing the same source code and selected experimental outputs. |
| `README.md` | Project documentation. |

**Note:** The original notebook contains numerous training visualizations, making it too large for GitHub's built-in preview.

The lightweight version is recommended for direct consultation on GitHub.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/SMOULD07/Gan.git
cd Gan
```

Install the required dependencies:

```bash
pip install torch torchvision matplotlib notebook
```

Open the notebook using Jupyter Notebook, Google Colab, or Kaggle.

A GPU is recommended to accelerate model training.

## Conclusion

This project demonstrates the capabilities and limitations of two major generative deep learning architectures.

The VAE provides relatively stable training and reliable image reconstruction, while the GAN demonstrates greater sensitivity to adversarial training dynamics.

The experimental results highlight the importance of hyperparameter selection, latent space representation, model architecture, and training stability in generative artificial intelligence.

## Author

**OULD HOCINE Samir**

Master 2 VMI — Apprenticeship Program

## References and Acknowledgments

- [Dive into Deep Learning](https://d2l.ai/)
- [PyTorch Documentation](https://pytorch.org/)
- [Pokémon Database](https://pokemondb.net/sprites)

Pokémon images © Nintendo / Game Freak.
