# 📄 User Stories Cases & Use Cases – MultiMed Fusion

---

## 📌 User Stories (Connextra Format)

### File Upload
As a **doctor**, I can **upload lab reports, medical images, and audio notes** so that **I can centralize patient data in one system**.  

### Anonymization
As a **patient**, I want **my sensitive personal details removed automatically** so that **my privacy is protected when my files are stored or shared**.  

### AI Summarization
As a **doctor**, I can **view AI-generated summaries** so that **I save time instead of reading long files**.  

### Original File Access
As a **doctor**, I can **click links to original reports and scans** so that **I can verify the AI summary quickly**.  

### Testing & Validation
As a **tester**, I can **use sample data to compare summaries with source files** so that **I can confirm the AI did not miss critical details**.  

### Dashboard View
As a **doctor**, I can **see a clean dashboard with summaries and file links** so that **my workflow is efficient**.  

### Export Reports
As a **doctor**, I can **export summaries to PDF/CSV** so that **I can attach them to patient records or share them with colleagues**.  

---

## 📌 Use Cases (Casual Cockburn Style)

### UC-1: Upload Medical File
- **Goal:** Doctor uploads patient data files into the system.  
- **Actor:** Doctor  
- **Precondition:** Doctor is logged in.  
- **Trigger:** Doctor clicks “Upload” button on dashboard.  
- **Steps:**  
  1. System prompts user to select a file (PDF, DICOM, Audio).  
  2. Doctor selects file(s).  
  3. System validates format and size.  
  4. System stores the file and triggers anonymization.  
- **Expected Output:** File is stored securely and anonymized version is ready.  

---

### UC-2: Anonymize Patient Data
- **Goal:** Remove sensitive identifiers from uploaded files.  
- **Actor:** System (background task)  
- **Precondition:** File is uploaded.  
- **Trigger:** Anonymization pipeline starts automatically.  
- **Steps:**  
  1. System scans reports using regex and NLP to remove names, IDs, etc.  
  2. System uses `pydicom` to strip metadata from medical images.  
  3. System replaces identifiers with anonymized tokens.  
- **Expected Output:** An anonymized copy of the file is stored.  

---

### UC-3: Generate AI Summary
- **Goal:** Provide doctors with a concise summary of multiple files.  
- **Actor:** Doctor  
- **Precondition:** Files are uploaded and anonymized.  
- **Trigger:** Doctor requests summary from dashboard.  
- **Steps:**  
  1. System sends files to AI summarization pipeline.  
  2. System combines text, image, and audio transcripts.  
  3. System generates a summary and links back to originals.  
- **Expected Output:** A structured AI summary appears in the dashboard.  

---

### UC-4: Verify Original Files
- **Goal:** Allow doctors to cross-check summaries.  
- **Actor:** Doctor  
- **Precondition:** Summary is displayed on dashboard.  
- **Trigger:** Doctor clicks on a file link.  
- **Steps:**  
  1. Doctor selects a file reference in the summary.  
  2. System retrieves and opens the original file.  
- **Expected Output:** Original file is viewable for verification.  

---

### UC-5: Export Reports
- **Goal:** Share or store summaries outside the system.  
- **Actor:** Doctor  
- **Precondition:** Summary is available in dashboard.  
- **Trigger:** Doctor clicks “Export” button.  
- **Steps:**  
  1. System prompts format selection (PDF/CSV).  
  2. Doctor selects format.  
  3. System generates file and provides download link.  
- **Expected Output:** Summary is downloaded as a document.  

---

## 📊 Use Case Diagram

The diagram show the following actors and interactions:

- **Doctor** → Upload File, Generate AI Summary, Verify Original Files, Export Report  
- **Patient** → Anonymize Data (expectation)  
- **Tester** → Testing & Validation  
- **System** → Performs anonymization, AI summarization, and file management  


<img width="768" height="184" alt="use_case_diagram" src="https://github.com/user-attachments/assets/a7c476a9-8a91-4d84-81ff-1fd9dcdce7f2" />



