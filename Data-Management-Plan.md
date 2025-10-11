## 1. Data Summary

The **MultiMed-Fusion** project will process various medical data types. Below is a summary of the key data types we will manage:

### Patient Information
- `patient_id`: Unique ID for each patient.
- `first_name`, `last_name`: Patient's first and last name.
- `dob`: Date of birth.
- `gender`: The patient’s gender.
- `contact_info`: Patient's address, phone number, and email details.

This data is used to distinguish patients and store their contact details.

### Medical Files
- `file_id`: Unique identifier for each medical file.
- `file_type`: Type of file (e.g., medical report, picture, or sound).
- `file_name`: Name of the file.
- `file_size`: File size.
- `patient_id`: Links the file to the specific patient.
- `file_data`: Content of the file (text in reports or image data for photos).

We maintain different types of medical files to create complete health records for every patient.

### AI-Generated Summaries
- `summary_id`: Unique ID for each AI-generated summary.
- `file_id`: References the medical file that the summary describes.
- `summary_text`: AI-generated summary of the medical file.
- `generation_date`: Date the summary was generated.

These summaries provide an overview of key information in a patient’s medical history.

### Audit Logs (Activity Tracking System)
- `log_id`: Unique log ID for each entry.
- `user_id`: ID of the user who initiated the action.
- `action_type`: Action performed (viewing, modifying, or deleting a record).
- `timestamp`: Exact time the action was performed.
- `affected_data`: Data that was read or modified.

Audit logs are critical for system security and accountability.

## 2. ER Diagram (Entity-Relationship Diagram)

We will visualize the relationships between various data entities through an Entity-Relationship Diagram (ERD). The ERD will show how data entities are connected.

### Entities:
- **Patient**: Stores patient information such as name and contact details.
- **MedicalFile**: Stores medical files (reports, images, audio).
- **Summary**: AI-generated summaries of medical files.
- **AuditLog**: Logs all actions related to data (access and modifications).
- **Doctor**: Access to medical summaries and provides diagnoses.

### Relationships:
- A **Patient** can have multiple **MedicalFiles**.
- A **MedicalFile** can have multiple **Summaries**.
- **AuditLogs** track activities related to **Patient**, **MedicalFile**, and **Summary** data.

The ERD will illustrate how the system’s data is organized and connected.

![ER Diagram](https://github.com/user-attachments/assets/1ffa4927-120d-4c56-81d7-ec9ae5688c07)

## 3. Security Plan

To ensure the security of patient data, we have developed the following security measures:

### Access Control:
- **Role-Based Access Control (RBAC)**: Users are assigned roles such as admin or clinician, each with different access levels.
- **Multi-Factor Authentication (MFA)**: To access sensitive data, users must authenticate through multiple steps for enhanced security.

### Data Encryption:
- **At Rest**: All sensitive data will be encrypted on the servers.
- **In Transit**: Data transmitted over the internet will be encrypted using TLS to prevent interception.

### Backup and Redundancy:
- Regular backups of data will be performed and stored in separate locations to ensure recoverability.

### Compliance:
- The system complies with **HIPAA** to ensure the protection of patient data.

### Audit Logging:
- Every action in the system will be logged for transparency and security.

## 4. Mapping of Functional Requirements

The system's functional features are mapped to the storage elements as follows:

| **Functional Requirement**                            | **Data Storage Component** |
|--------------------------------------------------------|----------------------------|
| Store and maintain patient details                     | `Patient` Table            |
| Store medical files (e.g., images, reports)            | `MedicalFile` Table        |
| Generate AI summaries of medical files                 | `Summary` Table            |
| Store system activity in audit logs                    | `AuditLog` Table           |
| Store files securely with encryption                   | `MedicalFile` Table (encrypted) |

This mapping ensures that all system operations are supported and data is stored securely.

