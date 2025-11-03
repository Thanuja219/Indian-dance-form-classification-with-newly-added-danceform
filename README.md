# 💃 Indian Dance Form Classification using Deep Learning

This project focuses on the **automatic classification of Indian classical and folk dance forms** using deep learning.  
It introduces a **newly created dataset for the Purulia Chhau dance form**, expanding the diversity and cultural richness of existing Indian dance datasets.

---

## 📘 Overview

India has a vast heritage of classical and folk dances such as **Bharatanatyam, Kathak, Odissi, Manipuri, Kathakali, Kuchipudi**, and **Mohiniyattam** — each with distinct postures, attire, and expressions.  
To improve cultural inclusion and recognition, this project adds a **newly curated dataset for the Purulia Chhau dance form**, a vibrant martial folk dance originating from **West Bengal, India**.

Using **Convolutional Neural Networks (CNNs)** and **Transfer Learning** (VGG16, ResNet50), the model classifies images of dancers into their respective dance categories with high accuracy.

---

## 🩰 Newly Added Dance Form: Purulia Chhau

- **Dance Form:** Purulia Chhau  
- **Origin:** Purulia District, West Bengal  
- **Characteristics:** Martial art elements, dramatic masks, and dynamic body movements.  
- **Dataset:** Custom collected and labeled dataset named `purulia_chhau`  
  - Contains high-quality images curated manually.  
  - Ensures balanced representation with other dance classes.

---

## 🧩 Dataset Details

The dataset consists of **9 Indian dance forms**, including the newly added **Purulia Chhau** category.  
Each class folder contains images representing unique postures, attire, and movements for that dance form.

| Class Label | Dance Form | Number of Samples |
|--------------|-------------|------------------:|
| 0 | Bharatanatyam | 73 |
| 1 | Kathak | 76 |
| 2 | Kathakali | 74 |
| 3 | Kuchipudi | 76 |
| 4 | Manipuri | 84 |
| 5 | Mohiniyattam | 70 |
| 6 | Odissi | 71 |
| 7 | Sattriya | 75 |
| 8 | **Purulia Chhau (New)** | **53** |

📁 **Total samples:** 652  
📸 **Image resolution:** 224×224 pixels (resized)  
🧾 **Format:** `.jpg` / `.png`


