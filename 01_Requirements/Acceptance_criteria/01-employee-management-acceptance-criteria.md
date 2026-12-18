# Acceptance Criteria: Employee Management

**Module:** Employee Management (Horilla HRMS)
**Stories covered:** US-001, US-002, US-003, US-004, US-021, US-022, US-023, US-024
**Author:** Mo
**Date:** 15 December 2026
**Status:** Draft

## US-001 — Create employee record

### Feature Summary
> An HR Administrator creates a new employee record with identity, contact, personal and emergency details, so the employee exists in the system and can be found through search.

**User type:** HR Administrator
**Entry point:** Employee module → employee list → create new employee 

### Scenario 1: Happy Path — Create an employee with all details
- **Given** the HR Administrator is logged in and has opened the employee creation form
- **When** they complete the form (Basic Identity, Contact and Address, Personal Details, Emergency Contact) and save
- **Then** the employee record is created and saved

**Additional conditions:**
- After saving and refreshing, the new employee can be found through the employee list search.
- The profile shows the details that were entered.

### Scenario 2: Alternative Success — Optional fields left empty
- **Given** the HR Administrator has opened the employee creation form
- **When** they enter only the First Name (the only field marked required) and save
- **Then** the record is created without errors
- **And** the employee can be found through search after saving and refreshing

### Scenario 3: Error — Save without First Name
- **Given** the form has other fields filled in but First Name is empty
- **When** the administrator attempts to save
- **Then** the system does not create the record and indicates that First Name is required

**Error message copy:** "[]"

### Scenario 6: Edge Case — Invalid photo
- **Given** the administrator uploads a photo over 5 MB or in an unsupported format
- **When** they attempt to save
- **Then** []

### Business Rules
- [ ] First Name is required; all other fields are optional.
- [ ] Photo must be JPG, PNG or SVG, maximum 5 MB.
- [ ] A saved employee must be findable through the employee list search after a refresh.

### Out of Scope
- Editing, archiving, deleting, invitations, password reset, and non-administrator roles.

## US-002 — View employee profile

### Feature Summary
> An HR Administrator opens an employee's profile from the employee list and switches between its sections to see all of the employee's details in one place.

**User type:** HR Administrator
**Entry point:** Employee list → select an employee 

### Scenario 1: Happy Path — Open a profile and switch sections
- **Given** the HR Administrator is logged in and has opened the employee list 
- **When** they select and click on a single employee to open their profile 
- **Then** the employee's profile opens and shows its sections: About, Work Type & Shift, Groups & Permissions, Note, Documents, Mail Log, History, Scheduled Interviews, Leave, Performance, Onboarding, Asset, Attendance, Penalty Account, Payroll, Allowance & Deduction, Bonus Points and Projects

### Scenario 2: Alternative Success — Profile of a minimally filled employee
- **Given** an employee was created with only a Name
- **When** the administrator opens their profile
- **Then** the profile opens and the empty details are
- shown as empty on the about section  which are grouped ito personal,work and bank information

### Scenario 3: Error / Failure State
- No failure behaviour was captured. 

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.** The Groups & Permissions section exists on the profile, but access rules for other roles were not tested.

## US-003 — Edit employee information

### Feature Summary
> An HR Administrator edits an employee's details so the record stays accurate, and the changes remain after saving and refreshing.

**User type:** HR Administrator
**Entry point:** Employee list or profile → edit

### Scenario 1: Happy Path — Edit and save
- **Given** the HR Administrator has opened an employee's edit form
- **When** they change one or more details and save
- **Then** the changes are saved
- **And** the changes are still visible after refreshing the employee list

**Additional conditions:**
- The edit form uses the same general fields as employee creation.

### Scenario 2: Alternative Success — Change a single field
- **Given** the edit form is open
- **When** the administrator changes one field only and saves
- **Then** only that field changes and all other details stay the same **[To confirm]**

### Scenario 3: Error — Remove First Name and save
- **Given** the edit form is open
- **When** the administrator clears First Name and saves
- **Then** [To confirm: the system blocks the save and indicates First Name is required, as on the creation form]

**Error message copy:** "[To confirm]"

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**

---

## US-003 — Edit employee information

### Feature Summary
> An HR Administrator edits an employee's details so the record stays accurate, and the changes remain after saving and refreshing.

**User type:** HR Administrator
**Entry point:** Employee list or profile → edit

### Scenario 1: Happy Path — Edit and save
- **Given** the HR Administrator has opened an employee's edit form
- **When** they change one or more details and save
- **Then** the changes are saved
- **And** the changes are still visible after refreshing the employee list

**Additional conditions:**
- The edit form uses the same general fields as employee creation.

### Scenario 2: Alternative Success — Change a single field
- **Given** the edit form is open
- **When** the administrator changes one field only and saves
- **Then** only that field changes and all other details stay the same 

### Scenario 3: Error — Remove First Name and save
- **Given** the edit form is open
- **When** the administrator clears First Name and saves
- **Then** the system blocks the save and indicates First Name is required, as on the creation form

**Error message copy:** "fill in this field"

### Scenario 4: Permission / Role Boundary
**Status: cannot be established 

---

## US-004 — Search for employees

### Feature Summary
> An HR Administrator searches for an employee by name and narrows results with filters, so a particular employee can be found fast.

**User type:** HR Administrator
**Entry point:** Employee list → search bar and filters

### Scenario 1: Happy Path — Search by name
- **Given** the employee list contains employees
- **When** the administrator types an employee's name in the search bar
- **Then** the list shows the matching employee

### Scenario 2: Alternative Success — Filter with multiple criteria
- **Given** the employee list is open
- **When** the administrator adds one or more filters (Company, Reporting Manager, Department, Job Position, Shift, Active Status, Badge ID, Groups and Permissions)
- **Then** the list shows only employees matching all the selected filters

**Additional conditions:**
- Multiple filters can be added together.

### Scenario 3: Error — No matching employee
- **Given** the employee list is open
- **When** the administrator searches for a name that does not exist
- **Then** no employees are listed

### Scenario 4: Permission / Role Boundary
**Status: cannot be established***

## US-005 — Reset employee password

### Feature Summary
> An HR Administrator resets an employee's password so the employee can regain access to their account.

**User type:** HR Administrator
**Entry point:** Employee list (also available from the attendance area)

### Scenario 1: Happy Path — Reset a password
- **Given** the HR Administrator has selected an employee
- **When** they reset that employee's password
- **Then** the password is reset, you are given the new password

### Scenario 2: Alternative Success — Reset from the attendance area
- **Given** the administrator is in the attendance area
- **When** they use the reset password action for an employee
- **Then** the result is the same as resetting from the employee list

### Scenario 3: Error / Failure State
- **Given** the reset depends on email delivery 
- **When** the mail server is not configured
- **Then** mail-server error appears

### Scenario 4: Permission / Role Boundary
**Status: cannot be established***

## US-006 — Archive employee record

### Feature Summary
> An HR Administrator archives an employee record after reassigning their roles, so former employees no longer appear as active without losing their data.

**User type:** HR Administrator
**Entry point:** Employee list → archive action

### Scenario 1: Happy Path — Archive an employee
- **Given** the employee has no assigned roles left
- **When** the administrator archives the employee
- **Then** the employee is archived

### Scenario 2: Alternative Success — Reassign roles, then archive
- **Given** the employee has assigned roles
- **When** the administrator reassigns those roles and then archives the employee
- **Then** the employee is archived

### Scenario 3: Error — Archive without reassigning roles
- **Given** the employee still has assigned roles
- **When** the administrator attempts to archive without reassigning them
- **Then** the system prevents archiving and tells the administrator to reassign roles first

### Scenario 4: Permission / Role Boundary
**Status: cannot be established

## US-007 — Delete employee record

### Feature Summary
> An HR Administrator deletes an employee record after completing three confirmations, so removal is deliberate and not accidental.

**User type:** HR Administrator
**Entry point:** Employee list → delete action

### Scenario 1: Happy Path — Delete with all confirmations
- **Given** the administrator has chosen to delete an employee
- **When** they complete all three confirmations: deletion cannot be reversed, manual action was taken for protected records, and related/protected records are confirmed for deletion
- **Then** the employee record is deleted

### Scenario 2: Alternative Success
**No second valid path was captured.

### Scenario 3: Error — Confirmations not completed
- **Given** the delete dialog is open
- **When** the administrator does not complete all three confirmations
- **Then** the delete cannot proceed and the record stays

### Scenario 4: Permission / Role Boundary
**Status: cannot be established***

### Scenario 5: Edge Case — Data remaining after deletion
- **Given** an employee has been deleted
- **When** the administrator views the employee table
- **Then** some information remains visible: name, badge ID, phone and email


**Testing note:** This observed behaviour may be a defect or a data-retention design.

## US-008 — Send employee invitation

### Feature Summary
> An HR Administrator sends an invitation to an employee so they can be onboarded onto the system.

**User type:** HR Administrator
**Entry point:** Employee list (also available from the attendance area)

### Scenario 1: Happy Path — Invitation sent
- **Given** the HR Administrator has selected an employee and the mail server is configured
- **When** they send the invitation
- **Then** the invitation is sent to the employee's email

 **Testing note:** In the demo this attempt produced a mail-server configuration error, so the happy path could not be observed.

 ### Scenario 2: Error — Mail server not configured
- **Given** the mail server is not configured (as in the demo)
- **When** the administrator sends an invitation
- **Then** the system shows a mail-server configuration error and no invitation is sent

### Scenario 3: Permission / Role Boundary
**Status: cannot be established***
