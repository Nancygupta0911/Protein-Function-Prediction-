# 🧬 Protein Function Prediction using Cross-Attention and Physicochemical Encoding

A deep learning project developed during my internship at **NIT Delhi** for predicting protein functions across Gene Ontology categories using physicochemical amino acid representations, convolutional neural networks, cross-attention mechanisms, and similarity-based protein annotation.

---

## 📌 Project Overview

Protein function prediction is a fundamental challenge in computational biology. While sequence-based methods capture evolutionary information, they often fail to fully exploit the physicochemical characteristics of amino acids.

In this project, protein sequences are encoded using biologically meaningful physicochemical descriptors obtained from the AAIndex database. These representations are processed through a CNN-based architecture enhanced with a Multi-Head Cross-Attention module to learn long-range dependencies and feature interactions.

The model is evaluated on the three major Gene Ontology branches:

- Molecular Function (MF)
- Biological Process (BP)
- Cellular Component (CC)

---

## ⚙️ Methodology

### Physicochemical Encoding

Each amino acid is represented using six AAIndex-derived properties:

- Hydrophobicity
- Alpha Helix Propensity
- Beta Sheet Propensity
- Flexibility
- Polarizability
- Alpha-CH Chemical Shift

These features transform raw protein sequences into biologically informative numerical representations.

### Deep Learning Architecture

The proposed architecture consists of:

- Multi-scale 1D CNN layers
- Feature concatenation
- Multi-Head Cross-Attention
- Residual Connections
- Layer Normalization
- Global Average Pooling
- Dense Classification Layers

The attention mechanism enables the model to capture complex relationships between protein sequence features beyond local convolutional patterns.

### Similarity-Based Annotation

To improve prediction quality, sequence similarity information is incorporated using:

- DIAMOND BLAST
- DiamondScore

### Hybrid Prediction Framework

A DeepGOPlus-inspired fusion strategy combines:

- Neural Network Predictions
- Similarity-Based Predictions

The fusion parameter is optimized to achieve the best predictive performance for each ontology.

---

## 📊 Evaluation Metrics

Model performance is assessed using standard protein function prediction metrics:

- Fmax
- Smin
- Area Under Precision-Recall Curve (AUPR)

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Biopython
- GOATOOLS
- DIAMOND BLAST
- Jupyter Notebook

---

## 📂 Repository Structure

```text
.
├── Protein_Function_Prediction_using_Cross_Attention_and_Physicochemical_Encoding.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 Key Contributions

- Implemented physicochemical protein sequence encoding using AAIndex properties.
- Designed a CNN + Multi-Head Cross-Attention architecture for protein function prediction.
- Integrated DIAMOND-based similarity search and DiamondScore prediction.
- Developed a hybrid DeepGOPlus-style prediction framework.
- Evaluated performance across MF, BP, and CC Gene Ontology categories.

---

## 👩‍💻 Author

**Nancy Gupta**  
B.Tech – Artificial Intelligence & Machine Learning

Developed during Internship at **NIT Delhi**

📧 nancygupta0911@gmail.com

---

## ⭐ Acknowledgements

This project was inspired by DeepGOPlus-based protein function prediction methodologies and explores the integration of physicochemical encoding with attention-based deep learning architectures.
