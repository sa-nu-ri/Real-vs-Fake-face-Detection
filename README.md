
# Real vs Fake Face Detection using EfficientNet-B7 (Transfer Learning Approach)

This is a Deep Learning/ Neural Network-based project implemented in January 2023.

Developed a deep learning model to classify real and fake human face images using transfer learning with EfficientNet-B7. The project compared three approaches (CNN, VGG16, and EfficientNet-B7) to evaluate performance on the same dataset.

**Dataset:** Real vs Fake Face Dataset (Kaggle, 2041 images, 600×600 pixels, nearly balanced).

**Tech Stack:** Python, TensorFlow, Keras, NumPy, OpenCV, Scikit-learn, Pandas, Matplotlib.

**Techniques:** Transfer learning with pre-trained ImageNet weights, Dense + Dropout layers, ReLU and Sigmoid activations, Early Stopping, Adam optimizer, Binary Cross Entropy loss.

**Performance:**
Trained for 40 epochs, achieving a test accuracy of 55.73% and test loss of 0.687. Among all models tested, EfficientNet-B7 performed best, demonstrating optimal balance between model complexity and data quality.
