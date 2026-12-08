# 🔐 QR Code Secure Analyser

### A Python-Based Web Application for QR Code Security Analysis

## 📌 Project Overview

QR Code Secure Analyser is a Python-based web application developed to analyse QR codes and identify potentially malicious or suspicious URLs before users access them.

QR codes are widely used for payments, websites, product information and digital services. However, some QR codes may contain unsafe links. This project aims to improve user awareness and security by analysing QR code content and displaying the analysis results.

## 🎯 Project Objectives

- To analyse QR codes before scanning or opening their links.
- To extract and examine QR code information.
- To identify potentially suspicious URLs.
- To display clear analysis results.
- To improve awareness of QR code-related security threats.

## ✨ Key Features

- **QR Code Upload:** Upload QR code images for analysis.
- **QR Code Detection:** Extract information embedded in QR codes.
- **URL Analysis:** Examine extracted URLs for suspicious patterns.
- **Security Results:** Display safe or potentially unsafe results based on the implemented checks.
- **Database Management:** Store scan information using SQLite.
- **PDF Report Generation:** Generate reports of QR code analysis results.
- **User-Friendly Interface:** Simple and easy-to-use web application.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Streamlit | Web application interface |
| SQLite | Database management |
| HTML & CSS | Web presentation |
| QR Code Processing | QR code detection and extraction |

## ⚙️ Project Workflow

1. User uploads a QR code image.
2. The application reads and extracts the QR code content.
3. The extracted information is analysed.
4. The application checks for suspicious URL characteristics.
5. Analysis results are displayed to the user.
6. Scan details can be stored and reports can be generated.

## 📂 Project Structure

```text
QR-Code-Secure-Analyser/
│
├── QR code analysis/
│   ├── main.py
│   ├── database.py
│   ├── pdf_generator.py
│   └── requirements.txt
│
├── database/
│   └── scans.db
│
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Shanmugapriyaselvam/QR-Code-Secure-Analyser.git
```

### Step 2: Navigate to the Project Folder

```bash
cd QR-Code-Secure-Analyser
```

### Step 3: Navigate to the Application Folder

```bash
cd "QR code analysis"
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run main.py
```

The application will open in your default web browser.

## 🔒 Security Benefits

- Helps users examine QR code content before accessing it.
- Supports identification of suspicious links.
- Encourages safer QR code usage.
- Provides scan information for review.

**Note:** This application supports preliminary QR code security analysis. It does not guarantee that every URL classified as safe is completely free from threats.

## 🚀 Future Enhancements

- Integration with advanced threat intelligence APIs.
- Improved malicious URL detection.
- Real-time URL reputation checking.
- Enhanced security analysis techniques.
- Improved user interface and reporting features.

## 👩‍💻 Developed By

**Shanmugapriya Selvam**

B.E. Computer Science and Engineering

**Project:** QR Code Secure Analyser

**Domain:** Cyber Security

---

⭐ If you find this project useful, feel free to explore the repository!
