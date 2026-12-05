
<!-- HEADER -->

<p align="center">
  <img src="./assets/Wi-Fi Encrypted Traffic Classification.png" width="100%" alt="Wi-Fi Encrypted Traffic Classification Header" />
</p>

<h1 align="center">Wi-Fi Encrypted Traffic Classification</h1>

<p align="center">
  <i>Wireless Internet · Politecnico di Milano</i>
</p>

<!-- TECHNOLOGIES -->

<p align="center">
  <img src="https://img.shields.io/badge/Python-443568?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-443568?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/Wireshark-443568?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/PyShark-443568?style=for-the-badge&logo=python&logoColor=white" alt="PyShark" />
  <img src="https://img.shields.io/badge/Linux-443568?style=for-the-badge&logo=linux&logoColor=white" alt="Linux" />
</p>

<!-- KEY METRICS -->

<table align="center">
  <tr>
    <td align="center"><h2>80</h2>Traffic Samples</td>
    <td align="center"><h2>4</h2>Traffic Classes</td>
    <td align="center"><h2>92.50%</h2>Best LOOCV Accuracy</td>
  </tr>
</table>

---

## 📝 Abstract

This project investigates **supervised machine learning techniques for encrypted Wi-Fi traffic classification**.

The goal is to identify different types of network applications using statistical packet-level features, without decrypting packet payloads.

The project covers four main stages:

- **Data Collection** — wireless traffic acquisition using Wireshark in monitor mode.
- **Feature Extraction** — extraction of statistical and temporal features from captured network traffic using PyShark.
- **Traffic Classification** — comparative evaluation of Decision Tree, Random Forest, Gradient Boosting and Multilayer Perceptron classifiers.
- **Performance Evaluation** — Leave-One-Out Cross-Validation, t-SNE visualization and confusion matrix analysis.

The best-performing model, a **Multilayer Perceptron (MLP)**, achieved a classification accuracy of **92.50%**.

---

## 📡 Data Collection

A **custom network traffic dataset** was created by capturing encrypted Wi-Fi traffic using Wireshark on a Linux operating system.

### Packet Sniffing

Network traffic was captured using **Wireshark**, an open-source network protocol analyzer, to collect encrypted Wi-Fi frames for subsequent traffic analysis and classification.

### Monitor Mode

The wireless network interface was configured in **monitor mode** on a Linux operating system, allowing the acquisition of wireless frames without requiring an association with the access point.

### Traffic Acquisition Pipeline

<p align="center">
  <img src="./assets/ta_pipeline.png" width="600" alt="Wireless traffic acquisition pipeline" />
  <br />
</p>

Each traffic recording was stored in **PCAPNG format**, with a capture duration ranging from **50 seconds to 2 minutes**.

---

## 📂 Dataset & Features

The custom dataset consists of **80 network traffic recordings**, evenly distributed across four application categories. Each recording contains encrypted Wi-Fi packets stored in PCAPNG format.

<table width="100%">
  <tr>
    <td width="35%">
      <table>
        <tr><th>Property</th><th>Value</th></tr>
        <tr><td>Traffic samples</td><td>80</td></tr>
        <tr><td>Number of classes</td><td>4</td></tr>
        <tr><td>Samples per class</td><td>20</td></tr>
        <tr><td>Extracted features</td><td>12</td></tr>
        <tr><td>File format</td><td>PCAPNG</td></tr>
        <tr><td>Capture duration</td><td>50–120 s</td></tr>
      </table>
    </td>
    <td align="center" width="65%">
      <img src="./assets/dataset_categories.png" width="500" alt="Network traffic categories" />
      <br />
      <em>Traffic categories and sample distribution</em>
    </td>
  </tr>
</table>

The dataset is **fully balanced**, with 20 samples per class.

### Feature Extraction

A total of **12 statistical and temporal features** were extracted from the captured network traffic using **PyShark**, without requiring access to decrypted packet payloads.

<p align="center">
  <img src="./assets/feature_extraction.png" width="650" alt="Network traffic feature extraction" />
  <br />
  <em>Statistical and temporal feature extraction</em>
</p>

#### Directional Features

The following features were computed separately for upload and download traffic, resulting in **8 directional features**.

| Feature | Upload | Download |
| :--- | :---: | :---: |
| Total packet length | ✓ | ✓ |
| Average inter-arrival time | ✓ | ✓ |
| Maximum inter-arrival time | ✓ | ✓ |
| Minimum inter-arrival time | ✓ | ✓ |

#### Flow-Level Features

Four additional features were extracted from the overall network flow.

| Feature | Description |
| :--- | :--- |
| Flow duration | Time between the first and last packet |
| Data packets (%) | Proportion of data packets |
| Control packets (%) | Proportion of control packets |
| Management packets (%) | Proportion of management packets |

---

## 🧠 Methodology

Four **supervised machine learning algorithms** were evaluated to classify encrypted Wi-Fi traffic based on the 12 extracted statistical and temporal features.

<p align="center">
  <img src="./assets/ml_classifiers.png" width="650" alt="Machine learning classifiers" />
  <br />
  <em>Overview of the supervised machine learning algorithms</em>
</p>

### 1. Decision Tree

A tree-based classifier that learns hierarchical decision rules from the extracted traffic features.

### 2. Random Forest

An ensemble of decision trees that combines multiple predictions to improve robustness and generalization.

### 3. Gradient Boosting

An ensemble learning technique that sequentially trains weak learners to minimize classification errors.

### 4. Multilayer Perceptron (MLP)

A feedforward neural network capable of learning nonlinear relationships between network traffic features and application categories.

### Classification Pipeline

Each classifier was independently trained and evaluated using the extracted feature vectors to predict one of the four traffic categories, without requiring packet payload decryption.

<p align="center">
  <img src="./assets/classification_pipeline.png" width="700" alt="Traffic classification pipeline" />
  <br />
  <em>Supervised machine learning pipeline for encrypted traffic classification</em>
</p>

---

## ⚙️ Evaluation Strategy

Due to the limited size of the dataset, **Leave-One-Out Cross-Validation (LOOCV)** was adopted to evaluate the performance of the four classifiers.

At each iteration, one sample is used for testing, while the remaining 79 samples are used for training. This process is repeated until every sample has been used exactly once as a test instance.

<table align="center">
  <tr>
    <td align="center"><h2>80</h2>Iterations</td>
    <td align="center"><h2>79</h2>Training Samples</td>
    <td align="center"><h2>1</h2>Test Sample</td>
  </tr>
</table>

<p align="center">
  <img src="./assets/cross_validation.png" width="650" alt="Leave-One-Out Cross-Validation" />
  <br />
  <em>Leave-One-Out Cross-Validation with 80 samples</em>
</p>

### Evaluation Metric

Classification performance was measured using **accuracy**, computed as the average of the individual predictions across all 80 iterations.

$$
\text{Accuracy} = \frac{1}{N}\sum_{i=1}^{N}\mathbb{1}(\hat{y}_i=y_i)
$$

Where:

- $N = 80$ is the total number of samples.
- $y_i$ is the true class label.
- $\hat{y}_i$ is the predicted class label.
- $\mathbb{1}$ is the indicator function, equal to 1 for a correct prediction and 0 otherwise.

---

## 📊 Experimental Results

### Dataset Visualization

To investigate the separability of the four traffic categories, **t-distributed Stochastic Neighbor Embedding (t-SNE)** was applied to project the 12-dimensional feature vectors into a two-dimensional space.

<p align="center">
  <img src="./assets/tsne_visualization.png" width="600" alt="t-SNE visualization of the network traffic dataset" />
  <br />
  <em>Two-dimensional t-SNE projection of the network traffic dataset</em>
</p>

The visualization shows that **Video and Video Calls** are more easily distinguishable, while **Email and Web Browsing** exhibit greater overlap, making their classification more challenging.

### Model Performance Comparison

The four supervised machine learning classifiers were evaluated using Leave-One-Out Cross-Validation to compare their classification performance.

<table width="100%">
  <tr>
    <td width="40%">
      <table>
        <tr><th>Model</th><th>Accuracy</th></tr>
        <tr><td>Decision Tree</td><td>85.00%</td></tr>
        <tr><td>Random Forest</td><td>88.80%</td></tr>
        <tr><td>Gradient Boosting</td><td>87.50%</td></tr>
        <tr><td><strong>Multilayer Perceptron</strong></td><td><strong>92.50%</strong></td></tr>
      </table>
    </td>
    <td align="center" width="60%">
      <img src="./assets/Confronto delle prestazioni dei modelli.png" width="500" alt="Model accuracy comparison" />
      <br />
      <em>LOOCV accuracy comparison</em>
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><h2>92.50%</h2>Best Accuracy</td>
    <td align="center"><h2>+7.5 pp</h2>vs. Decision Tree</td>
    <td align="center"><h2>74/80</h2>Correct Predictions</td>
  </tr>
</table>

The **Multilayer Perceptron (MLP)** achieved the highest classification accuracy of **92.50%**, outperforming all the other evaluated classifiers.

### Confusion Matrix Analysis

To further investigate the classification performance of the best-performing model, a **confusion matrix** was generated for the Multilayer Perceptron.

<p align="center">
  <img src="./assets/confusion_matrix.png" width="600" alt="MLP confusion matrix" />
  <br />
  <em>Confusion matrix of the MLP classifier</em>
</p>

#### Key Findings

- **Video and Video Calls** are more easily distinguishable.
- **Email and Web Browsing** are the most frequently confused traffic categories.
- The classification results are consistent with the patterns observed in the t-SNE visualization.

---

## 🎯 Conclusions

This project demonstrates the potential of **supervised machine learning for encrypted Wi-Fi traffic classification**, relying exclusively on statistical and temporal network traffic features without requiring packet payload decryption.

### Key Achievements

- Creation of a **custom, balanced network traffic dataset**.
- Extraction of **12 statistical and temporal features** from encrypted Wi-Fi traffic.
- Comparative evaluation of **four supervised machine learning classifiers**.
- Achievement of **92.50% classification accuracy** using a Multilayer Perceptron.

### Limitations & Future Work

Despite the promising results, the relatively small dataset limits the assessment of model generalization. Future work could focus on collecting larger and more diverse datasets, extending the number of traffic categories, and investigating additional classification techniques.

---

## 📁 Repository Structure

- 📂 [assets/](./assets/) — Figures and visual resources.
- 🐍 [extract_data.py](./extract_data.py) — Script for network traffic feature extraction and preprocessing.
- 🐍 [experiments.py](./experiments.py) — Machine learning experiments and model evaluation.
- 🐍 [utils.py](./utils.py) — Utility functions for data processing and analysis.
- 📄 [Report_Giulia_Forasassi.pdf](./Report_Giulia_Forasassi.pdf) — Technical project report.
- 📄 [Towards_the_Deployment_of_Machine_Learning_for_Encrypted_Traffic_Classification.pdf](./Towards_the_Deployment_of_Machine_Learning_for_Encrypted_Traffic_Classification.pdf) — Reference paper related to encrypted traffic classification.
- 📝 [README.md](./README.md) — Project documentation.

---

## 📄 Project Report

For a detailed description of the data collection process, feature extraction methodology, machine learning algorithms and experimental results, please refer to the complete project report.

<p align="center">
  <a href="./Report_Giulia_Forasassi.pdf">
    <img src="https://img.shields.io/badge/Read_Project_Report-443568?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Project Report" />
  </a>
</p>

---

## 👩🏻‍💻 Author

<div align="center">

**Giulia Forasassi**

*Computer Science and Engineering — Politecnico di Milano*

<a href="https://github.com/GiuliaForasassi">
  <img src="https://img.shields.io/badge/GitHub-443568?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="https://www.linkedin.com/in/giulia-forasassi/">
  <img src="https://img.shields.io/badge/LinkedIn-443568?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:giulis13@hotmail.it">
  <img src="https://img.shields.io/badge/Email-443568?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

</div>


