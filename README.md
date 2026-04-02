# Fashion MNIST GAN

This project implements a Generative Adversarial Network (GAN) using TensorFlow and Keras to generate Fashion MNIST images.

The GAN consists of a Generator that creates fake images from random noise and a Discriminator that tries to distinguish between real and fake images. Both networks are trained together in an adversarial setup.

---

## Project Structure

fashion-mnist-gan/
│
├── saved_models/
│   ├── generator_model.keras
│   └── discriminator_model.keras
│
├── Training/
│   ├── training_mode.ipynb
│   └── generated_images/
│
├── README.md
├── requirements.txt
└── .gitignore

---

## How the GAN works

1. Random noise is generated.
2. The Generator converts noise into a fake image.
3. The Discriminator receives real and fake images.
4. The Discriminator learns to distinguish real vs fake.
5. The Generator learns to fool the Discriminator.
6. Over time, the Generator produces more realistic images.

---

## Training Details

- Dataset: Fashion MNIST
- Image size: 28x28 (grayscale)
- Batch size: 128
- Noise vector size: 100
- Epochs used: 10 (for demonstration)

For better image quality, train for more epochs (e.g., 50–100 epochs).

---

## Results

Generated images are saved in:

```bash
Training/generated_images/
```

Trained models are saved in:
```bash
saved_models/
```

---

## How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt
```
2. Open the notebook:
```bash
jupyter notebook
```
3. Run all cells in:
```bash
Training/training_mode.ipynb
```

---

## Future Improvements

- Train for more epochs to improve image quality
- Use deeper Generator and Discriminator networks
- Add model checkpoints during training
- Use different GAN architectures (DCGAN, WGAN)

---

## Author

Pallvi ------- Machine Learning / AI Student

This project was created as part of learning Deep Learning and Generative Models.
