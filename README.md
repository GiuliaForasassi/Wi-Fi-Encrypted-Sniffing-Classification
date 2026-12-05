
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

Unlike projects based on publicly available datasets, this project involved the creation of a **custom network traffic dataset** through wireless packet capturing using Wireshark.

### Packet Sniffing

Network traffic was captured using **Wireshark**, an open-source network protocol analyzer, to collect encrypted Wi-Fi frames for subsequent traffic analysis and classification.

### Monitor Mode

The wireless network interface was configured in **monitor mode** on a Linux operating system, allowing the acquisition of wireless frames without requiring an association with the access point.

### Traffic Acquisition Pipeline

<p align="center">
  <img src="./assets/traffic_acquisition.png" width="600" alt="Wireless traffic acquisition pipeline" />
  <br />
  <em>Wireless traffic acquisition pipeline</em>
</p>

Each traffic recording was stored in **PCAPNG format**, with a capture duration ranging from **50 seconds to 2 minutes**.

---


