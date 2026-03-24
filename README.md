# 🌿 CropVision AI — AI-Based Plant Disease Detection System

## 📌 Overview

CropVision AI is a deep learning-powered web application designed to detect plant diseases from leaf images. The system leverages a Convolutional Neural Network (CNN) trained on the PlantVillage dataset to classify plant diseases across multiple crop types.

---

## 🧠 Model Architecture

The model is a **Custom Convolutional Neural Network (CNN)** built using PyTorch.

### 🔬 Algorithm Used: Convolutional Neural Network (CNN)

A CNN is a deep learning algorithm primarily used for image classification tasks. It automatically learns spatial hierarchies of features from input images using convolution operations.

### ⚙️ What the CNN Does in This Project

1. Takes an input image of a plant leaf (224×224 RGB)
2. Extracts features using convolutional layers:

   * Edges
   * Textures
   * Disease patterns (spots, discoloration, etc.)
3. Applies pooling layers to reduce dimensionality
4. Passes features through fully connected layers
5. Outputs probabilities across **39 classes**
6. Uses `argmax` to select the final predicted class

---

## 🏗️ Model Details

* **Framework:** PyTorch
* **Input Size:** 224 × 224 × 3
* **Architecture:**

  * 4 Convolutional Blocks
  * ReLU Activation
  * MaxPooling Layers
  * Fully Connected Layers
* **Output:** 39 classes (Diseased + Healthy)
* **Dataset:** PlantVillage Dataset

---

## 🔄 Prediction Pipeline

```mermaid
graph TD
A[User Uploads Image] --> B[Preprocessing]
B --> C[Resize to 224x224]
C --> D[Convert to Tensor]
D --> E[Pass through CNN Model]
E --> F[Softmax Probabilities]
F --> G[Argmax Selection]
G --> H[Predicted Disease Class]
H --> I[Fetch Disease Info from CSV]
I --> J[Display Result to User]
```
![Model evaluations](Model/model.JPGmodel.JPG)



---

## 🌐 Tech Stack

### Backend

* Flask (Python)
* PyTorch (Model Inference)

### Frontend

* HTML5, CSS3
* Jinja2 Templating Engine

### Data

* disease_info.csv
* supplement_info.csv

---

## 📊 Features

* Upload plant leaf image
* Real-time disease prediction
* Displays:

  * Disease name
  * Description
  * Prevention methods
  * Recommended supplements
* Integrated supplement marketplace

---

## 📂 Setup Instructions

```bash
git clone https://github.com/IDK-Parth/Plant-Disease-Detection.git
cd "Plant Disease Detection/Flask Deployed App"

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

# Add model file manually
python app.p6
```
