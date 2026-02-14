# Learning Probability Density Functions using GAN on NO2 Data

## Objective
This project learns an unknown probability density function of a transformed random variable using a Generative Adversarial Network (GAN), as part of the coursework assignment.

The transformation applied is:

z = x + a_r sin(b_r x)

where:
- a_r = 0.05 × (r mod 7)
- b_r = 0.3 × (r mod 5 + 1)
- r is the university roll number.

---

## Dataset
India Air Quality Dataset  
Feature used: NO2

Source:  
https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

---

## Methodology

1. NO2 values are extracted and cleaned.
2. A roll-number-parameterized non-linear transformation is applied to obtain z.
3. A 1D GAN is trained to learn the unknown distribution of z.
4. The generator is used to produce synthetic samples.
5. The probability density function is estimated using histogram-based density estimation.

---

## GAN Architecture

**Generator:**
- Input: Gaussian noise (N(0,1))
- Fully connected network: 1 → 32 → 32 → 1
- ReLU activations

**Discriminator:**
- Input: Real or fake z sample
- Fully connected network: 1 → 32 → 32 → 1
- ReLU activations with Sigmoid output

---

## Results

The learned PDF from GAN-generated samples closely matches the distribution of the real transformed NO2 data.  
Plots comparing real vs generated distributions are included in the notebook.

---

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the dataset CSV file.
3. Run all cells sequentially.

---

