# Table of Contents

1. Introduction  
2. System Architecture  
3. Technologies and Services  
4. Prerequisites  
5. Project Setup  
   5.1 Obtain the Project  
   5.2 Python Environment Setup  
   5.3 MongoDB Setup  
   5.4 Environment Variables Configuration  
   5.5 Optional Dependencies  
6. Database Initialization  
7. Running the Application  
   7.1 Backend Server  
   7.2 Frontend Server  
8. Testing the Application  
   8.1 Functional Testing Flow  
   8.2 API Testing  
9. External Service Configuration  
10. File Processing Workflow  
11. Access Control Model  
12. Supported File Types  
13. Troubleshooting  
14. Setup Verification Checklist  
15. Wiki URL  

---

# 1. Introduction

MultiMed Fusion is a full-stack medical document management system that enables secure interaction between doctors and patients. It provides controlled access to medical records and supports AI-based analysis of uploaded files.  
This documentation explains how a developer can set up, run, and continue development on the project without prior environment configuration.

---

# 2. System Architecture

The application follows a layered architecture:

- Frontend: User interface running on a Node-based development server  
- Backend: REST API built with Django and Django REST Framework  
- Database: MongoDB used for storing users, files, and processed data  
- Processing Layer: Handles file parsing, OCR, transcription, and embeddings  
- AI Layer: Optional Gemini API integration for question answering  

**Data flow:**

1. User authentication  
2. Access control validation  
3. File upload and storage  
4. File processing and indexing  
5. Query and response generation  

---

# 3. Technologies and Services

### Backend
- Python 3.10+  
- Django  
- Django REST Framework  
- JWT Authentication  

### Frontend
- Node.js 24+  
- npm  

### Database
- MongoDB  

### File Processing
- PDF and DOCX parsing libraries  
- Tesseract OCR (image processing)  
- Audio transcription tools  

### AI Integration
- Gemini API (optional)  

---

# 4. Prerequisites

Ensure the following are installed:

- Python ≥ 3.10  
- Node.js ≥ 24  
- MongoDB  
- pip  
- npm  

**Optional:**
- Tesseract OCR  
- Gemini API key  

---

# 5. Project Setup

## 5.1 Obtain the Project

Download or clone the project files and place them on the local machine.

## 5.2 Python Environment Setup

Create a virtual environment:
python -m venv venv


Activate:

- Windows:

venv\Scripts\activate


- macOS/Linux:

source venv/bin/activate


Install dependencies:


pip install -r requirements.txt


## 5.3 MongoDB Setup

Start MongoDB locally:


mongod


Or configure a remote MongoDB instance.

## 5.4 Environment Variables Configuration

Create a `.env` file:


DJANGO_SECRET_KEY=your_secret_key
DJANGO_DEBUG=True
MONGODB_URI=mongodb://localhost:27017/
MONGODB_NAME=multimed_db
GEMINI_API_KEY=your_api_key_optional


Key details:

- Replace database URI with your own instance  
- Use your own Gemini API key  
- Keep this file private  

## 5.5 Optional Dependencies

### Tesseract OCR

Install for image text extraction:

- macOS:

brew install tesseract


- Linux:

sudo apt install tesseract-ocr


- Windows:
Install and add to PATH  

---

# 6. Database Initialization

Run migrations:


python manage.py migrate


---

# 7. Running the Application

## 7.1 Backend Server


python manage.py runserver


Access:

http://127.0.0.1:8000/


## 7.2 Frontend Server


cd frontend
npm install
npm run dev


---

# 8. Testing the Application

## 8.1 Functional Testing Flow

1. Create accounts (doctor and patient)  
2. Log in and obtain authentication token  
3. Doctor searches for patient  
4. Doctor requests access  
5. Patient approves request  
6. Upload files  
7. Run file analysis  
8. Submit AI query  

**Expected:**

- Files processed successfully  
- AI returns relevant output  

## 8.2 API Testing

Use Postman or curl:


Authorization: Bearer <token>


---

# 9. External Service Configuration

### MongoDB

Modify:
- MONGODB_URI  
- MONGODB_NAME  

### Gemini API

Modify:
- GEMINI_API_KEY  

Without Gemini:

- AI features disabled  
- Core system unaffected  

---

# 10. File Processing Workflow

1. File upload  
2. Type detection  
3. Text extraction  
4. Data cleaning  
5. Chunking  
6. Embedding generation  
7. Storage for search  

---

# 11. Access Control Model

### Roles

- Doctor  
- Patient  
- Admin  

### States

- Pending  
- Approved  
- Rejected  
- Revoked  

### Rules

- Access required before file operations  
- Patients control permissions  
- Revocation removes access  

---

# 12. Supported File Types

- PDF  
- DOCX  
- TXT  
- PNG / JPG / JPEG  
- DICOM (.dcm)  
- MP3 / WAV  

---

# 13. Troubleshooting

### Server not starting

- Check environment variables  
- Verify Python version  

### Database errors

- Ensure MongoDB is running  
- Verify connection string  

### OCR not working

- Install Tesseract  

### AI not responding

- Check API key  
- Ensure files are processed  

---

# 14. Setup Verification Checklist

- Python installed  
- Node installed  
- MongoDB running  
- Virtual environment active  
- Dependencies installed  
- Environment variables set  
- Migrations complete  
- Backend running  
- Frontend running  
