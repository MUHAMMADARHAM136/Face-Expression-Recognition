# Face Expression Recognition Project

This project is a deep learning model for recognizing facial expressions in images and real-time video streams. The model is built using a Convolutional Neural Network (CNN) and trained on a Kaggle dataset.

---

## 🎯 Purpose

The primary goal of this project is to develop and train a robust CNN model that can accurately classify seven distinct human facial expressions: **angry**, **disgust**, **fear**, **happy**, **neutral**, **sad**, and **surprise**.

---

## 💻 Dependencies

This project requires the following libraries, which are installed in the notebook:
* `opendatasets`
* `numpy`
* `matplotlib`
* `seaborn`
* `tensorflow`
* `scikit-learn`
* `flask`
* `requests`
* `werkzeug`

---

## 📊 Dataset

The model is trained on the **Face Expression Recognition Dataset** from Kaggle. The dataset contains thousands of grayscale images of faces, categorized into the seven expression classes. The dataset URL is provided within the notebook: [https://www.kaggle.com/datasets/jonathanoheix/face-expression-recognition-dataset/data](https://www.kaggle.com/datasets/jonathanoheix/face-expression-recognition-dataset/data).

---

## ⚙️ Model Architecture

The model is a sequential Keras model with the following layers:
* `Conv2D` layers for feature extraction
* `MaxPooling2D` layers for down-sampling
* `BatchNormalization` layers for stabilizing and speeding up training
* `Dropout` layers for preventing overfitting
* `Dense` layers for classification

The model is compiled with the **Adam optimizer** and **categorical cross-entropy loss**.

---

## 🧪 Results

The model achieves a validation accuracy of approximately **65%**. The project includes a comprehensive evaluation section with a classification report and a confusion matrix to visualize the model's performance on the test set.

---

## 🏃 How to Run the Project

This project is designed to be run as a Jupyter notebook, preferably in a Google Colab environment with a **GPU runtime** enabled for faster training.

1.  **Install Dependencies:** The notebook automatically installs the `opendatasets` library.
2.  **Download the Dataset:** You will need to provide your Kaggle username and API key to download the dataset. The notebook uses the `opendatasets` library to download the data from the specified URL.
3.  **Run the Cells:** Execute the cells in the notebook sequentially to preprocess the data, build and train the model, and evaluate its performance.
4.  **Real-time Analysis:** The notebook includes a section for real-time face detection and expression analysis, which runs a web server using **Flask** to handle image analysis requests.

---

## 🌐 Real-Time Analysis with Flask

The project includes a simple **Flask web server** to enable real-time analysis of facial expressions. The server exposes an `/analyze` endpoint that accepts a `POST` request with an image encoded in base64. The server then processes the image, detects faces, predicts the expression, and returns the results.
