
This page documents extended system use cases for **MultiMed Fusion**.  
They are grouped into **Core Features**, **Search & Retrieval**, **Security & Privacy**, and **Advanced Features** for easier navigation.  

---

## 🔹 Core Features

### UC-1: Submit Patient Files
**Goal:** A doctor uploads patient files to the system.  
**Actor:** Doctor  

**Inputs:**  
- One or more patient files (PDF, text, audio, email attachments, FTP).  

**System Actions:**  
1. Receive the uploaded files.  
2. Validate the file formats.  
3. Begin the file processing pipeline.  

**Outputs:**  
- Confirmation message to the doctor that files were successfully uploaded and are being processed.  
<img width="1024" height="1024" alt="uc01" src="https://github.com/user-attachments/assets/cd1f8af1-3344-4099-984a-5df4492eedc6" />


---

### UC-2: Extract Text from Files
**Goal:** Extract machine-readable text from uploaded files.  
**Actor:** System  

**Inputs:** Uploaded patient files.  
**System Actions:** Detect file type → Extract text (OCR, readers) → Normalize format.  
**Outputs:** Clean text version of file content.  
<img width="1024" height="1024" alt="uc02" src="https://github.com/user-attachments/assets/bc133e8e-a775-4feb-9d3a-213dbea81eb3" />

---

### UC-3: Transcribe Audio Files
**Goal:** Convert audio into text.  
**Actor:** System  

**Inputs:** Audio files uploaded by doctor.  
**System Actions:** Route audio to transcription service → Generate transcript.  
**Outputs:** Text transcript of audio file.  
<img width="1024" height="1024" alt="uc03" src="https://github.com/user-attachments/assets/b7bfdbe2-e6fd-47ce-9a60-8f991155094d" />

---

### UC-4: Convert Text to Vector Embeddings
**Goal:** Transform text into embeddings for AI search.  
**Actor:** System  

**Inputs:** Extracted text from files.  
**System Actions:** Chunk text → Generate embeddings via model.  
**Outputs:** Vector embeddings.  
<img width="1024" height="1024" alt="uc04" src="https://github.com/user-attachments/assets/f64b37ff-e53b-4cf5-8252-fa66a4c7ca56" />

---

### UC-5: Store Vector Embeddings
**Goal:** Store embeddings for efficient searching.  
**Actor:** System  

**Inputs:** Vector embeddings.  
**System Actions:** Save into vector DB → Index for similarity search → Link to patient.  
**Outputs:** Indexed embeddings ready for queries.  
<img width="1024" height="1024" alt="uc05" src="https://github.com/user-attachments/assets/8a89052b-5f6e-44df-91d1-e7f88e76520b" />

---

## 🔹 Search & Retrieval

### UC-6: Submit Natural Language Query
**Goal:** Doctor submits a medical question.  
**Actor:** Doctor  

**Inputs:** Natural language query.  
**System Actions:** Receive query → Verify doctor access → Send to retrieval module.  
**Outputs:** Query ready for processing.  
<img width="1024" height="1024" alt="uc06" src="https://github.com/user-attachments/assets/94e55183-41a9-45af-9936-1ea623633a7e" />

---

### UC-7: Retrieve Relevant Document Chunks
**Goal:** Find most relevant data to answer a query.  
**Actor:** System  

**Inputs:** Doctor’s query.  
**System Actions:** Convert query → Vector search in DB → Retrieve top chunks.  
**Outputs:** Relevant document chunks.  
<img width="1024" height="1024" alt="uc07" src="https://github.com/user-attachments/assets/d001fb3f-4f5f-45ef-9c7c-c3b8aa3470cc" />

---

### UC-8: Generate an Answer
**Goal:** Provide a coherent answer.  
**Actor:** System  

**Inputs:** Doctor’s query + document chunks.  
**System Actions:** Send to LLM → Generate answer.  
**Outputs:** Natural language response.  
<img width="1024" height="1024" alt="uc08" src="https://github.com/user-attachments/assets/31b6dee6-d458-400d-91d6-03bdc457a623" />

---

### UC-9: Reference Source Documents
**Goal:** Provide citations with answers.  
**Actor:** System  

**Inputs:** Generated answer + retrieved chunks.  
**System Actions:** Map response to documents → Add citations.  
**Outputs:** Answer with clickable references.  
<img width="1024" height="1024" alt="uc09" src="https://github.com/user-attachments/assets/38754c2f-7f2e-4d6e-a2f2-fe6ba252af36" />

---

## 🔹 Security & Privacy

### UC-10: Enforce Access Control
**Goal:** Verify doctor’s permission before viewing data.  
**Actor:** System  

**Inputs:** Access request + credentials.  
**System Actions:** Check role → Verify patient linkage.  
**Outputs:** Access granted or denied.  
<img width="1024" height="1024" alt="uc10" src="https://github.com/user-attachments/assets/e98244b6-b994-468e-b462-12532039bc4c" />

---

### UC-11: Prevent Data Exposure in Logs
**Goal:** Keep logs secure.  
**Actor:** System  

**Inputs:** Any system action with patient data.  
**System Actions:** Redact PII → Store only safe metadata.  
**Outputs:** Clean, non-sensitive logs.  
<img width="1024" height="1024" alt="uc11" src="https://github.com/user-attachments/assets/100271f9-fd20-4f59-827e-b0b9515b0a98" />

---

### UC-12: Dispose of Patient Files
**Goal:** Delete expired files.  
**Actor:** System Administrator  

**Inputs:** Retention policies.  
**System Actions:** Identify expired files → Permanently delete.  
**Outputs:** Confirmed deletion.  
<img width="1024" height="1024" alt="uc12" src="https://github.com/user-attachments/assets/753fafcd-2f1e-45d4-8653-defd1d39a71b" />

---

### UC-13: Securely Store Passwords
**Goal:** Protect user credentials.  
**Actor:** System  

**Inputs:** User’s password.  
**System Actions:** Hash password (bcrypt) → Store hash only.  
**Outputs:** Safe password storage.  
<img width="1024" height="1024" alt="uc13" src="https://github.com/user-attachments/assets/c21926d3-774e-412d-8aa9-9991a79aa304" />

---

## 🔹 Advanced Features

### UC-14: Automatically Ingest Data
**Goal:** Pull patient data from external sources.  
**Actor:** System  

**Inputs:** Email/FTP configurations.  
**System Actions:** Connect → Poll for new files → Process automatically.  
**Outputs:** New files ingested.  
<img width="1024" height="1024" alt="uc14" src="https://github.com/user-attachments/assets/6901378d-50ad-434d-b9a7-e610c3eea698" />

---

### UC-15: Handle Multilingual Content
**Goal:** Support multiple languages.  
**Actor:** Doctor  

**Inputs:** Files + queries in various languages.  
**System Actions:** Use multilingual embeddings + transcription.  
**Outputs:** Accurate answers across languages.  
<img width="1024" height="1024" alt="uc15" src="https://github.com/user-attachments/assets/cb2e814e-9351-4aa3-853d-3f6846f92f97" />

---

### UC-16: Provide Confidence Scores
**Goal:** Show reliability of AI answers.  
**Actor:** Doctor  

**Inputs:** Generated answer.  
**System Actions:** Run confidence analysis → Attach score/label.  
**Outputs:** Answer with confidence score.  
<img width="1024" height="1024" alt="uc16" src="https://github.com/user-attachments/assets/36058c4b-1152-40aa-84cf-e0da32bc7d9a" />

---

### UC-17: Support Incremental Updates
**Goal:** Add new patient files without reprocessing old ones.  
**Actor:** System  

**Inputs:** New file for existing patient.  
**System Actions:** Process new file → Generate embeddings → Append to patient record.  
**Outputs:** Updated database with incremental additions.  
<img width="1024" height="1024" alt="uc17" src="https://github.com/user-attachments/assets/ed61ab1d-ddc1-4f98-b99c-352f0c6eb764" />

---

### UC-18: Do Not Return Uncited Answers
**Goal:** Ensure every answer is sourced.  
**Actor:** System  

**Inputs:** Query + retrieved context.  
**System Actions:** Check citations → If none, return “No answer available.”  
**Outputs:** Either sourced answer or message.  
<img width="1024" height="1024" alt="uc18" src="https://github.com/user-attachments/assets/9dcfb89b-b83c-47f9-92cd-36afa3c74e9c" />

---
