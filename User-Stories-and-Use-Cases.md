# 📄 User Stories & Use Cases – MultiMed Fusion

---

## 📌 User Stories (Connextra Format)

### File Upload
I want to **upload lab reports, medical images, and audio notes** as a **doctor** so that **I have patient data stored in one system**.  

### Anonymization
I want **my sensitive personal details automatically deleted** as a **patient** so that **my privacy is protected when my files are stored or transferred**.  

### AI Summarization
As a **doctor**, I can **view AI-generated summaries** to prevent reading of **voluminous files**.  

### Original File Viewing
As a **doctor**, I can **view links to original reports and scans** so I can **verify the AI summary quickly**.  

### Testing & Validation
As a **tester**, I can **utilize sample files to cross-verify summaries with source files** so that **I can verify whether the AI missed any important information**.  

### Dashboard View
As a **doctor**, I can **see a tidy dashboard with summaries and links to files** so that **my process is seamless**.  

### Export Reports
As a **doctor**, I can **export summaries to PDF/CSV** so that **I can append them to patient records or send them to other doctors**.  

---

## 📌 Use Cases (Casual Cockburn Style)

### UC-1: Upload Medical File
- **Goal:** Doctor uploads patient data files into the system.  
- **Actor:** Doctor  
- **Precondition:** Doctor is logged in.  
- **Trigger:** Doctor clicks "Upload" button on dashboard.  
- **Steps:**  
  1. System prompts user to select a file (PDF, DICOM, Audio).  
  2. Doctor selects file(s).  
  3. System verifies format and size.  
  4. System saves the file and starts anonymization.  
- **Expected Output:** File is saved safely and anonymized copy is ready.  

---

### UC-2: Anonymize Patient Data
- **Goal:** Remove sensitive identifiers from uploaded files.  
- **Actor:** System (background process)  
- **Precondition:** File is uploaded.  
- **Trigger:** Anonymization pipeline executes automatically.  
- **Steps:**  
  1. System processes reports with regex and NLP to remove names, IDs, etc.  
  2. System uses `pydicom` to strip metadata from medical images.  
  3. System replaces identifiers with anonymized tokens.  
- **Expected Output:** An anonymized version of the file is saved.  

---

### UC-3: Generate AI Summary
- **Goal:** Provide physicians with short summary overview of several files.  
- **Actor:** Physician  
- **Precondition:** Files have been uploaded and anonymized.  
- **Trigger:** Physician requests summary through dashboard.  
- **Steps:**  
  1. System runs files through AI summarization pipeline.  
  2. System concatenates text, image, and audio transcripts.  
  3. System generates a summary and links back to originals.  
- **Expected Output:** Structured AI summary is presented in dashboard.  

---

### UC-4: Verify Original Files
- **Goal:** Allow physicians to verify summaries.  
- **Actor:** Physician  
- **Precondition:** Summary is presented in dashboard.  
- **Trigger:** Physician clicks on a file link.  
- **Steps:**  
  1. Physician clicks on a file reference in summary.  
  2. System opens and retrieves original file.  
- **Expected Output:** Original file is available for verification.  

---

### UC-5: Export Reports
- **Goal:** Export or share summaries out of the system.  
- **Actor:** Physician  
- **Precondition:** Summary is available in dashboard.  
- **Trigger:** Physician clicks "Export" button.  
- **Steps:**  
  1. System prompts for format selection (PDF/CSV).  
  2. Doctor selects format.  
  3. System generates file and provides download URL.  
- **Expected Output:** Summary is saved as a document.  

---

## 📊 Use Case Diagram

The diagram depicts the following actors and interactions:

- **Doctor** → Upload File, Generate AI Summary, Verify Original Files, Export Report  
- **Patient** → Anonymize Data (expectation)  
- **Tester** → Testing & Validation  
- **System** → Performs anonymization, AI summarization, and file management  
![Use Case Image](https://github.com/vipul0999/MultiMed-Fusion/blob/main/Images/updated_use_case_diagram_clear.png)

# 📊 Use Case Diagram – System Architecture (MultiMed Fusion)

### Actors
- **Doctor** → Upload files, view summaries, verify originals, export reports.  
- **Patient** → Ensure anonymization of personal data.  
- **Tester** → Validate summaries against original files.  
- **System** → Perform anonymization, AI summarization, and secure storage.  
- **Admin/IT** → Monitor system health and manage access.  

### Main Use Cases
1. Upload Medical Files (PDF, DICOM, Audio).  
2. Anonymize Patient Data.  
3. Generate AI Summaries.  
4. Verify Original Files.  
5. Export Summaries (PDF/CSV).  
6. Testing & Validation of AI output.  
7. Notifications when summaries are ready.  
8. System Monitoring & Access Control.  
![Use Case Image](https://github.com/vipul0999/MultiMed-Fusion/blob/main/Images/system_architecture.png)

# 📊 Use Case to Sequence Diagram Mapping – MultiMed Fusion

### Main Use Cases Represented in Sequence Diagrams
1. **Upload Medical File** – Doctor uploads files → System validates → Stores securely → Starts anonymization.  
2. **Anonymize Data** – System processes file → Removes identifiers → Saves anonymized copy.  
3. **Generate AI Summary** – Doctor requests summary → System processes with AI → Returns summary with file links.  
4. **Verify Original Files** – Doctor clicks file link → System retrieves and displays original file.  
5. **Export Report** – Doctor requests export → System generates PDF/CSV → Provides download.  
![Use Case Image](https://github.com/vipul0999/MultiMed-Fusion/blob/main/Images/sequence_diagram.png)
