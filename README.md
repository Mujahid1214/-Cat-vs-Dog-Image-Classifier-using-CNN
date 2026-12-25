# 🐱🐶 Cat vs Dog Image Classifier using CNN

A Convolutional Neural Network built with TensorFlow/Keras that classifies an image as a **cat** or a **dog**.

## Table of Contents
[Overview](#overview) · [Dataset](#dataset) · [Model](#model) · [Workflow](#workflow) · [How to Run](#how-to-run) · [Author](#about-the-author)

## Overview
A binary image classification project covering the full pipeline: downloading data with the Kaggle API, preprocessing, building a CNN from scratch, training, evaluation and prediction on new images.

## Dataset
[Dogs vs Cats on Kaggle](https://www.kaggle.com/datasets/salader/dogs-vs-cats)

## Model
| Stage | Details |
|---|---|
| Input | 256 x 256 RGB, scaled to 0-1 |
| Conv blocks | 32, 64, 128 filters (3x3, ReLU), each with BatchNorm and MaxPooling |
| Dense | 128 and 64 units (ReLU), Dropout 0.1 |
| Output | 1 unit, sigmoid (below 0.5 = cat, otherwise dog) |

**Training:** Adam optimizer, binary cross-entropy, batch size 32, 10 epochs.
The dataset's `test` folder is used for validation.

## Workflow
1. **Data:** download and extract the dataset from Kaggle.
2. **Loading:** `image_dataset_from_directory` with inferred labels.
3. **Preprocessing:** resize to 256 x 256 and scale pixels to 0-1.
4. **Training:** fit the CNN for 10 epochs with validation.
5. **Evaluation:** compare train and validation accuracy and loss to spot overfitting.
6. **Inference:** read an image with OpenCV, convert BGR to RGB, resize and predict.

```python
img = cv2.cvtColor(cv2.imread(image_path), cv2.COLOR_BGR2RGB)
x = cv2.resize(img, (256, 256)).reshape((1, 256, 256, 3)) / 255.0
label = "Dog" if model.predict(x)[0][0] >= 0.5 else "Cat"
```

## Tech Stack
Python, TensorFlow, Keras, OpenCV, Matplotlib, Google Colab

## How to Run
The script is exported from Colab and contains `!` shell commands, so run it in Colab (GPU recommended), not with `python`.

1. Create a Kaggle API token and upload `kaggle.json` to Colab.
2. Paste the code from `dogs_vs_cats__Classification-CNN_project.py` into a notebook and run it.
3. To test your own image, upload it as `/content/cat.jpg`.

> Never commit `kaggle.json` to GitHub.

## Results
The script plots training and validation accuracy and loss for each epoch.

## Future Improvements
- Data augmentation
- Stronger dropout and early stopping
- Transfer learning (e.g. MobileNetV2)

## About the Author
**Mujahid Hussain**, Full Stack AI Engineer, Islamabad, Pakistan

- 7+ years of experience, freelancing since 2018
- Top Rated on Upwork, 100% Job Success Score, 100+ completed projects
- Owner of Mujahid Toorie Tea Cafe, Parachinar

### Skills
| Area | Tools |
|---|---|
| AI and Automation | LangChain, CrewAI, RAG, n8n, Make.com |
| Web Scraping | Playwright, Scrapy, Selenium, BeautifulSoup |
| Backend | Flask, FastAPI |
| Data | Pandas, SQL, Power BI |

### Education
- BS Computer Science, NUML Islamabad (2020-2024)
- HSSC (ICS), GPHC Parachinar
- SSC General Science, AIPHS Parachinar

### Certifications
- IBM Cognitive Class (2026): Data Visualization with Python, Data Analysis with Python, Python 101 for Data Science, SQL and Relational Databases 101, Prompt Engineering for Everyone
- AI Skills Passport (EY and Microsoft)
- Data Analytics Bootcamp (Alex Freberg)
- Automation with Python (Google)
- Data Cleaning (Cisco)
- Python Programming / Web Scraping (Coursera)

### Languages
Pashto (native), English and Urdu (fluent), German (basic)

### Contact
- Email: mujahid2244@gmail.com
- Phone: +92 307 5192466
- GitHub: [Mujahid1214](https://github.com/Mujahid1214)
- LinkedIn: [mujahid-hussain](https://www.linkedin.com/in/mujahid-hussain-b20518226)
