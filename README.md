# 📄 Bulk Appointment Letter Automation (Colab Edition)

This project automates the generation of professional appointment letters using Python. It is designed to be easy to run directly in **Google Colab**.

## 🎯 Features
* **Bulk Generation:** Creates 50+ PDF appointment letters from an Excel file in seconds.
* **Smart Role Mapping:** Automatically detects the candidate's field (e.g., Frontend, Backend, SQA) and assigns the correct job responsibilities.
* **Auto-Formatting:** Automatically fixes MS Word template alignment issues (e.g., forcing Left Alignment) to prevent text distortion.
* **PDF Conversion:** Uses LibreOffice (Headless) to convert Word documents to PDF seamlessly.

## 📂 Required Files
To run this project, you need:
1.  `Automated_Appointment_Letter_Generator.ipynb` (The code file).
2.  `template.docx` (The MS Word contract template).
3.  `intern_data.xlsx` (The candidate data file).

## 🚀 How to Run in Google Colab
1.  Open the `.ipynb` file in Google Colab.
2.  Upload `template.docx` and your Excel data file to the **Files** section (left sidebar).
3.  **Run the first cell** to install necessary libraries (`docxtpl`, `libreoffice`).
4.  **Run the second cell** to generate the PDFs.
5.  A zip file named `Eutropia_Internship_Letters_Feb_2026.zip` will be ready for download.

## 🛠️ Tech Stack
* **Python**
* **Pandas** (Data Processing)
* **Docxtpl** (Word Template Rendering)
* **LibreOffice** (PDF Conversion)

---
*Developed by Tanvir Rahan Rifat*
