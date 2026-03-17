1. Project Title
Facemask Detecting System using CNN

2. Overview / Description
This project addresses the critical need for automated health safety monitoring by detecting the presence of face masks in images. Using a custom-built Convolutional Neural Network (CNN), the system classifies images into two categories: "with_mask" and "without_mask". This solution is vital for public health safety in high-traffic areas. The final model achieved a robust **95% accuracy** on the test dataset.

3. Features / Contributions 
Custom CNN Architecture: A multi-layered convolutional approach optimized for facial feature extraction.
Automated Preprocessing Pipeline: Integrated image resizing, BGR-to-RGB conversion, and pixel normalization (0-1).
Rigorous Evaluation: Detailed performance analysis using Confusion Matrices and Classification Reports.
Modular Structure: Separated notebooks, models, and results for professional-grade maintainability.

4. Project Structure
Facemask-Detecting-CNN-Project/
├── data/                    # Dataset instructions and raw images
├── models/                  # Trained model (facemask_detector_v1.keras)
├── notebooks/               # Experimentation and training notebooks
├── results/                 # Metrics, graphs, and confusion matrix
├── requirements.txt         # Dependency list
├── LICENSE                  # Project license
└── README.md                # Project documentation

5. Dataset
Source: Facemask Detection Dataset (Kaggle)
Size: ~7,500 images categorized into "with_mask" and "without_mask"
Preprocessing: Images resized to 128x128 and normalized to a 0–1 range

6. Model Architecture
The model utilizes a custom Sequential CNN architecture.
Layers: 3 Convolutional blocks with ReLU activation and Max Pooling
Optimizer: Ada.
Loss Function: Binary Crossentropy

7. Installation
Clone the repository
Install dependencies using requirements.txt

8. Training the Model
Epochs: 5
Hardware: CPU (GPU optional)

9. Results
The model achieved high performance across all key metrics.
Accuracy: 96%.
Precision: 0.96 (with_mask), 0.95 (without_mask)
Recall: 0.95 (with_mask), 0.96 (without_mask)
Training graphs and the Confusion Matrix are located in the /results folder

10. Experiments
Architectures: Evaluated shallow vs. deep CNNs; 3-layer depth provided optimal feature extraction.
Hyperparameters: Tuned dropout (0.5) and learning rate (0.001) for stable convergence.
Augmentation: Tested rotations and flips to improve real-world generalization.

11. Future Work
Implement Data Augmentation for increased robustness.
Integrate real-time face detection using Haar Cascades.
Deploy as a web application or mobile tool.

12. License
This project is licensed under the MIT License.