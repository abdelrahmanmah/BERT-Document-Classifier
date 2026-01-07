# 📄 BERT Document Classifier

![Project Banner](banner.png)

> **Automated text classification using the power of 🤗 Transformers and PyTorch.**

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Hugging%20Face-yellow?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

## 📌 Overview

This project implements a robust Document Classification pipeline using the `bert-base-uncased` model. It is designed to categorize news articles into one of 5 distinct topics:

*   🏛️ **Politics**
*   ⚽ **Sport**
*   💻 **Technology**
*   🎬 **Entertainment**
*   💼 **Business**

By leveraging transfer learning with BERT, we achieve high accuracy even with moderate dataset sizes! 🚀

## ✨ Key Features

*   **State-of-the-Art NLP**: Utilizes pre-trained BERT embeddings for deep contextual understanding.
*   **End-to-End Pipeline**: Includes data preprocessing, tokenization, training, and evaluation.
*   **Visualizations**: Word clouds and class distribution plots for easy EDA (Exploratory Data Analysis).
*   **Easy Inference**: Simple function to classify any raw text string.

---

## 🛠️ Architecture

The model architecture consists of the standard BERT Encoder stacked with a custom Classification Head.

| Component | Description |
| :--- | :--- |
| **Tokenizer** | Converts text into Tokens, Input IDs and Attention Masks. |
| **BERT Stack** | 12-layer Transformer encoder that extracts rich features. |
| **Classifier** | Dense linear layer mapping 768 features to 5 class probabilities. |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed. You can check with `python --version`.  
It is recommended to use a GPU for faster training! 🏎️

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/bert-doc-classification.git
    cd bert-doc-classification
    ```

2.  **Install Dependencies:**
    ```bash
    pip install torch transformers pandas numpy seaborn matplotlib scikit-learn wordcloud
    ```

### 📂 Project Structure

```
├── 📄 document-classification-using-bert.ipynb  # Main Notebook
├── 🖼️ bert_architecture.png                     # Architecture Diagram
├── 🖼️ bert_tokenization.png                     # Tokenization Diagram
└── 🖼️ banner.png                                # Project Banner
```

---

## 🏃 Usage

### 1. Training the Model
Open the Jupyter Notebook `document-classification-using-bert.ipynb` and run all cells. This will:
1.  Load and clean the dataset.
2.  Fine-tune the BERT model.
3.  Evaluate performance on the test set.

### 2. Making Predictions
Use the helper function provided in the notebook to classify new text:

```python
text = "The prime minister announced new economic reforms today."
prediction = predict_class(text, model, tokenizer)
print(f"Predicted Class: {prediction}")
# Output: Politics
```

---

## 📊 Performance

We track metrics like **Accuracy** and **F1-Score** to ensure the model performs well across all categories, handling any class imbalances effectively.

---

## 🤝 Contribution

Contributions are always welcome! If you have ideas for improvements, feel free to fork the repo and submit a pull request. 🛠️

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📞 Contact

Made with ❤️ by Abdelrhman Mahmoud  
📧 Email: abdelrahmanmahmoudahmed29@gmail.com

---

*Note: This project is for educational purposes.*
