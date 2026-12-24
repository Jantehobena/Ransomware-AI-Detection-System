
# 🛡️ Ransomware AI Detection System

![GitHub stars](https://img.shields.io/github/stars/Jantehobena/Ransomware-AI-Detection-System?style=social)
![GitHub forks](https://img.shields.io/github/forks/Jantehobena/Ransomware-AI-Detection-System?style=social)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Status](https://img.shields.io/badge/Status-Active%20Development-orange)
![Purpose](https://img.shields.io/badge/Purpose-Defensive%20Cybersecurity-green)

## 📖 Overview

Ransomware AI Detection System is a publicly available cybersecurity research project designed to explore machine learning-based ransomware detection and malware classification.

The system analyzes Windows Portable Executable (PE) files using static analysis techniques, including entropy calculation, executable headers, section characteristics, and file fingerprinting.

It also incorporates manual sample labeling and feedback-driven model retraining to support continuous improvement of the detection model.

The project aims to make AI-powered defensive cybersecurity tools more accessible to students, independent researchers, developers, and security enthusiasts.

## 🎯 Project Objectives

- Explore machine learning applications in defensive cybersecurity.
- Make malware analysis more accessible and transparent.
- Identify potentially malicious Windows executable files.
- Support feedback-driven improvements to detection models.
- Provide an educational resource for cybersecurity and AI research.
- Encourage community collaboration and open-source development.

## 🚀 Key Features

| Feature | Description |
|---------|-------------|
| Static File Analysis | Examines Windows executable file characteristics. |
| AI Classification | Classifies files as Benign, Malware, or Ransomware. |
| Entropy Analysis | Extracts entropy-related features for classification. |
| Folder Scanning | Supports interactive scanning of `.exe` files. |
| Manual Labeling | Allows users to provide labels for unclassified samples. |
| Duplicate Prevention | Helps prevent duplicate entries in labeling records. |
| File Fingerprinting | Generates MD5 and SHA-1 file identifiers. |
| Model Retraining | Incorporates newly labeled samples into model training. |
| Scan Reporting | Generates text-based scan reports. |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Windows Executable Files] --> B[Static File Analysis]
    B --> C[Feature Extraction]
    C --> D[Machine Learning Model]
    D --> E[Benign]
    D --> F[Malware]
    D --> G[Ransomware]
    D --> H[Manual Review When Required]
    H --> I[Validated Label Dataset]
    I --> J[Model Retraining]
    J --> D
    E --> K[Scan Report]
    F --> K
    G --> K
```

## 📂 Repository Structure

```text
Ransomware-AI-Detection-System/
├── model/
│   └── rf_model.pkl
├── utils/
├── Final_Dataset_without_duplicate.csv
├── manual_labels.csv
├── scanner.ipynb
├── train_model.ipynb
├── scan_report.txt
├── README.md
├── LICENSE
└── .gitignore
```

## ⚙️ Getting Started

### Prerequisites

- Python 3.8 or later
- Git
- Jupyter Notebook
- Required Python dependencies used by the notebooks

### 1. Clone the repository

```bash
git clone https://github.com/Jantehobena/Ransomware-AI-Detection-System.git
```

### 2. Navigate to the project directory

```bash
cd Ransomware-AI-Detection-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 4. Install Jupyter Notebook

```bash
python -m pip install notebook
```

Review the notebook imports and install any additional required dependencies before running the project.

### 5. Launch the scanner

```bash
jupyter notebook scanner.ipynb
```

Run the notebook cells in order using `Shift + Enter`.

Follow the interactive instructions to select a folder and analyze supported executable files.

## 🧪 Manual Labeling

When automatic feature extraction or classification cannot be completed, the scanner may request manual input.

Example:

```text
Enter Class (Benign/Malware): Malware
Enter Category (Benign/Ransomware/Malware): Ransomware
Enter Family Name: Unknown
```

Manual labels should only be assigned using reliable evidence from authorized security analysis.

Label records are stored in `manual_labels.csv` and may be incorporated into future model training.

Unverified labels should not be treated as ground truth.

## 📈 Model Training

The training workflow is available in:

```bash
jupyter notebook train_model.ipynb
```

The existing feedback workflow is designed to support retraining when at least 10 new samples have been labeled.

Model updates should be evaluated before deployment to avoid introducing inaccurate classifications or degraded performance.

### Planned Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- False-positive rate
- False-negative rate

Verified benchmark results will be documented as the evaluation framework develops.

## 🌍 Project Reach and Impact

This project is intended to address the accessibility gap between proprietary cybersecurity solutions and transparent, customizable machine learning research tools.

Potential beneficiaries include:

- Cybersecurity students and educators.
- Independent security researchers.
- Machine learning developers.
- Open-source security enthusiasts.
- Developers exploring defensive file analysis.

The repository is currently in an early stage of development. Community adoption, reproducible evaluation, and contributor participation remain important development priorities.

## 🗺️ Development Roadmap

- [x] Initial machine learning detection workflow
- [x] Static executable feature extraction
- [x] File fingerprinting
- [x] Interactive manual labeling
- [x] Feedback-driven retraining workflow
- [ ] Reproducible model evaluation
- [ ] Automated unit and integration testing
- [ ] Complete dependency documentation
- [ ] Modular Python command-line interface
- [ ] Improved error handling
- [ ] SHA-256 fingerprinting
- [ ] Continuous integration workflows
- [ ] Dataset provenance documentation
- [ ] Contributor onboarding documentation
- [ ] Stable versioned releases

## 🤝 Contributing

Community contributions are welcome.

Contributors can help with:

- Bug fixes and code quality improvements.
- Documentation and installation instructions.
- Automated testing.
- Machine learning evaluation.
- Defensive feature extraction.
- Dependency maintenance.
- Responsible cybersecurity research.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit your changes with a descriptive message.
5. Submit a pull request explaining your improvements.

For significant changes, please open an issue first.

## 🔐 Security and Responsible Use

This project is intended exclusively for defensive cybersecurity, authorized research, and educational purposes.

- Only analyze files you are authorized to inspect.
- Do not execute suspicious files.
- Use an isolated research environment when handling untrusted samples.
- Do not upload live malware or sensitive information to this repository.
- Verify dataset licensing and redistribution permissions.
- Load serialized model files only from trusted sources.
- Treat model predictions as indicators, not definitive security verdicts.

This project is experimental and is not a replacement for production-grade endpoint protection or professional malware analysis.

## ⚠️ Current Limitations

- Detection accuracy has not yet been independently validated.
- Static analysis may not identify every malicious file.
- Model performance depends on training data quality.
- False-positive and false-negative classifications are possible.
- Manual labeling requires reliable supporting evidence.
- The current implementation primarily targets Windows executable analysis.

## 📸 Screenshots and Demonstrations

Planned documentation:

- Scanner interface
- Example scan report
- Feature extraction workflow
- Model evaluation results

## 📄 License

The project is intended to be distributed under the MIT License. Refer to the repository's LICENSE file for the applicable terms.

Third-party datasets and dependencies may have separate licensing requirements.

## 👨‍💻 Maintainer

**GitHub:** [Jantehobena](https://github.com/Jantehobena)

**Repository:** [Ransomware AI Detection System](https://github.com/Jantehobena/Ransomware-AI-Detection-System)

## ⭐ Support the Project

If you find this project useful, consider starring the repository, reporting issues, suggesting improvements, or contributing to its development.

Together, we can make defensive cybersecurity research more accessible, transparent, and collaborative.
