# Iteration Plan: Week 12

## 1. Tasks from the Previous Iteration Plan Not Completed

### 1. Complete Full Integration Testing of Core Features

- **Reason for Not Completing:** The team spent more time working on new features like dashboard updates and export options. Because of that, there was no time to run the entire system from start to finish in one go. As a result, full system testing is still not complete.

---

## 2. Tasks Moved to This Week (Week 12)

### 1. Complete Full Integration Testing of Core Features

- **Assigned to:** Anil Panday  
- **Description:** Run the complete system step by step in one continuous session using sample data. This includes logging in, checking user roles, adding and updating patient records, uploading files, viewing AI results, searching data, exporting records, checking dashboard updates, and logging out. The goal is to make sure everything works together without any issues.  
- **Verification:** Anil will walk through the full process from start to end. Each step must work correctly without errors or incorrect results.

---

### 2. Implement Advanced Search Filters

- **Assigned to:** Anil Panday  
- **Description:** Improve the search feature by adding filters like date range, document type, and patient status. This will make it easier to find specific records.  
- **Verification:** Anil will apply different filters and confirm that the results match the selected conditions.

---

### 3. Implement Data Encryption for Patient Records

- **Assigned to:** Sai Srinivas Kanneganti  
- **Description:** Add security by encrypting patient data before saving it in the database. This ensures that sensitive information is protected and only shown properly through the system when needed.  
- **Verification:** Sai will confirm that stored data is encrypted and can be correctly viewed through the application.

---

### 4. Implement System Error Logging

- **Assigned to:** Charan Reddy Chilipireddy  
- **Description:** Add a system to record errors whenever something goes wrong. Each error should include details like time, type of error, and where it happened. This will help in finding and fixing problems faster.  
- **Verification:** Charan will create sample errors and confirm that they are properly recorded in the logs.

---

### 5. Enhance Dashboard with Visual Analytics

- **Assigned to:** Vipul Kale  
- **Description:** Improve the dashboard by adding charts and graphs so users can easily understand system data such as number of patients, file uploads, and recent activities.  
- **Verification:** Vipul will present the dashboard and confirm that the data updates correctly when new information is added.

---

## 3. Task Assignments

| Team Member                     | Task                                      | Verification Method                              |
|--------------------------------|-------------------------------------------|--------------------------------------------------|
| Anil Panday                    | Complete Full Integration Testing          | Demonstrate full system workflow without errors  |
| Anil Panday                    | Implement Advanced Search Filters          | Show correct results using filters               |
| Sai Srinivas Kanneganti        | Implement Data Encryption                  | Show encrypted data and proper retrieval         |
| Charan Reddy Chilipireddy      | Implement Error Logging                    | Show logs capturing system errors                |
| Vipul Kale                     | Enhance Dashboard with Analytics           | Show dashboard with updated charts               |

---

## 4. Verification Plan

### 1. Demonstration

- Anil Panday will run the complete system from login to logout using sample data and confirm that all parts of the system work together properly.  
- Sai Srinivas Kanneganti will confirm that patient data is securely stored and accessed using encryption.  
- Charan Reddy Chilipireddy will generate test errors and confirm that they are recorded correctly in the system.  
- Vipul Kale will present the dashboard and confirm that charts and data updates when new information is added.

---

### 2. Unit Testing

Anil Panday will write and run unit tests for the main features, including the complete system workflow, data encryption, error logging, dashboard updates, and search filters. All tests must run successfully without failure. If any issues are found during testing, they will be fixed and tested again to ensure everything works correctly.

---

### 3. Documentation

Vipul Kale will update the project wiki with the Week 12 iteration plan. The documentation will include a clear summary of all completed tasks, screenshots of the implemented features, and final testing results. Any problems faced during development and how they were resolved will also be clearly explained.

---

## Conclusion

- In Week 12, the main focus is to complete full system testing and add important improvements. These include securing patient data, tracking system errors, improving search, and enhancing the dashboard. By completing these tasks, the system will become more secure, reliable, and easier to use.