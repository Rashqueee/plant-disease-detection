# Plant Disease Detection — CNN-Based Leaf Disease Classification

![Cover](cover.png)

**Plant Disease Detection** is a Deep Learning-based web application that classifies plant leaf diseases using a Convolutional Neural Network (CNN) built with TensorFlow. The project provides an end-to-end pipeline—from model training and evaluation in Jupyter Notebooks to real-time inference through a Streamlit web application.

The model is trained on a multi-class plant disease dataset and can predict various plant diseases across different crop types.


## 📋 Project Overview

The project pipeline consists of four main stages:

1. **Data Preparation**: Organizing plant leaf images into structured train, validation, and test directories.
2. **Model Training**: Building and training a CNN architecture using TensorFlow/Keras.
3. **Model Evaluation**: Evaluating model performance and saving training history.
4. **Application Layer**: Deploying the trained model into a Streamlit-based web app for real-time disease prediction.


## 📂 Project Structure

* **`dataset/`**: Contains the plant disease dataset.
  * `train/`: Training images.
  * `valid/`: Validation images.
  * `test/`: Testing images.

* **`models/`**: Saved trained models.
  * `plant_disease_model.keras`: Final trained CNN model used for inference.

* **`history/`**: Stores training history.
  * `training_history.json`: Saved training metrics (accuracy, loss, etc.).

* **`notebooks/`**: Jupyter Notebooks for experimentation and development.
  * `training.ipynb`: Model training pipeline.
  * `testing.ipynb`: Model evaluation and testing.

* **`app.py`**: Streamlit web application entry point.
* **`requirements.txt`**: List of Python dependencies required to run the project.
* **`README.md`**: Project documentation.


## 🛠️ Tech Stack

* **Python**: Core programming language.
* **TensorFlow / Keras**: Deep learning framework for building CNN models.
* **NumPy**: Numerical computation.
* **Matplotlib**: Training visualization.
* **Streamlit**: Interactive web application framework.
* **Jupyter Notebook**: Model experimentation and development environment.


## 📦 Dataset

This project uses the **New Plant Diseases Dataset** from Kaggle:

🔗 https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

### 📥 How to Download and Prepare the Dataset

1. Visit the Kaggle link above.
2. Download the dataset manually.
3. Extract the downloaded ZIP file.
4. Inside the extracted folder, you will find train, test, and valid folder.
5. Move these three folders into the project's `dataset/` directory so that the structure becomes:

    ```
    plant-disease-detection
    ├─ dataset/
    │  ├─ train/
    │  ├─ test/
    │  └─ valid/
    ```

    Make sure the directory structure is correct before running the training notebook.


## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/username/plant-disease-detection.git
cd plant-disease-detection
````

### 2. Install Dependencies

It is recommended to use a virtual environment.

```bash
pip install -r requirement.txt
```

Make sure you have TensorFlow installed with the appropriate version (CPU or GPU depending on your system).


## 🧠 Model Training

To train the CNN model, open:

```
notebooks/training.ipynb
```

After training:

* The trained model will be saved to `models/plant_disease_model.keras`
* Training history will be saved to `history/training_history.json`

You can evaluate or test the model using:

```
notebooks/testing.ipynb
```


## 🌐 Running the Web Application

Once the model is trained and saved, run the Streamlit app:

```bash
streamlit run app.py
```

The application will be available at:

```
http://localhost:8501
```

### 🖼️ How It Works

1. Upload a plant leaf image (JPG, JPEG, or PNG).
2. Click **Predict Disease**.
3. The model processes the image (resized to 128x128).
4. The predicted disease class will be displayed.


## 📊 Features

* **Multi-Class Classification**: Supports multiple plant species and disease types.
* **CNN Architecture**: Deep learning-based image classification.
* **Model Persistence**: Saved `.keras` model for reuse without retraining.
* **Training History Logging**: Accuracy and loss tracking stored in JSON format.
* **Interactive UI**: Simple and responsive Streamlit interface.
* **End-to-End Pipeline**: From dataset preparation to deployment.


## 🤝 Contributing

Contributions are welcome! If you have ideas for improving model accuracy, optimizing CNN architecture, adding explainability (e.g., Grad-CAM), or enhancing the UI, feel free to open an issue or submit a pull request.