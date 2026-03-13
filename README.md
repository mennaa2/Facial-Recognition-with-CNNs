# Final Report – Facial Recognition with CNNs

## Model Architecture
We implemented a Convolutional Neural Network (CNN) to classify faces using the Labeled Faces in the Wild (LFW) dataset.

- **Layers:** 3 convolutional layers + BatchNorm + ReLU + MaxPooling  
- **Global Average Pooling** before the final classification layer  
- **Dropout:** 0.4 to reduce overfitting  

---

## Experiments
- Tested different **learning rates, dropout rates, and optimizers**  
- Best validation performance achieved with:  
  **Adam optimizer, learning rate = 0.001**

---

## Visualization Insights
- **First layer filters:** capture edges and contours  
- **Feature maps:** show how the network focuses on different facial regions for different identities  

---

## Challenges in Facial Recognition
- Pose variation (different head angles)  
- Lighting changes  
- Occlusions (glasses, hair)  
- **Data augmentation** helps the model generalize better  

---

## Final Performance
- Trained for **20 epochs**  
- **Final Test Accuracy:** XX  

---

## Possible Improvements
- Use deeper CNN architectures  
- Increase dataset size  
- Apply transfer learning with pretrained models  
- Improve preprocessing and face alignment
