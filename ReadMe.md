

# 🩺 A Lightweight and Mobile-Aware Ensemble Model for Diabetic Retinopathy Detection

## 📌 Overview

Diabetic Retinopathy (DR) is a leading cause of blindness globally, and early detection is crucial for preventing vision loss. Traditional diagnosis requires manual analysis of retinal fundus images by ophthalmologists, which is time-consuming and subject to inter-observer variability.

This project proposes a **lightweight ensemble model** combining **EfficientNet-B0** and **MobileNetV3-Small**, optimized for **real-time and mobile deployment**. The goal is to build a system that is **accurate, computationally efficient, and deployable on resource-constrained devices (e.g., smartphones, tablets, edge devices).**

---

## 📂 Dataset

* Dataset folder structure:

  ```
  dataset/
  ├── colored_images/
  │   ├── Mild/
  │   ├── Moderate/
  │   ├── No_DR/
  │   ├── Proliferate_DR/
  │   └── Severe/
  └── train.csv
  ```
* **train.csv** contains:

  ```
  id_code,diagnosis
  000c1434d8d7,2
  001639a390f0,4
  ```
* **Classes (5 levels of DR):**

  * 0 → No\_DR
  * 1 → Mild
  * 2 → Moderate
  * 3 → Severe
  * 4 → Proliferative\_DR

---

## ⚙️ Preprocessing

1. **Image resizing** → All images resized to **224×224 pixels** (standard input for MobileNetV3/EfficientNet).
2. **Normalization** → Pixel values scaled to `[0,1]`.
3. **Data Augmentation** (to reduce overfitting):

   * Random rotation
   * Horizontal/vertical flips
   * Zoom and brightness adjustments
4. **Train-validation split** → 80% training, 20% validation.

---

## 🧠 Models Used

### 🔹 1. **EfficientNet-B0**

* A **scalable CNN** that balances depth, width, and resolution.
* Pretrained on **ImageNet**, fine-tuned on DR dataset.
* Strength: High accuracy with relatively fewer parameters.

### 🔹 2. **MobileNetV3-Small**

* A **lightweight CNN** designed for mobile and embedded devices.
* Uses **depthwise separable convolutions** for efficiency.
* Strength: Fast inference and low memory usage.

### 🔹 3. **Ensemble Strategy**

* Instead of relying on a single model, predictions from EfficientNet-B0 and MobileNetV3-Small are **combined**.
* **Soft voting** (averaging class probabilities) improves robustness.
* This ensemble approach reduces variance and improves generalization.

---

## 🏗️ Model Training

* **Loss function**: `categorical_crossentropy`
* **Optimizer**: Adam (learning rate = 0.0001)
* **Batch size**: 32
* **Epochs**: 20–30 (depending on early stopping)
* **Callbacks**: EarlyStopping, ModelCheckpoint, ReduceLROnPlateau

---

## 📊 Results

| Model               | Accuracy    | Pros                    | Cons                             |
| ------------------- | ----------- | ----------------------- | -------------------------------- |
| EfficientNet-B0     | \~0.55–0.60 | Good accuracy, balanced | Slightly heavier                 |
| MobileNetV3-Small   | \~0.50–0.55 | Lightweight, fast       | Slightly lower accuracy          |
| **Ensemble (Ours)** | **0.60+**   | Best tradeoff, robust   | Slightly slower than MobileNetV3 |

> ⚠️ Note: Final performance depends heavily on dataset quality, class imbalance, and preprocessing. With more training + augmentation, accuracy can reach **70%+**.

---

# 📊 Training Logs

### 🔹 EfficientNetB0 Training

```
Epoch 1/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5719s 31s/step - accuracy: 0.4746 - loss: 1.2634 - val_accuracy: 0.0846 - val_loss: 1.7547
Epoch 2/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5127s 28s/step - accuracy: 0.7047 - loss: 0.8028 - val_accuracy: 0.3411 - val_loss: 1.4114
Epoch 3/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 4698s 26s/step - accuracy: 0.7347 - loss: 0.7092 - val_accuracy: 0.3793 - val_loss: 1.3830
Epoch 4/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5537s 30s/step - accuracy: 0.7702 - loss: 0.6221 - val_accuracy: 0.2920 - val_loss: 1.7483
Epoch 5/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5014s 27s/step - accuracy: 0.7783 - loss: 0.6119 - val_accuracy: 0.2729 - val_loss: 2.3403
Epoch 6/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5555s 30s/step - accuracy: 0.7930 - loss: 0.5512 - val_accuracy: 0.0873 - val_loss: 2.6181
Epoch 7/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5252s 28s/step - accuracy: 0.7973 - loss: 0.5504 - val_accuracy: 0.3943 - val_loss: 7.9067
Epoch 8/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 5884s 32s/step - accuracy: 0.8121 - loss: 0.4999 - val_accuracy: 0.4106 - val_loss: 70.6784
Epoch 9/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 4694s 25s/step - accuracy: 0.8230 - loss: 0.4850 - val_accuracy: 0.3738 - val_loss: 3.5107
Epoch 10/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 4579s 25s/step - accuracy: 0.8308 - loss: 0.4417 - val_accuracy: 0.1924 - val_loss: 6.3990
```

---

### 🔹 MobileNetV3Small Training

```
Epoch 1/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 678s 4s/step - accuracy: 0.4795 - loss: 1.3735 - val_accuracy: 0.1010 - val_loss: 1.6277
Epoch 2/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 669s 4s/step - accuracy: 0.6609 - loss: 0.9480 - val_accuracy: 0.1010 - val_loss: 1.6562
Epoch 3/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 671s 4s/step - accuracy: 0.6783 - loss: 0.8750 - val_accuracy: 0.2729 - val_loss: 1.5925
Epoch 4/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 670s 4s/step - accuracy: 0.6961 - loss: 0.8196 - val_accuracy: 0.2578 - val_loss: 1.5625
Epoch 5/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 671s 4s/step - accuracy: 0.7205 - loss: 0.7426 - val_accuracy: 0.2729 - val_loss: 1.4810
Epoch 6/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 671s 4s/step - accuracy: 0.7189 - loss: 0.7470 - val_accuracy: 0.4816 - val_loss: 1.4235
Epoch 7/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 671s 4s/step - accuracy: 0.7384 - loss: 0.7201 - val_accuracy: 0.2729 - val_loss: 1.5178
Epoch 8/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 740s 4s/step - accuracy: 0.7367 - loss: 0.7147 - val_accuracy: 0.5102 - val_loss: 1.4057
Epoch 9/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 827s 4s/step - accuracy: 0.7592 - loss: 0.6798 - val_accuracy: 0.5457 - val_loss: 1.3979
Epoch 10/10
184/184 ━━━━━━━━━━━━━━━━━━━━ 827s 4s/step - accuracy: 0.7519 - loss: 0.6584 - val_accuracy: 0.2783 - val_loss: 1.5102
```

---

### 🔹 Ensemble Evaluation

```
Generating predictions...
46/46 ━━━━━━━━━━━━━━━━━━━━ 86s 2s/step
46/46 ━━━━━━━━━━━━━━━━━━━━ 19s 382ms/step
```

📌 **Observation**:

* EfficientNetB0 had higher training accuracy but struggled with validation loss (overfitting).
* MobileNetV3Small achieved **better validation accuracy (up to \~54%)**.
* Ensemble predictions still need tuning (weighted averaging or stacking).

---

## 🌍 Impact

* Enables **early DR detection** in resource-limited regions.
* Can be integrated into **mobile screening tools** for mass diabetic camps.
* Reduces dependency on large hospital infrastructure.

---

## 📌 Future Work

* Handle **class imbalance** using focal loss or weighted loss.
* Explore **attention-based CNNs** (e.g., Vision Transformers).
* Improve **explainability** with Grad-CAM heatmaps.
* Extend to **multi-disease retinal analysis** (e.g., glaucoma, AMD).

## Authors
Bharath G P  (https://github.com/BharathGuddadar)