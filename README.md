<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=AQUALITH&fontSize=60&animation=fadeIn&fontAlignY=35" alt="Header Banner"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=6D5DFC&center=true&vCenter=true&width=700&lines=Advanced+Digital+Forensics+Engine;Image+Analysis+%26+Metadata+Extraction;Multi-Source+OSINT+Framework" alt="Typing Tagline"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python_3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/badge/Version-3.0.0-blue?style=for-the-badge" alt="Version"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" alt="Status"/>
</p>

---

## 📌 Table of Contents
- [📖 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🛠️ Tech Stack](#-tech-stack)
- [📁 Project Structure](#-project-structure)
- [📋 Prerequisites](#-prerequisites)
- [🚀 Installation](#-installation)
- [💡 Usage](#-usage)
- [⚙️ Configuration](#-configuration)
- [🧠 How It Works](#-how-it-works)
- [📚 API Reference](#-api-reference)
- [🧪 Testing](#-testing)
- [🗺️ Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Author & Contact](#-author--contact)

---

## 📖 Overview
**AQUALITH v3.0** is a unified digital image forensics and open-source intelligence (OSINT) processing framework written in Python. Built for security researchers, digital forensic analysts, and media investigators, AQUALITH integrates image verification algorithms—including Error Level Analysis (ELA), EXIF extraction, facial feature processing, steganography detection, and enhancement filters—with automated multi-source OSINT correlation tools and proxy rotation engines.

---

## ✨ Key Features
- 🔬 **Digital Image Forensics**: Execute ELA verification, noise extraction, sharpening, deblurring, EXIF extraction, and steganography checks.
- 👤 **Facial & Scene Analytics**: Perform deep facial detection, crop analysis, and optical character recognition (OCR) with DeepFace and Tesseract.
- 🌐 **IP Rotation Engine**: Utilize a multi-tier proxy fallback system supporting SOCKS5 and Tor circuit rotation via `IPChangerV2`.
- 📍 **Geolocation Correlation**: Extract and analyze IP geolocation data and telephony prefix mappings.
- 📊 **Automated Reporting**: Export comprehensive analytical results into clean HTML and JSON formats.

---

## 🛠️ Tech Stack
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/Pillow-000000?style=flat-square&logo=python&logoColor=white" alt="Pillow"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Tor-7D4698?style=flat-square&logo=tor-browser&logoColor=white" alt="Tor"/>
</p>

---

## 📁 Project Structure
```text
aqualith/
├── aqualith_v2.py        # Core framework entry point and forensic engine
├── utils.py              # Auxiliary printing and formatting utilities
├── code.bash             # Installation script and reference commands
└── aqualith_reports/     # Generated HTML and JSON forensic reports
```

---

## 📋 Prerequisites
- 🐍 **Python 3.8+**
- 📦 **Tesseract OCR Engine** (optional, required for scene text analysis)
- 🧅 **Tor Service** (optional, required for automated proxy circuit rotation)

---

## 🚀 Installation

<details>
<summary><b>Click to expand step-by-step setup instructions</b> 👈</summary>

### Step 1: Clone the Repository
```bash
git clone https://github.com/Shubham22485/aqualith.git
cd aqualith
```

### Step 2: Install Required Dependencies
```bash
pip install opencv-python-headless numpy requests Pillow pytesseract piexif
pip install deepface face-recognition pillow-heif rawpy photo-holmes
```

</details>

---

## 💡 Usage

<details>
<summary><b>Click to expand command-line usage examples</b> 👈</summary>

### 📸 Basic Image Forensic Analysis
```bash
python3 aqualith_v2.py photo.jpg
```

### 🔬 Targeted Forensic Filters
```bash
python3 aqualith_v2.py photo.jpg --forensic enhance
python3 aqualith_v2.py photo.jpg --forensic fingerprint
python3 aqualith_v2.py photo.jpg --forensic elatest
```

### 🌐 Cross-Referencing Investigation Mode
```bash
python3 aqualith_v2.py photo.jpg --name "Target Name" --instagram target_user --phone +91********** --email target@email.com
```

### ⚡ Direct Execution without Proxy
```bash
python3 aqualith_v2.py photo.jpg --no-proxy --verbose
```

</details>

---

## ⚙️ Configuration
The default settings can be customized in `aqualith_v2.py` via the `CONFIG` dictionary:

```python
CONFIG = {
    'use_proxy': True,
    'fast_mode': False,
    'report_dir': 'aqualith_reports',
    'tor_host': '127.0.0.1',
    'tor_port': 9050,
    'timeout': 30,
    'max_retries': 3,
}
```

---

## 🧠 How It Works
```mermaid
graph TD
    A[Input Image / Inputs] --> B[CLI Argument Parser]
    B --> C{Proxy Enabled?}
    C -- Yes --> D[IPChangerV2 / Tor Circuit Setup]
    C -- No --> E[Direct Connection Mode]
    D --> F[Image Forensic Processing Engine]
    E --> F
    F --> G[EXIF / ELA / Stego / Face Analysis]
    F --> H[OSINT & Geolocation Module]
    G --> I[Report Generator]
    H --> I
    I --> J[HTML / JSON Report Output]
```

---

## 📚 API Reference

<details>
<summary><b>Click to view core function reference table</b> 👈</summary>

| Function / Class | Module Category | Description |
| :--- | :--- | :--- |
| `AmpedFiveForensicEngine` | 🔬 Forensic | Manages image enhancement, deblurring, denoising, sharpening, ELA, and metadata operations. |
| `IPChangerV2` | 🌐 Network | Handles SOCKS5 and Tor proxy rotation, IP state checks, and multi-layer fallback routines. |
| `extract_exif(image_path)` | 📸 Metadata | Parses and extracts metadata fields across supported media formats. |
| `detect_stego(img_path)` | 🔍 Forensic | Runs structural analysis to evaluate potential steganographic modifications. |
| `detect_faces(img_path)` | 👤 Vision | Locates facial structures and boundaries within input images. |
| `phone_deep_osint_v3(phone)` | 📞 Intelligence | Maps phone number prefixes against geographical and carrier databases. |
| `generate_html_report(res)` | 📊 Reporting | Exports findings into a structured interactive HTML document. |

</details>

---

## 🧪 Testing
Validate your local installation by running an analysis check against a sample image:
```bash
python3 aqualith_v2.py photo.jpg --verbose
```

---

## 🗺️ Roadmap
- [x] 🔬 Advanced Error Level Analysis (ELA) integration
- [x] 🌐 Multi-tier SOCKS5 and Tor proxy rotator
- [x] 📊 Interactive HTML and JSON report exporting
- [ ] 🤖 Automated deep-learning forgery classifier
- [ ] 🔌 Modular plugin framework for custom processing steps

---

## 🤝 Contributing
Contributions are welcome! Follow these steps to get started:
1. 🍴 Fork the Repository.
2. 🌿 Create a Feature Branch (`git checkout -b feature/NewForensicFilter`).
3. 💾 Commit your changes (`git commit -m 'Add new forensic filter'`).
4. 🚀 Push to the Branch (`git push origin feature/NewForensicFilter`).
5. 📬 Open a Pull Request.

---

## 📄 License
Distributed under the **MIT License**. See `LICENSE` for details.

---

## 📬 Author & Contact
- 👤 **Maintainer**: 
- 📧 **Email**: shubhamkumar52961@gmail.com
- 🔗 **GitHub**: [Shubham22485/aqualith](https://github.com/Shubham22485/aqualith)
- 🗒️ **Note**: This tools is use for only legal purpose and the tool is now under Testing

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer" alt="Footer Banner"/>
</p>
