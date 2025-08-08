
📧 Spam Detection with TF-IDF and SVM

📌 Overview
    This project builds a spam email/SMS classifier using:

    TF-IDF Vectorization for text feature extraction

    Support Vector Machine (SVM) for classification

    Visualizations for insights into the dataset and results

    It processes a dataset of messages, cleans the text, trains a model, and evaluates performance using accuracy, classification report, confusion matrix, and PCA-based visualization.


🚀 Features
    Load and preprocess a spam dataset (spam.csv)

    Remove numbers, punctuation, and convert text to lowercase

    Transform text into numerical features using TF-IDF

    Train an SVM classifier

    Evaluate with accuracy, precision, recall, and F1-score


Visualize:

    Confusion matrix heatmap

    PCA scatter plot of TF-IDF features
  

📈 Model Performance
    Accuracy: ~97-99% (depends on dataset split)

    Strong precision and recall for both spam and ham categories.


📂 Dataset
    The project uses the SMS Spam Collection dataset.

Columns used:

    label — Message type (ham = not spam, spam = spam)

    message — The message content
