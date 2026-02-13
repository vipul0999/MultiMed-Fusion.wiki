# Iteration Plan: Week 6

## 1. Tasks from the Previous Iteration Not Completed:

### 1. Create Logout Button

**Reason for Not Completing:**  
The logout feature was added, but it was not fully tested to confirm proper session termination and access control after logging out.

---

## 2. Tasks Moved to This Week (Week 6):

### 1. Complete and Verify Logout Functionality

**Assigned to:** Sai Srinivas Kanneganti  

**Description:**  
Ensure that when a user clicks the logout button, the session ends properly. After logging out, the user must not be able to access any protected pages unless they log in again.

**Verification:**  
Sai will log in, click logout, and then attempt to open a restricted page. The system must block access and require the user to log in again.

---

### 2. Perform Integration Testing of Core Features

**Assigned to:** Anil Panday  

**Description:**  
Test the complete system workflow, including login, adding a patient, editing patient details, uploading a file, searching for a patient, and logging out. Confirm that all features work together correctly without system errors.

**Verification:**  
Anil will demonstrate the full workflow from start to finish. Each step must run successfully without errors, crashes, or incorrect data.

---

### 3. Add Form Validation Testing for Patient Records

**Assigned to:** Charan Reddy Chilipireddy  

**Description:**  
Test patient forms to make sure required fields cannot be left empty, and incorrect data formats are rejected. The system should display clear validation messages for invalid input.

**Verification:**  
Charan will enter empty fields and incorrect data formats and demonstrate that the system prevents submission and shows proper error messages.

---

### 4. Add Page Navigation for Patient List

**Assigned to:** Vipul Kale  

**Description:**  
Show a fixed number of patient records on one screen (for example, 10 per page). Add Next and Previous buttons to allow users to move through the list when there are many records.

**Verification:**  
Vipul will demonstrate that only the fixed number of records appear at once and show that navigation buttons correctly display the remaining records.

---

## 3. Task Assignments:

| Team Member | Task | Verification Method |
|-------------|------|---------------------|
| Sai Srinivas Kanneganti | Complete and Verify Logout Functionality | Demonstrate session ending and restricted access |
| Anil Panday | Perform Integration Testing | Show full workflow running without errors |
| Charan Reddy Chilipireddy | Add Form Validation Testing | Demonstrate validation messages for invalid input |
| Vipul Kale | Add Page Navigation for Patient List | Demonstrate correct navigation through records |

---

## Verification Plan:

### 1. Demonstration:

Sai will show that logout ends the session and prevents access to protected pages.  

Anil will run the complete system workflow and confirm that all steps function correctly without errors.  

Charan will test patient forms using invalid data and show clear validation messages.  

Vipul will demonstrate that the patient list limits records per screen, and that navigation works properly.

---

### 2. Unit Testing:

Anil will write and run unit tests for the logout feature, patient form validation, and patient list navigation. Test results must show all tests passing, and any failures must be fixed and retested.

---

### 3. Documentation:

Vipul will update the project wiki with a short summary of what was completed, screenshots of the working features, and the final testing results. Any issues found and how they were resolved will also be recorded.

---

## Conclusion:

This iteration focuses on improving system stability and usability. Logout security will be fully verified, core features will be tested together to confirm smooth operation, form validation will improve data accuracy, and patient list navigation will make the dashboard easier to manage. All work will be completed, tested, and documented clearly on the project wiki.
