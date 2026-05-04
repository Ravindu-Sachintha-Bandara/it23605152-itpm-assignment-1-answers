# ITPM Assignment 1: Singlish-to-Sinhala Transliteration Testing

This repository contains the automated test suite for Assignment 1 of the IT3040-ITPM module. 

It uses **Python** and **Playwright** to test the transliteration accuracy of the Pixelssuite chat translator tool by inputting 50 specific negative test cases (Singlish sentences formatted to trigger known edge-cases) and extracting the resulting Sinhala output into an Excel file.

## 📋 Prerequisites

Before running the automated test script, ensure you have the following installed on your system:
* **Python** (version 3.11 or 3.12 recommended)
* **Pip** (Python package manager)
* A modern web browser (Google Chrome is recommended, though Playwright can install its own Chromium instance)

## ⚙️ Installation & Setup

Follow these steps to set up the project environment on a Windows machine:

1. **Clone the repository:**
   Download or clone this repository to your local machine.
   
2. **Open Command Prompt:**
   Navigate to the project folder where the `test_automation.py` file is located. If you placed the folder in your D: drive as per the assignment guide, use:
   ```bash
   cd /d D:\test_automation