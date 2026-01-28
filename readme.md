# Image Classification using CNN (Imagenette Dataset)

## 📋 Business Question
How can we automatically classify images into their correct object categories to streamline visual content organization and improve image search efficiency?

## 🚀 Project Overview
This project formulates image classification as a machine learning task using a **Convolutional Neural Network (CNN)**. The model is designed to take an image as input and output one of ten possible object categories (e.g., 'church', 'parachute', 'gas pump').

### Key Benefits:
* **Manual Effort Reduction:** Minimizes the time and cost associated with manual tagging.
* **Improved Search:** Enhances search accuracy and content organization.
* **Scalability:** Easily processes high volumes of visual media.
* **Customer Experience:** Supports real-time applications like product recommendations.

## 📊 Dataset Details
* **Source:** [Imagenette Dataset](https://github.com/fastai/imagenette) (a 160px subset).
* **Quality:** Generally clean and balanced.
* **Classes:** 10 categories (Tench, English Springer, Cassette Player, Chain Saw, Church, French Horn, Garbage Truck, Gas Pump, Golf Ball, Parachute).
* **Resolution:** 160x160 pixels.

## 🛠️ Methodology
1. **Preprocessing:** Images are resized to 160x160 and normalized (pixel values scaled between 0 and 1).
2. **Data Augmentation:** Applied random flips, rotations, and zooms to improve generalization and prevent overfitting.
3. **Model Architecture:** A multi-layered CNN utilizing convolutional layers to capture edges, textures, and shapes.
4. **Optimization:** Explored hyperparameter tuning for learning rates and batch sizes to ensure stable training.

## 📈 Evaluation Metrics
The model's performance is measured using:
* **Accuracy:** Best overall measure for this balanced dataset.
* **Confusion Matrix:** Used to identify specific class-level errors.
* **Precision, Recall, & F1-Score:** Provided for fine-grained performance analysis.

## 💡 Recommendations & Findings
* **Layer Depth:** Use at least three convolutional layers for effective feature extraction.
* **Training Stability:** A lower learning rate is recommended for more stable training cycles.
* **Deployment:** The model is suitable for publication but should undergo additional testing on larger, more diverse datasets to ensure real-world robustness.

## 💻 Tech Stack
* **Python**
* **TensorFlow / Keras**
* **TensorFlow Datasets (TFDS)**
* **Scikit-learn**
* **Matplotlib / Seaborn**# image-classification-cnn-imagenette
