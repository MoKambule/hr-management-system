# Software Requirements Specification

## For hr-management-system-qa

Version 1.1 
Prepared by Mokgethwa Kambule 
2026/12/14

# Table of Contents 
*****

## Revision History

| Name | Date | Reason for Changes | Version |
|------|------|-------------------|---------|
| Your name | 15 December 2026 | Initial creation of Employee Management acceptance criteria | 1.0 |
| Your name | 18 December 2026 | Updated and expanded references | 1.1 |

### 1. Introduction

#### 1.1 Document Purpose 

This document describes the identified functionality and requirements of the Horilla Human Resource Management System (HRMS) for a manual QA testing portfolio project.
to establish an understanding of the system's functionality and provide a foundation for subsequent test planning and testing activities.

#### 1.2 Product Scope

This project focuses on four HRMS modules from the perspective of an HR administrator :

1. Employee Management
2. Attendance Management
3. Leave Management
4. Payroll Management

#### 1.3 Definitions, Acronyms, and Abbreviations

Term   | Definition
*******|***********
RMS    | Human Resource Management System – software used to manage employee and HR activities.
QA     | Quality Assurance – activities performed to help ensure software quality.
SRS    | Software Requirements Specification – a document describing what a system is expected to do.
RTM    | Requirements Traceability Matrix – a document linking requirements to tests and other project documents.


RBAC   | Role-Based Access Control – permissions assigned according to a user's role

#### 1.4 References

srs template: https://github.com/jam01/SRS-Template/blob/master/srs-template-bare.md#1-introduction
demo: https://github.com/jam01/SRS-Template/blob/master/srs-template-bare.md#1-introduction

#### 1.5 Document Overview

This document describes the scope, product overview, identified functionality, constraints, and requirements of the Horilla HRMS modules selected for this QA project.
Application: Horilla HRMS
Environment: Horilla online HR demo
User access: Administrator account
Primary user observed: Adam Admin (HR Manager)

### 2. Product Overview

#### 2.1 Product Perspective

The HR admin can access employee and HR management functionality, including employee records , attendance, leave and payroll operations.

### 2.2 Product Functions

Horilla HRMS provides functionality for managing human resource activities.

The four areas included in this QA project are:

**Employee Management**
- Create and manage employee records.
- Search and filter employees.
- View and edit employee profiles.
- Archive and delete employee records.
- Manage employee-related information.

**Attendance Management**
- View attendance records.
- Filter attendance information.
- View monthly attendance summaries.
- Update attendance records.
- Configure time policies and attendance validation conditions.

**Leave Management**
- Create and manage leave requests.
- Approve and reject leave requests.
- Manage leave allocation requests.
- View and update leave balances.
- Configure restricted leave periods and public holidays.

**Payroll Management**
- Generate and view payslips.
- Manage employee loans and salary advances.
- Manage reimbursements and encashments.
- Manage employee contracts.
- Configure income tax information.

### 2.3 Product Constraints

- The project currently uses the Horilla online HRMS demonstration environment.
- Only administrator access is available through the provided demo credentials.
- Employee-side login and permissions cannot currently be independently investigated.
- Email and invitation functionality is affected by the demo's mail server configuration.
- The QA project is limited to Employee Management, Attendance, Leave Management and Payroll Management.

### 2.4 User Characteristics

**HR Administrator**

The HR administrator can access the administrative interface and manage employee records and HR activities.
The available demo account is identified as Adam Admin (HR Manager).

**Employee**

Employee-side access and functionality have not been independently verified because employee login credentials are not available in the demo environment.

### 2.5 Assumptions and Dependencies

- The Horilla online demonstration environment will be accessible during the requirements investigation.
- The available administrator account will be used for practical exploration.
- Some functionality may depend on system configuration, such as the mail server.
- Additional information may be obtained from the official Horilla documentation.
- Requirements that cannot be confirmed during exploration will be recorded for further investigation.


## 3. Requirements

### 3.1 External Interfaces

#### 3.1.1 User Interfaces

Horilla provides a web-based administrative interface.

The interface includes:
- Navigation menus.
- Employee lists and search filters.
- Employee profile pages.
- Attendance management screens.
- Leave management screens.
- Payroll management screens.
- Forms for creating and editing records.

#### 3.1.2 Hardware Interfaces


#### 3.1.3 Software Interfaces

Horilla is accessed through a web browser.

The application also has email-related functionality, including employee invitations and sending payslips. These functions depend on mail server configuration, which is not available in the current demo environment.


### 3.2 Functions

The main system functions covered by this project are:

1. Employee record management.
2. Employee search and filtering.
3. Attendance record management.
4. Monthly attendance summaries.
5. Leave request management.
6. Leave allocation and balance management.
7. Payroll and payslip generation.
8. Employee loan and salary advance management.
9. Reimbursement and encashment management.
10. Employee contract management.


### 3.3 Quality of Service

#### 3.3.1 Performance


#### 3.3.2 Security


#### 3.3.3 Reliability


#### 3.3.4 Availability


#### 3.3.5 Observability



### 3.4 Compliance



### 3.5 Design and Implementation

#### 3.5.1 Installation


#### 3.5.2 Build and Delivery


#### 3.5.3 Distribution


#### 3.5.4 Maintainability


#### 3.5.5 Reusability


#### 3.5.6 Portability


#### 3.5.7 Cost


#### 3.5.8 Deadline


#### 3.5.9 Proof of Concept


#### 3.5.10 Change Management



### 3.6 AI/ML

#### 3.6.1 Model Specification


#### 3.6.2 Data Management


#### 3.6.3 Guardrails


#### 3.6.4 Ethics


#### 3.6.5 Human-in-the-Loop


#### 3.6.6 Model Lifecycle and Operations



## 4. Verification

Requirements verification will be documented as the project progresses through its testing phases.

No verification results have been recorded yet.

| Requirement ID | Verification Method | Test/Artifact Link | Status | Evidence |
|---|---|---|---|---|
| | | | | |
| | | | | |


## 5. Appendixes

