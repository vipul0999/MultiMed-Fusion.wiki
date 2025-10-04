# 📑 Extended Use Cases – MultiMed Fusion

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

---

### UC-2: Extract Text from Files
**Goal:** Extract machine-readable text from uploaded files.  
**Actor:** System  

**Inputs:** Uploaded patient files.  
**System Actions:** Detect file type → Extract text (OCR, readers) → Normalize format.  
**Outputs:** Clean text version of file content.  

---

### UC-3: Transcribe Audio Files
**Goal:** Convert audio into text.  
**Actor:** System  

**Inputs:** Audio files uploaded by doctor.  
**System Actions:** Route audio to transcription service → Generate transcript.  
**Outputs:** Text transcript of audio file.  

---

### UC-4: Convert Text to Vector Embeddings
**Goal:** Transform text into embeddings for AI search.  
**Actor:** System  

**Inputs:** Extracted text from files.  
**System Actions:** Chunk text → Generate embeddings via model.  
**Outputs:** Vector embeddings.  

---

### UC-5: Store Vector Embeddings
**Goal:** Store embeddings for efficient searching.  
**Actor:** System  

**Inputs:** Vector embeddings.  
**System Actions:** Save into vector DB → Index for similarity search → Link to patient.  
**Outputs:** Indexed embeddings ready for queries.  

---

## 🔹 Search & Retrieval

### UC-6: Submit Natural Language Query
**Goal:** Doctor submits a medical question.  
**Actor:** Doctor  

**Inputs:** Natural language query.  
**System Actions:** Receive query → Verify doctor access → Send to retrieval module.  
**Outputs:** Query ready for processing.  

---

### UC-7: Retrieve Relevant Document Chunks
**Goal:** Find most relevant data to answer a query.  
**Actor:** System  

**Inputs:** Doctor’s query.  
**System Actions:** Convert query → Vector search in DB → Retrieve top chunks.  
**Outputs:** Relevant document chunks.  

---

### UC-8: Generate an Answer
**Goal:** Provide a coherent answer.  
**Actor:** System  

**Inputs:** Doctor’s query + document chunks.  
**System Actions:** Send to LLM → Generate answer.  
**Outputs:** Natural language response.  

---

### UC-9: Reference Source Documents
**Goal:** Provide citations with answers.  
**Actor:** System  

**Inputs:** Generated answer + retrieved chunks.  
**System Actions:** Map response to documents → Add citations.  
**Outputs:** Answer with clickable references.  

---

## 🔹 Security & Privacy

### UC-10: Enforce Access Control
**Goal:** Verify doctor’s permission before viewing data.  
**Actor:** System  

**Inputs:** Access request + credentials.  
**System Actions:** Check role → Verify patient linkage.  
**Outputs:** Access granted or denied.  

---

### UC-11: Prevent Data Exposure in Logs
**Goal:** Keep logs secure.  
**Actor:** System  

**Inputs:** Any system action with patient data.  
**System Actions:** Redact PII → Store only safe metadata.  
**Outputs:** Clean, non-sensitive logs.  

---

### UC-12: Dispose of Patient Files
**Goal:** Delete expired files.  
**Actor:** System Administrator  

**Inputs:** Retention policies.  
**System Actions:** Identify expired files → Permanently delete.  
**Outputs:** Confirmed deletion.  

---

### UC-13: Securely Store Passwords
**Goal:** Protect user credentials.  
**Actor:** System  

**Inputs:** User’s password.  
**System Actions:** Hash password (bcrypt) → Store hash only.  
**Outputs:** Safe password storage.  

---

## 🔹 Advanced Features

### UC-14: Automatically Ingest Data
**Goal:** Pull patient data from external sources.  
**Actor:** System  

**Inputs:** Email/FTP configurations.  
**System Actions:** Connect → Poll for new files → Process automatically.  
**Outputs:** New files ingested.  

---

### UC-15: Handle Multilingual Content
**Goal:** Support multiple languages.  
**Actor:** Doctor  

**Inputs:** Files + queries in various languages.  
**System Actions:** Use multilingual embeddings + transcription.  
**Outputs:** Accurate answers across languages.  

---

### UC-16: Provide Confidence Scores
**Goal:** Show reliability of AI answers.  
**Actor:** Doctor  

**Inputs:** Generated answer.  
**System Actions:** Run confidence analysis → Attach score/label.  
**Outputs:** Answer with confidence score.  

---

### UC-17: Support Incremental Updates
**Goal:** Add new patient files without reprocessing old ones.  
**Actor:** System  

**Inputs:** New file for existing patient.  
**System Actions:** Process new file → Generate embeddings → Append to patient record.  
**Outputs:** Updated database with incremental additions.  

---

### UC-18: Do Not Return Uncited Answers
**Goal:** Ensure every answer is sourced.  
**Actor:** System  

**Inputs:** Query + retrieved context.  
**System Actions:** Check citations → If none, return “No answer available.”  
**Outputs:** Either sourced answer or message.  

---
