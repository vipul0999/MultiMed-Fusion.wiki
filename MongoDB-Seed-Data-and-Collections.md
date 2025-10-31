````markdown
# MongoDB Seed Data and Collections

---

## A. MongoDB Collections

### 1️ Users Collection
```python
users = {
    "id": int,            # Unique identifier
    "username": str,
    "email": str,
    "is_doctor": bool,    # True if user is a doctor
    "is_patient": bool    # True if user is a patient
}
````

### 2️ Patients Collection

```python
patients = {
    "patient_id": int,       # SAME as users.id
    "first_name": str,
    "last_name": str,
    "dob": "date",           # Date of birth
    "gender": str,           # Single character
    "contact_info": str      # Address, phone number, email
}
```

### 3️ Doctors Collection

```python
doctors = {
    "doctor_id": int,        # SAME as users.id
    "first_name": str,
    "last_name": str,
    "speciality": str,       # Field of specialization
    "contact_info": str,     # Address, phone, email
    "hospital_affiliation": str
}
```

### 4️ Medical Files Collection

```python
medical_files = {
    "file_id": int,          # Unique identifier
    "file_type": str,        # "pdf", "image", or "audio"
    "file_name": str,        # File name
    "file_size": int,        # Size in bytes
    "patient_id": int,       # Reference to patients.patient_id (users.id)
    "doctor_id": int,        # Reference to doctors.doctor_id (users.id)
    "file_path": str         # Local path to the file
}
```

### 5️ AI Summaries Collection

```python
ai_summaries = {
    "summary_id": int,        # Unique summary ID
    "file_id": int,           # Reference to medical_files.file_id
    "summary_text": str,      # AI-generated summary
    "generation_date": "date"
}
```

### 6️ Audit Logs Collection

```python
audit_logs = {
    "log_id": int,            # Unique log ID
    "user_id": int,           # Reference to users.id
    "action_type": str,       # "view", "modify", "delete"
    "timestamp": "datetime",  # Exact time of action
    "affected_data": str      # Data affected (e.g., "medical_files:123")
}
```

### 7️ Vectors Collection

```python
vectors = {
    "vector_id": int,           # Unique identifier
    "file_id": int,             # Reference to medical_files.file_id
    "patient_id": int,          # SAME as users.id
    "doctor_id": int,           # SAME as users.id
    "vector_data": list[float], # Numeric embedding vector
    "chunk_text": str           # Optional extracted text from the file
}
```

**Note:** File naming convention: `doctorId-patientId.extension`

---

## B. Seed Data

### 1. users.json

```json
[
  {"id": 1, "username": "dr_smith", "email": "dr.smith@example.com", "is_doctor": true, "is_patient": false},
  {"id": 2, "username": "john_doe", "email": "john.doe@example.com", "is_doctor": false, "is_patient": true},
  {"id": 3, "username": "dr_adams", "email": "dr.adams@example.com", "is_doctor": true, "is_patient": false},
  {"id": 4, "username": "jane_doe", "email": "jane.doe@example.com", "is_doctor": false, "is_patient": true},
  {"id": 5, "username": "dr_williams", "email": "dr.williams@example.com", "is_doctor": true, "is_patient": false},
  {"id": 6, "username": "michael_smith", "email": "michael.smith@example.com", "is_doctor": false, "is_patient": true},
  {"id": 7, "username": "dr_johnson", "email": "dr.johnson@example.com", "is_doctor": true, "is_patient": false},
  {"id": 8, "username": "linda_jones", "email": "linda.jones@example.com", "is_doctor": false, "is_patient": true},
  {"id": 9, "username": "dr_brown", "email": "dr.brown@example.com", "is_doctor": true, "is_patient": false},
  {"id": 10, "username": "robert_davis", "email": "robert.davis@example.com", "is_doctor": false, "is_patient": true}
]
```

### 2. patients.json

```json
[
  {"patient_id": 2, "first_name": "John", "last_name": "Doe", "dob": "1980-05-15", "gender": "M", "contact_info": "123 Main St, 555-1234, john.doe@example.com"},
  {"patient_id": 4, "first_name": "Jane", "last_name": "Doe", "dob": "1990-08-20", "gender": "F", "contact_info": "456 Elm St, 555-5678, jane.doe@example.com"},
  {"patient_id": 6, "first_name": "Michael", "last_name": "Smith", "dob": "1975-12-10", "gender": "M", "contact_info": "789 Maple St, 555-9876, michael.smith@example.com"},
  {"patient_id": 8, "first_name": "Linda", "last_name": "Jones", "dob": "1985-03-25", "gender": "F", "contact_info": "321 Oak St, 555-6543, linda.jones@example.com"},
  {"patient_id": 10, "first_name": "Robert", "last_name": "Davis", "dob": "1992-07-17", "gender": "M", "contact_info": "654 Pine St, 555-4321, robert.davis@example.com"}
]
```

### 3. doctors.json

```json
[
  {"doctor_id": 1, "first_name": "Alice", "last_name": "Smith", "speciality": "Cardiology", "contact_info": "789 Oak St, 555-1111, dr.smith@example.com", "hospital_affiliation": "City Hospital"},
  {"doctor_id": 3, "first_name": "Bob", "last_name": "Adams", "speciality": "Radiology", "contact_info": "321 Pine St, 555-2222, dr.adams@example.com", "hospital_affiliation": "County Hospital"},
  {"doctor_id": 5, "first_name": "Carol", "last_name": "Williams", "speciality": "Neurology", "contact_info": "555 Birch St, 555-3333, dr.williams@example.com", "hospital_affiliation": "General Hospital"},
  {"doctor_id": 7, "first_name": "David", "last_name": "Johnson", "speciality": "Orthopedics", "contact_info": "888 Cedar St, 555-4444, dr.johnson@example.com", "hospital_affiliation": "City Hospital"},
  {"doctor_id": 9, "first_name": "Emily", "last_name": "Brown", "speciality": "Pediatrics", "contact_info": "111 Spruce St, 555-5555, dr.brown@example.com", "hospital_affiliation": "County Hospital"}
]
```

### 4. medical_files.json

```json
[
  {"file_id": 101, "file_type": "pdf", "file_name": "1-2.pdf", "file_size": 250000, "patient_id": 2, "doctor_id": 1, "file_path": "root/pdfs/1-2.pdf"},
  {"file_id": 102, "file_type": "image", "file_name": "3-4.dcm", "file_size": 1500000, "patient_id": 4, "doctor_id": 3, "file_path": "root/images/3-4.dcm"},
  {"file_id": 103, "file_type": "audio", "file_name": "1-2.wav", "file_size": 500000, "patient_id": 2, "doctor_id": 1, "file_path": "root/audio/1-2.wav"},
  {"file_id": 104, "file_type": "pdf", "file_name": "5-6.pdf", "file_size": 300000, "patient_id": 6, "doctor_id": 5, "file_path": "root/pdfs/5-6.pdf"},
  {"file_id": 105, "file_type": "image", "file_name": "7-8.png", "file_size": 1200000, "patient_id": 8, "doctor_id": 7, "file_path": "root/images/7-8.png"},
  {"file_id": 106, "file_type": "audio", "file_name": "9-10.wav", "file_size": 450000, "patient_id": 10, "doctor_id": 9, "file_path": "root/audio/9-10.wav"}
]
```

### 5. ai_summaries.json

```json
[
  {"summary_id": 201, "file_id": 101, "summary_text": "Patient exhibits mild symptoms of hypertension.", "generation_date": "2025-10-31"},
  {"summary_id": 202, "file_id": 102, "summary_text": "CT scan shows no abnormal lesions.", "generation_date": "2025-10-31"},
  {"summary_id": 203, "file_id": 104, "summary_text": "MRI indicates normal brain activity.", "generation_date": "2025-10-31"},
  {"summary_id": 204, "file_id": 105, "summary_text": "X-ray shows fracture healing properly.", "generation_date": "2025-10-31"}
]
```

### 6. vectors.json

```json
[
  {"vector_id": 301, "file_id": 101, "patient_id": 2, "doctor_id": 1, "vector_data": [0.12, 0.43, 0.56], "chunk_text": "Patient exhibits mild symptoms of hypertension."},
  {"vector_id": 302, "file_id": 102, "patient_id": 4, "doctor_id": 3, "vector_data": [0.87, 0.23, 0.45], "chunk_text": "CT scan shows no abnormal lesions."},
  {"vector_id": 303, "file_id": 103, "patient_id": 2, "doctor_id": 1, "vector_data": [0.33, 0.44, 0.22], "chunk_text": "Heart sounds normal."},
  {"vector_id": 304, "file_id": 104, "patient_id": 6, "doctor_id": 5, "vector_data": [0.56, 0.78, 0.12], "chunk_text": "MRI indicates normal brain activity."},
  {"vector_id": 305, "file_id": 105, "patient_id": 8, "doctor_id": 7, "vector_data": [0.44, 0.66, 0.55], "chunk_text": "X-ray shows fracture healing properly."},
  {"vector_id": 306, "file_id": 106, "patient_id": 10, "doctor_id": 9, "vector_data": [0.11, 0.22, 0.33], "chunk_text": "Audio shows normal heart rhythm."}
]
```

### 7. audit_logs.json

```json
[
  {"log_id": 401, "user_id": 1, "action_type": "view", "timestamp": "2025-10-31T09:00:00", "affected_data": "medical_files:101"},
  {"log_id": 402, "user_id": 2, "action_type": "view", "timestamp": "2025-10-31T09:10:00", "affected_data": "ai_summaries:201"},
  {"log_id": 403, "user_id": 3, "action_type": "modify", "timestamp": "2025-10-31T09:15:00", "affected_data": "vectors:302"},
  {"log_id": 404, "user_id": 5, "action_type": "view", "timestamp": "2025-10-31T09:20:00", "affected_data": "medical_files:104"}
]
```

---

## C. Importing Data Using `mongoimport` - Command Line

**MongoDB server version:** 8.2.1
`mongoimport` is the standard CLI tool for importing JSON files.

**Steps:**

1. Open terminal or command prompt.
2. Make sure MongoDB server is running (`mongod`).
3. Run import commands:

```bash
# Import users
mongoimport --db medical_db --collection users --file users.json --jsonArray --drop
# Import patients
mongoimport --db medical_db --collection patients --file patients.json --jsonArray --drop
# Import doctors
mongoimport --db medical_db --collection doctors --file doctors.json --jsonArray --drop
# Import medical_files
mongoimport --db medical_db --collection medical_files --file medical_files.json --jsonArray --drop
# Import AI summaries
mongoimport --db medical_db --collection ai_summaries --file ai_summaries.json --jsonArray --drop
# Import vectors
mongoimport --db medical_db --collection vectors --file vectors.json --jsonArray --drop
# Import audit_logs
mongoimport --db medical_db --collection audit_logs --file audit_logs.json --jsonArray --drop
```

**Notes:**

* `--jsonArray` → JSON file contains an array of documents.
* `--drop` → Drops the collection first (useful for replacing data).

The added data can be viewed via command line or gui interface.
