# Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning
# 🫁 Pediatric Pneumonia Recognition in Chest X-rays Using Deep Learning

## 📌 Project Overview

Pediatric Pneumonia Recognition in Chest X-rays is a Deep Learning project developed using Python to classify pediatric chest X-ray images into two categories: **NORMAL** and **PNEUMONIA**.

The primary objective of this project is to explore how Artificial Intelligence and Deep Learning techniques can be applied to medical image classification.

The project uses a Convolutional Neural Network (CNN) based transfer learning approach with the **DenseNet-161 architecture** to identify visual patterns in chest X-ray images and classify them into the respective categories.

This project demonstrates the application of deep learning, image processing, transfer learning, and model evaluation techniques in the healthcare domain.

**Note:** This is an academic research project and is not intended to replace professional medical diagnosis or clinical evaluation.

---

## 🎯 Project Objectives

- Develop a deep learning model for pediatric chest X-ray image classification.
- Classify chest X-ray images into NORMAL and PNEUMONIA categories.
- Apply transfer learning using the DenseNet-161 architecture.
- Perform image preprocessing and data preparation.
- Train and evaluate a deep learning classification model.
- Analyze model performance using evaluation metrics.
- Explore the application of Artificial Intelligence in medical image analysis.

---

## 📂 Dataset Information

**Dataset Name:** Chest X-Ray Images (Pneumonia)

**Source:** Kaggle

**Dataset Link:** [Pediatric Chest X-ray Dataset](https://www.kaggle.com/datasets/andrewmvd/pediatric-pneumonia-chest-xray)

The dataset contains pediatric chest X-ray images categorized into two classes.

### Dataset Categories

| Category | Description |
|---|---|
| NORMAL | Chest X-ray images classified as normal |
| PNEUMONIA | Chest X-ray images classified as showing pneumonia |

### Dataset Characteristics

- Medical image dataset.
- Pediatric chest X-ray images.
- Binary image classification.
- Labeled image categories.
- Used for deep learning model development and evaluation.

**Dataset Size:** 5,232 images (project dataset figure; verify against the final notebook outputs).

---

## 🛠️ Technologies & Libraries Used

The project uses Python and deep learning libraries for image processing, model development, training, and evaluation.

| Technology / Library | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning model development |
| Torchvision | Pretrained models and image transformations |
| DenseNet-161 | CNN architecture for image classification |
| NumPy | Numerical operations |
| Pandas | Data handling and manipulation |
| Matplotlib | Data visualization |
| PIL | Image loading and processing |
| Scikit-learn | Model evaluation and performance metrics |

---

## 🧠 Deep Learning Architecture – DenseNet-161

DenseNet-161 is a Convolutional Neural Network (CNN) architecture used for image classification.

DenseNet stands for Densely Connected Convolutional Network.

Its main feature is dense connectivity, where layers receive feature information from preceding layers within dense blocks.

### Why DenseNet-161?

- Supports feature reuse through dense connections.
- Improves information flow between network layers.
- Uses pretrained image features through transfer learning.
- Provides a deep architecture for image classification tasks.

### Transfer Learning

Transfer learning is a technique in which a pretrained model is adapted to a new classification task.

In this project, DenseNet-161 is used as the pretrained architecture and adapted for pediatric chest X-ray classification.

---

## ⚙️ Project Workflow

The project follows a structured deep learning workflow.

1. **Dataset Collection:** Obtain pediatric chest X-ray images.
2. **Data Preparation:** Organize images into NORMAL and PNEUMONIA categories.
3. **Image Preprocessing:** Resize, normalize, and transform images.
4. **Model Selection:** Use the pretrained DenseNet-161 architecture.
5. **Model Development:** Adapt the architecture for binary classification.
6. **Model Training:** Train or fine-tune the model using labeled images.
7. **Model Evaluation:** Evaluate classification performance using suitable metrics.
8. **Prediction:** Classify chest X-ray images into the two categories.
9. **Result Analysis:** Review model performance and classification outcomes.

---

## 🖼️ Image Preprocessing

Image preprocessing is an important stage because deep learning models require images in a consistent format.

The preprocessing workflow includes:

- Loading chest X-ray images from the dataset.
- Organizing images according to their class labels.
- Resizing images to the required model input dimensions.
- Converting images into tensors.
- Normalizing image pixel values.
- Preparing image labels for classification.
- Separating data into training, validation, and testing sets.

These operations help prepare the medical images for deep learning model training.

---

## 🏗️ Model Training & Classification

The DenseNet-161 architecture is used to learn visual features from pediatric chest X-ray images.

### Classification Process

1. Input a chest X-ray image.
2. Perform image preprocessing.
3. Pass the processed image through the DenseNet-161 network.
4. Extract relevant image features.
5. Generate classification scores.
6. Predict the corresponding category.

### Classification Output

| Class | Prediction |
|---|---|
| NORMAL | Normal chest X-ray category |
| PNEUMONIA | Pneumonia chest X-ray category |

---

## 📊 Model Performance & Results

The model's performance is evaluated using classification metrics.

### Project Results

| Evaluation Parameter | Result |
|---|---|
| Model Architecture | DenseNet-161 |
| Dataset Size | 5,232 images |
| Validation Accuracy | 95.35% |
| Classification Type | Binary Classification |
| Classes | NORMAL and PNEUMONIA |

**Note:** The validation accuracy of 95.35% is the previously reported project result. It represents validation performance, not necessarily independent test accuracy or clinical diagnostic accuracy.

### Evaluation Metrics

**1. Accuracy**

Measures the percentage of correctly classified images.

**2. Precision**

Measures how many images predicted as pneumonia actually belong to the pneumonia category.

**3. Recall**

Measures how many actual pneumonia images are correctly identified by the model.

**4. F1-Score**

Represents the balance between precision and recall.

**5. Confusion Matrix**

Provides a summary of correct and incorrect classification predictions.

These metrics help evaluate model performance beyond accuracy alone.

---

## 💡 Applications of the Project

This project demonstrates potential applications of deep learning in healthcare research.

| Application | Purpose |
|---|---|
| Medical Image Analysis | Analyze chest X-ray images |
| AI-Assisted Screening Research | Explore automated image classification |
| Healthcare Research | Study AI applications in medical imaging |
| Computer Vision | Apply deep learning to visual data |
| Medical AI Development | Explore CNN-based classification systems |

**Important:** The model is intended for academic and research purposes only. It has not been established as a clinically validated diagnostic tool and should not be used independently for patient diagnosis or treatment decisions.

---

## 📁 Repository Structure

```text
Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning/
│
├── Pediatric_Pneumonia_Recognition_in_Chest_X_rays_Using_Deep_Learning_Techniques.ipynb
│   └── Python notebook containing image preprocessing,
│       deep learning implementation and model analysis.
│
├── Shaik_Ashraf_Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning.pdf
│   └── Project documentation and report.
│
├── Shaik_Ashraf_Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning.pptx
│   └── Project presentation.
│
└── README.md
    └── Project documentation.
```

---

## ▶️ How to Run This Project

Follow these steps to execute the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/shaikashraf2000/Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Pediatric-Pneumonia-Recognition-in-Chest-X-rays-Using-Deep-Learning
```

### Step 3: Install Required Libraries

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn pillow jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Project Notebook

Open the following notebook:

`Pediatric_Pneumonia_Recognition_in_Chest_X_rays_Using_Deep_Learning_Techniques.ipynb`

Execute the notebook cells to explore image preprocessing, model development, training, and evaluation.

**Note:** Ensure that the dataset is downloaded and placed in the directory structure expected by the notebook. Also, use a compatible PyTorch environment.

---

## 📚 Skills Demonstrated

Through this project, I gained practical exposure to:

- Python Programming
- Artificial Intelligence
- Deep Learning
- Machine Learning Fundamentals
- Convolutional Neural Networks (CNN)
- Transfer Learning
- DenseNet-161 Architecture
- PyTorch
- Image Processing
- Medical Image Classification
- Data Preprocessing
- Model Training and Evaluation
- Performance Metrics
- Computer Vision

---

## 🚀 Future Enhancements

The project can be extended with additional features and improvements:

- Implement additional CNN architectures such as ResNet and EfficientNet.
- Compare the performance of different pretrained models.
- Improve model generalization through data augmentation.
- Perform detailed precision, recall, and F1-score analysis.
- Implement Grad-CAM for model explainability and visualization.
- Develop an interactive interface for uploading and classifying chest X-ray images.
- Perform external validation using independent datasets.
- Explore model deployment using Flask or FastAPI.

---

## 👨‍💻 Author

**Shaik Ashraf**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | AI/ML

- **GitHub:** [shaikashraf2000](https://github.com/shaikashraf2000)
- **LinkedIn:** [Shaik Ashraf](https://www.linkedin.com/in/shaik-ashraf-830156275/)

---

## ⭐ Conclusion

The Pediatric Pneumonia Recognition project demonstrates the application of Artificial Intelligence and Deep Learning in medical image classification.

By utilizing the DenseNet-161 architecture and transfer learning, the project explores how chest X-ray images can be classified into NORMAL and PNEUMONIA categories.

This project provides practical experience in Python programming, deep learning, CNN architectures, image preprocessing, transfer learning, and model evaluation.

It also highlights the potential of AI-based image analysis in healthcare research.

**If you find this project interesting, feel free to explore the repository and share your feedback!**
