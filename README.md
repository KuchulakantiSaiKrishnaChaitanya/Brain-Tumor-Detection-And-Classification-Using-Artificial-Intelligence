# 🧠 Brain Tumor Detection and Classification Using Artificial Intelligence

## 📌 Project Overview

Brain Tumor Detection and Classification Using Artificial Intelligence is a deep learning-based project designed to detect the presence of brain tumors from medical images using a Convolutional Neural Network (CNN).

The system analyzes brain images and classifies them into two categories:

- **Normal:** No brain tumor detected.
- **Tumor:** Brain tumor detected.

The project integrates deep learning, image processing, and a user-friendly graphical user interface (GUI) to simplify model training, testing, and prediction.

## 🎯 Objectives

- Develop an AI-based brain tumor detection system.
- Implement a CNN model for binary image classification.
- Apply image preprocessing and data augmentation techniques.
- Evaluate model performance using testing accuracy.
- Provide an interactive graphical user interface for tumor detection.
- Explore the applications of artificial intelligence in healthcare.

## ✨ Key Features

- Automated brain tumor classification.
- CNN-based deep learning architecture.
- Image preprocessing and data augmentation.
- Training, validation, and testing datasets.
- Interactive GUI using Tkinter.
- Image upload and visualization.
- Model accuracy evaluation.
- Prediction results through pop-up messages.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| OpenCV | Computer vision library |
| NumPy | Numerical computations |
| Pandas | Data handling |
| Matplotlib | Image visualization |
| Tkinter | Graphical user interface |
| Pillow | Image handling |
| Scikit-learn | Machine learning utilities |
| PyDICOM | Medical imaging library |
| TFLearn | Deep learning library |

## ⚙️ System Workflow

1. Import the brain image dataset.
2. Preprocess and resize images to 64 × 64 pixels.
3. Apply image normalization and data augmentation during training.
4. Train the Convolutional Neural Network.
5. Validate and evaluate model performance.
6. Upload a brain image through the GUI.
7. Generate a prediction.
8. Display the classification result as Normal or Tumor.

## 🧬 CNN Model Architecture

The project uses a Sequential CNN model consisting of:

- Input layer: 64 × 64 × 3
- Three convolutional layers with 32 filters
- ReLU activation function
- Three max-pooling layers
- Flatten layer
- Fully connected dense layer with 128 neurons
- Output layer with sigmoid activation

### Model Configuration

| Parameter | Value |
|---|---|
| Model | Convolutional Neural Network |
| Optimizer | Adam |
| Loss Function | Binary Cross-Entropy |
| Epochs | 9 |
| Batch Size | 32 |
| Image Size | 64 × 64 |
| Classification | Binary |
| Evaluation Metric | Accuracy |

## 📂 Dataset

The dataset contains brain images organized into three subsets:

- **Training Dataset:** Used to train the CNN model.
- **Validation Dataset:** Used to validate model performance during training.
- **Testing Dataset:** Used to evaluate the trained model.

Each subset is organized into Normal and Tumor categories.

## 🚀 Installation and Execution

### Prerequisites

- Python
- pip package manager
- Tkinter
- A compatible TensorFlow and Keras environment

### Step 1: Download the Repository

Clone or download this GitHub repository to your local machine.

### Step 2: Install Dependencies

Install the required Python libraries using the following command:

`pip install tensorflow keras numpy pandas matplotlib opencv-python Pillow scikit-learn pydicom tflearn`

Note: The original implementation uses legacy TensorFlow, Keras, TFLearn, and Pillow APIs. Compatible library versions or minor code updates may be required.

### Step 3: Run the Application

Open a terminal inside the Source Code directory and execute:

`python pbrain.py`

### Step 4: Use the Application

- Click **Import Data** to load the dataset directory.
- Click **Train Data** to train the CNN model.
- View the testing accuracy.
- Click **Test Data** to upload a brain image.
- View the predicted classification result.

## 📊 Expected Output

The application displays one of the following classification results:

- 🟢 Normal — No tumor detected.
- 🔴 Tumor — Tumor detected.

The system also displays the model's testing accuracy after training.

## 🏥 Applications

- AI-based medical image analysis.
- Computer-aided tumor detection research.
- Healthcare automation research.
- Deep learning research and development.
- Academic and educational projects.

## 🔮 Future Enhancements

- Improve model accuracy using advanced CNN architectures.
- Implement transfer learning using ResNet, VGG16, or EfficientNet.
- Extend binary classification to multiple tumor types.
- Implement tumor localization and segmentation.
- Develop a web-based application using Flask or Streamlit.
- Save and reuse trained models.
- Add precision, recall, F1-score, and confusion matrix visualizations.
- Improve prediction preprocessing and model reliability.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not clinically validated and should not be used as a substitute for professional medical diagnosis or treatment.

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

## ⭐ Support

If you find this project useful, consider giving this repository a star.

---

**Artificial Intelligence | Deep Learning | CNN | Computer Vision | Healthcare**
