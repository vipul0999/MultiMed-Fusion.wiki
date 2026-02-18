# Iteration Plan: Week 7

## 1. Tasks from the Previous Iteration Not Completed

### 1. Perform Integration Testing of Core Features

**Reason for Not Completing:**  
In Week 6, integration testing was started but not finished completely. Some parts of the system were tested individually, but the entire workflow was not checked from beginning to end in one continuous session. Because of limited time, the final full-system testing was moved to Week 7.

---

## 2. Tasks Moved to This Week (Week 7)

### 1. Complete Full Integration Testing of Core Features

**Assigned to:** Anil Panday  

**Description:**  
Anil will test the system as a complete process. This includes logging in, creating a patient record, editing patient details, uploading files, searching for patients, using pagination, and logging out. The goal is to confirm that all features work properly together and that there are no errors when moving between different parts of the system.

**Verification:**  
Anil will run the entire workflow from start to finish in one session. Each step must work correctly without system crashes, incorrect data, or unexpected behavior.

---

### 2. Implement Role-Based Access Control

**Assigned to:** Sai Srinivas Kanneganti  

**Description:**  
The system will support two types of users. Admin users will have permission to add, edit, delete, and view patient records. Standard users will only be able to view and search for patient records. The system must prevent users from performing actions that are not allowed for their role.

**Verification:**  
Sai will log in as an Admin and as a Standard User. He will show that Admin users can perform all actions, while Standard Users are restricted from editing or deleting records.

---

### 3. Add Audit Logging for Patient Record Actions

**Assigned to:** Charan Reddy Chilipireddy  

**Description:**  
An audit log will be added to track changes made to patient records. The system will record when a patient record is created, updated, or deleted. Each log entry will include the date, time, username, and the action performed.

**Verification:**  
Charan will create, update, and delete patient records and then display the audit log to confirm that all actions are recorded accurately.

---

### 4. Improve AI Result Display

**Assigned to:** Vipul Kale  

**Description:**  
The way AI results are shown after a file upload will be improved. The output will be organized into clear sections such as summary, extracted information, and classification results. This change will make the results easier to read without changing how the AI processes the file.

**Verification:**  
Vipul will upload a sample document and demonstrate that the AI output is displayed in a clear and structured format.

---

## 3. Task Assignments

| Team Member | Task | Verification Method |
|-------------|------|--------------------|
| Anil Panday | Complete Full Integration Testing | Run full workflow from login to logout without errors |
| Sai Srinivas Kanneganti | Implement Role-Based Access Control | Show different permissions for Admin and Standard User |
| Charan Reddy Chilipireddy | Add Audit Logging | Show correct log entries for record changes |
| Vipul Kale | Improve AI Result Display | Show organized AI output after file upload |

---

## 4. Verification Plan

### 1. Demonstration

Anil Panday will demonstrate the complete system workflow and confirm that all features operate correctly together.  

Sai Srinivas Kanneganti will demonstrate the difference between Admin and Standard User permissions.  

Charan Reddy Chilipireddy will demonstrate that all patient record actions are properly recorded in the audit log.  

Vipul Kale will demonstrate the improved layout of AI generated results after uploading a file.

---

### 2. Unit Testing

Anil will create and run unit tests for integration workflow, role-based access control, audit logging, and AI result formatting. Test results will be shown through successful test execution reports or screenshots showing that all test cases have been passed. Any issues found during testing will be fixed and tested again before final submission.

---

### 3. Documentation

Vipul will update the project wiki with a summary of completed work, screenshots of new features, and final testing results. Any issues faced during development and how they were resolved will also be recorded.

---

## Conclusion

In Week 7, the focus is on finishing full system testing and improving the application with better access control, action tracking, and clearer AI output presentation. By the end of this iteration, the system will be fully tested as a complete workflow and properly documented on the project wiki.
