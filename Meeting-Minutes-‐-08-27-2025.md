# MultiMed Fusion – Multi-Modal Medical Data & AI Summary

## Brief Description
A platform that collects medical files such as lab reports, imaging scans, and audio notes, then applies AI to generate easy-to-read, unified summaries for doctors. The system ensures patient privacy by anonymizing sensitive details before storage.  

---

## User Stories

### For Doctors  
- *As a doctor, I want a single summary from different sources so that I can save time reading and focus more on patient care.*  
  **Acceptance Criteria:**  
  - The AI generates a concise, medically accurate summary.  
  - Each summary contains links/references back to the original files for verification.  

### For Patients  
- *As a patient, I want my private details removed so that my privacy is safe when my data is processed.*  
  **Acceptance Criteria:**  
  - The system automatically anonymizes uploaded files before saving.  
  - Personally identifiable information (PII) such as name, date of birth, and ID numbers are redacted or replaced with anonymized tags.  

---

# Welcome to the MultiMed-Fusion Wiki!

**Date:** 08/29/2025  

We had a meeting with our client **Dr. Mark Chai.**  

---

## Meeting Minutes – 10 minutes

**Date:** Wednesday, 08/27/2025  
**Time:** 9:00 am  
**Location:** In-class  

---

### Who Was Present
- Srinivas – Frontend Developer  
- Anil – Backend Developer  
- Charan – Tester  
- Vipul – Manager  

---

### Meeting Agenda
1. Analyze the problems and assign roles and responsibilities  
2. Review project idea: MultiMed Fusion – AI medical data summarization  
3. Discuss user stories for doctors and patients  
4. Identify technical challenges (data anonymization, multimodal AI summarization)  
5. Assign roles and responsibilities  
6. Plan deliverables for next client meeting  

---

### Specific Questions Asked
- **Vipul:** How will we anonymize sensitive patient data before saving?  
- **Anil:** Which file formats (PDF, DICOM, audio) do we need to support first?  
- **Srinivas:** Should the doctor dashboard show only the summary, or also previews of the original files?  
- **Charan:** How do we ensure the summaries remain accurate and error-free?  
- **Client (Dr. Chai):** Can the AI-generated summaries highlight critical findings (e.g., abnormal lab values)?  
- **Client (Dr. Chai):** Will anonymization remove important clinical details doctors still need?  

---

### Specific Answers Given
- **Anil:** Prototype should support at least PDFs and audio transcripts; image files (DICOM scans) can be added later.  
- **Srinivas:** The dashboard should show summaries with clickable links to originals, so doctors can verify quickly.  
- **Client (Dr. Chai):** Existing anonymization libraries (regex/NLP for text, DICOM metadata tools for images) can handle private detail removal.  
- **Charan:** We’ll include a testing phase where sample data is verified against summaries for correctness.  
- **Vipul:** Summaries will merge multiple file types into one concise report with references.  

---

### Action Items
- **Vipul (Manager):** Compile user stories & acceptance criteria to present to client.  
- **Srinivas (Frontend):** Draft the doctor dashboard UI mockup showing summary + file links.  
- **Anil (Backend):** Set up file upload and storage system with anonymization pipeline.  
- **Charan (Tester):** Create a test plan with sample medical files to check anonymization and summary accuracy.  

---

### Decision for Next Client Meeting
We will present a **mock-up of the doctor dashboard** and demonstrate the workflow:  
**File upload → Anonymization → AI summary → Dashboard view with summary + links.**  

---

### Next Meeting
**Date:** Wednesday, 09/03/2025  
**Time:** 9:00 am  
**Location:** In-class  
