# Project Purpose
The purpose of this project is to design and implement a database management system for a healthcare clinic that has the ability to track the full lifecycle of a patient visit. It will have the ability to track and manage system users, patients, appointments, visits, and lab tests. This is done using WinForms in C#.

## Members
Kenneth Dearman - kd00250@my.westga.edu\
Addison Hanner - ahanner2@my.westga.edu\
Azizah Blair - ablair6@my.westga.edu\
Jareth Batty - jbatty1@my.westga.edu\
link to our data base design: https://drive.google.com/file/d/1wJjfnvCcAxxlR6qiXTOxa5PZdnU8j5EZ/view?usp=sharing 

## Sprint 2 Times
| User Story | Task | Estimated Time (hours) | Actual Time (hours) | Assigned To |
|:---:|:---:|:---:|:---:|:---:|
| All stories (DB concern) | initial db tables | 2 | 1.5 | Kenneth |
| Login | model functionality | 4 | 2.5 | Kenneth |
| Login | controller functionality | 1 | 0.5 | Kenneth |
| Login | view functionality and session passing | 2 | 1 | Kenneth |
| Logout | view functionality | 1 | 0.5 | Kenneth |
| Login | fix case sensitivity bug | 1 | 0.5 | Kenneth |
| add/view/update nurse | added model functionality | 3 | 2 | Kenneth |
| add/view/update nurse | added controller functionality | 2 | 1 | Kenneth |
| add/view/update nurse | view functionality | 4 | 3 | Kenneth |
| add/view/update nurse | add validations for all fields and having to add username and password fields | 2 | 5 | Kenneth |
| add/view/update nurse | refactored and fixed validation errors mentioned in a pr change request | 1 | 3 | Kenneth |
| Register Patient | Add a register patient method to Patient Controller | 0.5 | 0.5 | Azizah |
| Register Patient | Add the add patient method to PatientDal class | 1.5 | 1 | Azizah |
| Register Patient | Add register patient button to landing page and add click functionality to open a patient registration form page | 2.5 | 3.5 | Azizah |
| Register Patient | Add PatientRegistrationForm and register page UI | 2 | 3 | Azizah |
| Register Patient | Add Input validation and State dropdown for register page | 0.5 | 1 | Azizah |
| Edit Patient | Create initial functional page | 3 | 3 | Jareth |
| Edit Patient | Fix empty throws and phone format | 1 | 0.5 | Jareth |
| Edit Patient | Fix optional conditions and DOB update | 1.5 | 2.5 | Jareth |
| Edit Patient | Fix loosen inputs and zip formatting | 0.5 | 0.5 | Jareth |
| All stories (DB concern) | Add some data into the db for testing purposes | 1 | 0.75 | Addison |
| Search for patient by criteria | Add the Patient model class | 0.5 | 0.5 | Addison |
| Search for patient by criteria | Add the PatientDal and DataHelper classes | 2 | 1.5 | Addison |
| Search for patient by criteria | Add the initial PatientController with methods for this related user story | 1.5 | 0.75 | Addison |
| Search for patient by criteria | Add PatientSearchForm and design the search page UI in the designer | 0.5 | 0.5 | Addison |
| Search for patient by criteria | Implement the code behind file for the PatientSearchForm | 2 | 2.5 | Addison |
| Search for patient by criteria | Make the search page reactive | 0.5 | 0.25 | Addison |
| Create an appointment | Add test data (doctors, specialties, and appointments) to the DB and test data file as well as a unique constraint for double booking | 1 | 0.75 | Addison |
| Create an appointment | Add the Doctor and Appointment model classes | 0.5 | 0.25 | Addison |
| Create an appointment | Add the Doctor and Appointment Dal classes | 1.5 | 1.25 | Addison |
| Create an appointment | Implement the AppointmentController class | 2 | 1 | Addison |
| Create an appointment | Add and implement the Appointment booking form and code behind | 3 | 2.5 | Addison |\


## Sprint 3 Times
| User Story | Task | Estimated Time (hours) | Actual Time (hours) | Assigned To |
|:---:|:---:|:---:|:---:|:---:|
| Register and edit patient | Add error labels to optional fields in register and edit patient | 1 | 2 | Kenneth |
| Start a visit | Implement model functionality for a new visit to be started off of an existing appointment | 1 | 2 | Kenneth |
| Start a visit | Implement controller functionality to add a new visit in the database based off of an existing appointment | 1 | 1.5 | Kenneth |
| Start a visit | Create and hookup the controls on the start visit form | 1 | 0.5 | Kenneth |
| Fixing position | Center all pages | 1 | 0.5 | Kenneth |
| Enter final diagnosis | Implement model functionality for entering final diagnosis | 1 | 1 | Kenneth |
| Enter final diagnosis | Implement controller functionality to enter a final diagnosis | 1 | 1 | Kenneth |
| Enter final diagnosis | Implement the view functionality for entering a final diagnosis | 2 | 2 | Kenneth |
| Edit Patient | Fix error display for edit patient | 1 | 1 | Jareth |
| Order lab tests | Implement the structure for ordering lab tests | 3 | 4.5 | Jareth |
| view/edit tests | Implement the means to view and edit existing lab tests | 4 | 5 | Jareth |
| Search for patient to show his/her appointment information | Add and test the test data for appointments | 0.5 | 0.5 | Addison |
| Search for patient to show his/her appointment information | Implement Appointment DAL, model, and controller for retrieving upcoming and past appointments | 1 | 1.5 | Addison |
| Search for patient to show his/her appointment information | Implement and connect the view layer for viewing past and upcoming appointments | 1.5 | 2 | Addison |
| Edit appointment if time has not passed | Update DAL to exclude the current editing appointment from booked times | 0.75 | 0.5 | Addison |
| Edit appointment if time has not passed | Implement controller logic for sharing validation and updating appointment | 2 | 1.5 | Addison |
| Edit appointment if time has not passed | Implement and connect the view layer including making a mode enum to determine the permissions between edit/view/create appointment | 2 | 2.5 | Addison |
| Search patients and view patients' visit information | Create the Visit model and the query for a patient's visits, with a controller method to fetch them | 3 | 3 | Azizah |
| Search patients and view patients' visit information | Build the View/Edit Visits form | 4 | 2.5 | Azizah |
| Search patients and view patients' visit information | Wire the View Visits button on Patient Actions to open the list | 0.5 | 0.5 | Azizah |
| Search patients and view patients' visit information | Show the visit details and recording nurse on the Visit Information page | 3 | 2 | Azizah |
| Search patients and view patients' visit information | Make the page read-only when a visit is finalized | 1 | 1 | Azizah |
| Enter routine checkup | Build the checkup form with vitals and symptoms fields, each labeled with its unit | 2 | 1.5 | Azizah |
| Enter routine checkup | Restrict typing: digits and one decimal point in decimal fields, digits only in whole-number fields | 1 | 1 | Azizah |
| Enter routine checkup | Validate live: a per-field error label, a TextChanged listener, all fields required, and Save enabled only when every field is valid | 3 | 2 | Azizah |
| Enter routine checkup | Validate on save: positive values, size limits, diastolic below systolic, symptoms required | 2 | 1 | Azizah |
| Enter routine checkup | Save the checkup to the visit table, recording the logged-in nurse and check time and skipping finalized visits | 3 | 2 | Azizah |

## Sprint 4 Times
| User Story | Task | Estimated Time (hours) | Actual Time (hours) | Assigned To |
|:---:|:---:|:---:|:---:|:---:|
| Edit/View Test | Finish the edit/view test functionality | 3 | 3 | Jareth |
| Edit/View Test | Add string based test and fixed selection issues | 1 | 1.5 | Jareth |
| Procedure | Add procedure and fix issues in prior implementation | 1 | 2.5 | Jareth |
| Debugging | Final system checks for bugs | 0.5 | 0.5 | Jareth |
| Procedure | Added stored procedure for finding/searching for a patient | 1.5 | 1 | Azizah |
| Issues | Resolved 3 assigned issues in program | 0.5 | 0.5 | Azizah |
| Issues | Resolved 2 assigned issues in program | 0.5 | 0.5 | Kenneth |
| Hashing passwords | Implemented functionality for storing hashed passwords | 2 | 2 | Kenneth |
| config file | Implemented functionality for a configuration file | 2 | 1 | Kenneth |
| Procedure | Implemented functionality for the create visit stored procedure | 2 | 1 | Kenneth |
| Procedure/Test Statistics | Implemented functionality for the get most performed tests procedure| 2 | 2 | Addison |
| Test Statistics | Implemented the model and Dal classes for test statistics| 1 | 1.5 | Addison |
| Test Statistics | Implemented the controller class for test statistics| 1 | .5 | Addison |
| Test Statistics | Implemented the form class for test statistics| 2 | 1.5 | Addison |
| Issues | Resolved 2 assigned issues in program | 2 | 2.5 | Addison |