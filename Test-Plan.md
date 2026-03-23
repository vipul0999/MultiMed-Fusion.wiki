# 🧪 Test Plan – MultiMed-Fusion

**Group #3 Project Title:** MultiMed-Fusion  
**Team Members:** Sai Srinivas, Charan, Anil Panday, Vipul  
**Date:** March 2026  

**GitHub Link:** _(Add your repo link here)_  

---

## 📌 Introduction

### Purpose of the Document
This document outlines the testing strategy for the Medical Information Retrieval System. Its purpose is to validate the functionality, security, and reliability of the system, including multi-modal medical data processing, AI-based retrieval, and strict privacy enforcement.  

The plan ensures the system works correctly under different scenarios, including edge cases, error handling, and secure access control. :contentReference[oaicite:0]{index=0}  

---

## 🎯 Summary of Goals

- Validate uploading and processing of multi-modal medical files (PDF, images, audio)  
- Ensure correct text extraction, transcription, and vectorization  
- Verify accurate retrieval of relevant document chunks  
- Validate AI-generated summaries across multiple sources  
- Ensure source referencing with hyperlinks  
- Enforce patient data anonymization and privacy compliance  
- Validate access control for authorized doctors only  
- Ensure secure logging and storage practices  

---

## ⚠️ Constraints

- Testing focuses on functional and security validation  
- Performance/load testing is not included  
- System depends on AI models and embeddings  
- Requires different user roles (doctor/patient)  

---

## 📚 References

- Functional Requirements: https://github.com/vipul0999/MultiMed-Fusion/wiki/Functional-Requirements-List%E2%80%90Final  
- Project Repository: https://github.com/vipul0999/MultiMed-Fusion  

---

## ✅ Features to be Tested

| Feature | Description | Requirement |
|--------|------------|------------|
| File Upload | Upload medical files (PDF, image, audio) | FR 1 |
| Text Extraction | Extract text from uploaded files | FR 2 |
| Audio Transcription | Convert audio to text | FR 3 |
| Vectorization | Convert text to embeddings | FR 4 |
| Vector Storage | Store embeddings securely | FR 5 |
| Query System | Accept natural language queries | FR 6 |
| Retrieval | Retrieve relevant chunks | FR 7 |
| AI Summary | Generate unified summary | FR 8 |
| Source Referencing | Show document name + hyperlink | FR 9 |
| Data Anonymization | Remove patient identifiers | FR 10 |
| Access Control | Restrict access to doctors | FR 11 |
| Logging Security | Prevent data leakage in logs | FR 12 |
| Data Retention | Dispose files based on consent | FR 13 |
| Password Security | No plain text password storage | FR 14 |
| User Feedback | Show confirmation messages | FR 15 |
| Multi-modal Support | Handle text, image, audio | FR 16 |

---

## Features Not to be Tested

| Feature | Description | Rationale |
|--------|------------|-----------|
| UI/UX Design | Visual styling | Requires manual validation |
| Performance Testing | Load testing | Out of scope |
| External AI Accuracy | Model output quality | Depends on external services |

---

## 🛠️ Approach

### Tools
- Backend: Django  
- Database: MongoDB  
- Testing: PyTest / Manual Testing  
- AI: Embeddings + Gemini LLM  
- Logging: Application logs  

---

### Methods

**Unit Testing**
- Test text extraction, anonymization, embeddings  

**Integration Testing**
- Test upload → processing → retrieval pipeline  

**Security Testing**
- Validate anonymization, access control, logging  

---

## 📦 Test Deliverables

- Test cases for each functional requirement  
- Functional and security test coverage  
- Pass/Fail validation results  

---

## 🧪 Test Cases

### Upload & Processing Tests

| Requirement | Test Case | Type | Responsible | Status |
|------------|----------|------|-------------|--------|
| FR 1 | Upload PDF/image/audio | Functional | Sai | Yes |
| FR 2 | Extract text | Functional | Charan | Yes |
| FR 3 | Transcribe audio | Functional | Sai | Yes |
| FR 4 | Generate embeddings | Integration | Charan | Yes |
| FR 5 | Store embeddings | Database | Sai | Yes |

---

### Retrieval & AI Tests

| Requirement | Test Case | Type | Responsible | Status |
|------------|----------|------|-------------|--------|
| FR 6 | Accept query | Functional | Sai | Yes |
| FR 7 | Retrieve chunks | Integration | Charan | Yes |
| FR 8 | Generate AI summary | Integration | Sai | Yes |

---

### Source Reference Tests

| Requirement | Test Case | Type | Responsible | Status |
|------------|----------|------|-------------|--------|
| FR 9 | Show source + hyperlink | Functional | Sai | Yes |
| FR 9 | Multiple references | Functional | Charan | Yes |

---

### Security & Privacy Tests

| Requirement | Test Case | Type | Responsible | Status |
|------------|----------|------|-------------|--------|
| FR 10 | Anonymization | Security | Sai | Yes |
| FR 11 | Access control | Security | Charan | Yes |
| FR 12 | Secure logging | Security | Sai | Yes |
| FR 13 | Data deletion | Security | Charan | Yes |
| FR 14 | Password security | Security | Sai | Yes |

---

### System Behavior Tests

| Requirement | Test Case | Type | Responsible | Status |
|------------|----------|------|-------------|--------|
| FR 15 | Confirmation messages | Functional | Sai | Yes |
| FR 16 | Multi-modal support | Integration | Charan | Yes |

---

## ✅ Pass / Fail Criteria

### Functional Tests
- Pass: Correct behavior and outputs  
- Fail: Missing or incorrect functionality  

### Security Tests
- Pass: No sensitive data exposure  
- Fail: Any privacy violation  

### Integration Tests
- Pass: End-to-end workflow works  
- Fail: Broken pipeline  

### Database Tests
- Pass: Correct data storage/retrieval  
- Fail: Missing or incorrect data  

### Logging
- Pass: No patient identifiers in logs  
- Fail: Sensitive data exposed  