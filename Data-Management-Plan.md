# Data Management Plan

## Data Summary

The MultiMed-Fusion project will process various medical data types. The following is an analysis of the prominent data types we'll process:

### Patient Information

- **patient_id**: Unique id for each patient.
- **first_name, last_name**: Patient's first and last name.
- **Dob**: Date of birth.
- **Gender**: The patient’s gender.
- **Contact_info**: Patient's address, phone number, and email details.

We use this to distinguish patients and store their initial contact details.

### Doctor

- **Doctor_id**: Unique id for doctor.
- **First_name, Last_name**: Doctor’s first and last name.
- **Specialty**: Specialization of doctor.
- **Contact_info**: Doctor’s address, phone number, and email details.
- **Hospital_affiliation**: Doctor’s hospital.

### Medical Files

- **file_id**: Unique identifier for each medical file.
- **file_type**: Type of file (e.g., medical report, picture, or sound).
- **file_name**: File name given to the file.
- **file_size**: File size.
- **patient_id**: Links the file to the specific patient.
- **file_data**: Data in the file (e.g., text within reports or image data for photographs).

We maintain different types of medical files to possess complete health records for every patient.

### AI-Generated Summaries

- **summary_id**: Unique summary ID for every AI-generated summary.
- **file_id**: References the medical file that the summary describes.
- **summary_text**: AI-generated summary of the medical file.
- **generation_date**: Date when the summary was generated.

AI summaries are a convenient means to browse through key information in a patient's medical history.

### Audit Logs (Activity Tracking System)

- **log_id**: Unique log ID for every log entry.
- **user_id**: ID of the user who initiated the action.
- **action_type**: Defines the action (viewing, modifying, or deleting a record).
- **timestamp**: The exact time the action was performed.
- **affected_data**: Indicates what data was read or modified.

Audit logs facilitate security and accountability in the system.

## Entity-Relationship Diagram (ERD)

To better understand the way each of the different data elements is related to the others, we will create an Entity-Relationship Diagram (ERD). This will help visualize the relationships between different data entities.

### Entities

- **Patient**: Stores most critical patient information, including name and contact details.
- **MedicalFile**: Stores the medical records of the patient (reports, images, and audio).
- **Summary**: Automatically created summaries by AI providing descriptions of medical files.
- **AuditLog**: Records all system events (data change and access).
- **Doctor**: Doctor will access to summary files and will give his diagnosis.

### Relationships

- A **Patient** can have several **MedicalFiles**.
- A **MedicalFile** can have several **Summaries** associated with it.
- **AuditLogs** track activity on **Patient**, **MedicalFile**, and **Summary** data.

The ERD will provide a graphical description of how each and every one of the data elements are connected, either via a static relational database or dynamic NoSQL approach.

![ER Diagram](https://github.com/user-attachments/assets/63e659d0-eb9f-4a55-8961-ceae912bac63)


## Security Plan

MultiMed-Fusion is concerned with patient data security. Below is the plan to ensure that the data remains secure:

### Access Control:

- **Role-Based Access Control (RBAC)**: Users shall be assigned roles (e.g., admin, clinician) with different levels of access based on their responsibilities.

### Authentication:

- Users shall need **Multi-Factor Authentication (MFA)** to gain access to the system, thereby ensuring access to sensitive data is safe.

### Data Encryption:

- **At Rest**: All sensitive data will be encrypted when stored on servers, using strong encryption methods.
- **In Transit**: In-transit data over the internet will be encrypted with TLS such that it cannot be intercepted during transit.

### Backup and Redundancy:

- Data will be routinely backed up. Such backups will be encrypted and kept in a location other than one place to provide data recoverability in case of failure.

### Compliance with HIPAA:

- We will follow HIPAA guidelines to safeguard patient data and process it securely, as demanded by health information privacy law.

### Audit Logging:

- Any action in the system will be logged. Who was doing what to which data and when will be logged with complete transparency and security.

## Mapping of Functional Requirements

This is how the functional features of the system are mapped to the storage elements:

- **Functional Requirement**: Data Storage Component
  - **Store and maintain patient details**: Patient Table
  - **Store medical files (e.g., images, reports)**: MedicalFile Table
  - **Generate AI summaries of medical files**: Summary Table
  - **Store system activity in audit logs**: AuditLog Table
  - **Store files securely with encryption**: MedicalFile Table (encrypted)

These are the aspects that ensure all system operations are accommodated, and data is safely stored and in a well-arranged manner.

