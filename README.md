# Indian Food Image Classification

This project implements an image classification model to recognize and categorize various types of Indian cuisine. The goal is to build a robust model, likely a **Convolutional Neural Network (CNN)**, that can accurately predict the dish from an input image.

## 📌 Project Overview

Image classification is a core task in computer vision. This notebook demonstrates the end-to-end process of preparing a large image dataset, building a deep learning model, and training it for multiclass classification.

**Key Features:**
* **Data Preparation:** Handles the extraction and organization of the image dataset from a ZIP archive.
* **Data Exploration:** Analysis of class distribution and sample images.
* **Model Building:** Construction of a CNN architecture (or fine-tuning a pre-trained model like VGG, ResNet, etc.).
* **Training and Evaluation:** Training the model and assessing performance using accuracy and loss metrics.

## 📂 Dataset

The project utilizes a dataset of various Indian food items, extracted from a compressed file (e.g., `archive.zip`). The dataset contains multiple classes, including popular dishes such as:

* Biryani
* Butter Chicken
* Chana Masala
* Gajar Ka Halwa
* Vada Pav
* ...and many others.

*Note: The script handles the extraction of the ZIP file into a structure suitable for image processing.*

## 🛠️ Technologies Used

* **Python 3.x**
* **TensorFlow / Keras:** For building and training the Deep Learning model.
* **NumPy:** Numerical operations.
* **Pandas:** Data inspection (if needed for metadata).
* **Matplotlib & OpenCV:** Data visualization and image preprocessing.
* **`zipfile` & `os`:** For file handling and directory creation.

## 📊 Methodology (Assumed CNN Workflow)

1.  **Data Extraction:** The compressed image archive is extracted and organized into class-specific folders.
2.  **Image Preprocessing:** Images are resized, normalized (scaled), and augmented (if necessary) to prepare them for the CNN.
3.  **Model Architecture:** A Convolutional Neural Network (CNN) is defined, typically consisting of Convolutional, Pooling, and Fully Connected layers.
4.  **Model Training:** The model is compiled and trained over multiple epochs.
5.  **Evaluation:** The final model performance is measured on a held-out test set to report metrics like validation accuracy and loss.

## 🚀 How to Run

1.  Clone the repository.
2.  Install the required libraries (including the deep learning framework):
    ```bash
    pip install tensorflow keras numpy pandas matplotlib opencv-python
    ```
3.  Place the image dataset ZIP file (e.g., `archive.zip` or whatever the original name was) into the project directory.
4.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook Prodigy04_food.ipynb
    ```

**[Your Name]**
* [LinkedIn Profile Link]
* [GitHub Profile Link]
