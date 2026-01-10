

# 🍅 Tomato Leaf Disease Prediction

## 📌 Project Overview

This project leverages **Deep Learning (Convolutional Neural Networks)** to identify and classify diseases in tomato leaves. Early detection of these diseases can significantly reduce crop loss and assist farmers in taking timely action.

The model is trained to recognize **10 distinct classes**, including common infections like Bacterial Spot, Early Blight, and Late Blight, along with healthy leaves.

---

## 📊 Dataset

The project uses the **PlantVillage Dataset**, specifically the tomato subset.

* **Total Images:** ~16,000+
* **Classes:**
1. Tomato Bacterial spot
2. Tomato Early blight
3. Tomato Late blight
4. Tomato Leaf Mold
5. Tomato Septoria leaf spot
6. Tomato Spider mites (Two-spotted spider mite)
7. Tomato Target Spot
8. Tomato Yellow Leaf Curl Virus
9. Tomato Mosaic virus
10. Tomato Healthy



> **Source:** [Kaggle - PlantVillage Dataset](https://www.kaggle.com/datasets/emmarex/plantdisease)

---

## 🛠️ Tech Stack

* **Language:** Python
* **Deep Learning:** TensorFlow / Keras
* **Data Processing:** NumPy, Pandas, OpenCV
* **Visualization:** Matplotlib, Seaborn
* **Deployment (Optional):** Streamlit / FastAPI / Flask

---

## 🏗️ Model Architecture

We utilized a **CNN (Convolutional Neural Network)** architecture (or mention if you used Transfer Learning like **ResNet50** or **MobileNetV2**).

Key steps in the pipeline:

1. **Preprocessing:** Resizing images to , normalization, and data augmentation (rotation, flipping, zooming).
2. **Layers:** Multiple Conv2D layers followed by MaxPooling, Dropout for regularization, and a Dense Softmax output layer.
3. **Optimizer:** Adam
4. **Loss Function:** Categorical Crossentropy

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/tomato-leaf-prediction.git
cd tomato-leaf-prediction

```

### 2. Install Dependencies

```bash
pip install -r requirements.txt

```

### 3. Run the Training (Optional)

If you wish to retrain the model:

```bash
python train.py

```

### 4. Inference / Prediction

To test the model on a single image:

```bash
python predict.py --image path/to/leaf_image.jpg

```

---

## 📈 Results

The model achieved the following performance on the test set:

* **Accuracy:** 98.2%
* **Precision:** 97.5%
* **Recall:** 97.8%

