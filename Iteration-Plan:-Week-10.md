# Iteration Plan: Week 10

## 1. Tasks from the Previous Iteration Plan Not Completed

### 1. Complete Full Integration Testing of Core Features

**Reason for Not Completing:**  
In Week 7, integration testing was started but it was not finished completely. Some features were tested separately, but the entire system workflow was not checked from beginning to end in one session. Because the team was also working on improving other parts of the system, there was not enough time to complete the full testing process. For this reason, the remaining testing work will continue in Week 10.

---

## 2. Tasks Moved to This Week (Week 10)

### 1. Complete Full Integration Testing of Core Features

**Assigned to:** Anil Panday  

**Description:**  
Anil will complete the integration testing of the system. This testing will include logging into the system, creating a patient record, updating patient information, uploading files, viewing AI results, searching for patient records, moving through the patient list pages, and logging out. The purpose is to confirm that all parts of the application work correctly when used together.

**Verification:**  
Anil will run the full workflow of the system using sample data. Every step must work correctly, and the system should not show errors or incorrect information during the process.

---

### 2. Add Patient Record Export Feature

**Assigned to:** Charan Reddy Chilipireddy  

**Description:**  
A new option will be added that allows users to export patient records as a PDF report. The report will contain basic patient details along with information about uploaded documents. This feature will help users save or share patient information when needed.

**Verification:**  
Charan will generate a PDF report from selected patient records and download it from the system to confirm that the report shows the correct information.

---

### 3. Add Notification After File Processing

**Assigned to:** Sai Srinivas Kanneganti  

**Description:**  
The system will show a message after a file is uploaded and processed. This message will tell the user whether the file was processed successfully or if there was a problem with the file.

**Verification:**  
Sai will upload a supported file and show that a success message appears after processing. He will also upload an unsupported file to show that the system displays an error message.

---

### 4. Create System Activity Dashboard

**Assigned to:** Vipul Kale  

**Description:**  
A simple dashboard will be added to display system activity. The dashboard will show information such as the total number of patient records, the number of uploaded files, and recent actions performed in the system.

**Verification:**  
Vipul will demonstrate the dashboard and confirm that the numbers change when new patient records are created or when files are uploaded.

---

## 3. Task Assignments

| Team Member | Task | Verification Method |
|-------------|------|---------------------|
| Anil Panday | Complete full integration testing | Demonstrate the system workflow from login to logout |
| Charan Reddy Chilipireddy | Add patient record export as PDF | Show successful generation and download of a patient report |
| Sai Srinivas Kanneganti | Add file processing notification | Demonstrate success and error messages after file upload |
| Vipul Kale | Create system activity dashboard | Show the dashboard displaying updated activity statistics |

---

## 4. Verification Plan

### 1. Demonstration

Anil Panday will demonstrate the complete workflow of the system to confirm that all features work together properly.

Charan Reddy Chilipireddy will generate and download a patient report to confirm that the export feature works.

Sai Srinivas Kanneganti will upload files and show both success and error notifications.

Vipul Kale will demonstrate the activity dashboard and confirm that system statistics update when new data is added.

---

### 2. Unit Testing

Basic unit tests will be used to check the new features including the patient report export, file processing notifications, dashboard statistics, and system integration workflow. Any issues found during testing will be fixed before the final review.

---

### 3. Documentation

Vipul Kale will update the project wiki with the Week 10 iteration plan. The documentation will include a short summary of completed tasks, screenshots of the working features, and the results from testing.

---

## Conclusion

In Week 10, the main focus is to finish the remaining integration testing and add a few useful improvements to the system. These improvements include exporting patient records as PDF reports, showing notifications after file processing, and adding a dashboard to display system activity. By completing these tasks, the application will be easier to monitor and will function more reliably.