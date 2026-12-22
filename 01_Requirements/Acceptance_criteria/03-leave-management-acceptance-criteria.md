# Acceptance Criteria: Leave Management

**Module:** Leave Management (Horilla HRMS)
**Stories covered:** US-014, US-015, US-016, US-017, US-018, US-019, US-020
**Author:** Mokgethwa Kambule
**Date:** 22 December 2026
**Status:** Draft

## US-014 — Approve or reject leave requests

### Feature Summary
> An HR Administrator views employees' leave requests and approves or rejects the pending ones, so employees get a timely decision.

**User type:** HR Administrator
**Entry point:** Leave module → leave requests

### Scenario 1: Happy Path — Approve a pending request
- **Given** the HR Administrator is viewing leave requests and an employee's request is Pending
- **When** they approve the request
- **Then** the request status changes to Approved

**Additional conditions:**
- Requests show one of three statuses: Approved, Rejected or Pending.

### Scenario 2: Alternative Success — Reject a pending request
- **Given** an employee's leave request is Pending
- **When** the administrator rejects it
- **Then** the request status changes to Rejected

### Scenario 3: Error / Failure State
**No failure behaviour was captured 

### Scenario 4: Permission / Role Boundary
**Status: cannot be established**

### Scenario 5: Edge Case — Apply a penalty
- **Given** an employee's leave request is displayed
- **When** the administrator applies a penalty (Leave Type, Deduct Leave, Deduct From Carryforward, Penalty Amount)
- **Then** the penalty is applied to the request 


## US-015 — Cancel my leave request

### Feature Summary
> An HR Administrator cancels their own approved leave while it is still upcoming, so their leave plans and balance stay correct.

**User type:** HR Administrator
**Entry point:** Leave module → my leave requests

### Scenario 1: Happy Path — Cancel upcoming approved leave
- **Given** the HR Administrator has an approved leave request whose date is still upcoming
- **When** they cancel it
- **Then** the leave request is cancelled

**Additional conditions:**
- The leave balance is restored 

### Scenario 2: Alternative Success
**No second valid path was captured**
### Scenario 3: Error — Cancel past leave
- **Given** the administrator has an approved leave request whose date has already passed
- **When** they try to cancel it
- **Then** the system does not allow the cancellation

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-016 — Manage employee leave balances

### Feature Summary
> An HR Administrator views an employee's leave balance and assigns leave to them, so their available days are correct.

**User type:** HR Administrator
**Entry point:** Leave module → leave balances

### Scenario 1: Happy Path — View a balance and assign leave
- **Given** the HR Administrator is viewing employee leave balances
- **When** they view an employee's balance and assign leave to that employee
- **Then** the employee's available leave days are updated

**Additional conditions:**
- Leave information includes available days and carry-forward balances.

### Scenario 2: Alternative Success — Update days or view the ledger
- **Given** an employee's leave balance is displayed
- **When** the administrator updates the available leave days, or opens the leave ledger
- **Then** the updated days are shown, or the ledger of leave movements is displayed

### Scenario 3: Error / Failure State
**No failure behaviour was captured**

## US-017 — Create public holiday

### Feature Summary
> An HR Administrator creates a public holiday so it is recognised company-wide and isn't counted as employee leave.

**User type:** HR Administrator
**Entry point:** Leave module → configuration → public holidays

### Scenario 1: Happy Path — Create a public holiday
- **Given** the HR Administrator has opened the public holiday form
- **When** they enter the Holiday Name, Start Date and End Date, and save
- **Then** the public holiday is created

### Scenario 2: Alternative Success — Recurring holiday available to all
- **Given** the public holiday form is open
- **When** the administrator sets Recurring and Available for All, selects a Company, and saves
- **Then** the holiday is saved as recurring and applies to all employees of that company 

### Scenario 3: Error — Required details missing
- **Given** the public holiday form is open
- **When** the administrator tries to save without the required details
- **Then** the system blocks the save and indicates what is missing, and which fields are required


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**


## US-018 — Create leave allocation request

### Feature Summary
> An HR Administrator creates a leave allocation request for an employee so additional leave days can be reviewed and approved or rejected.

**User type:** HR Administrator
**Entry point:** Leave module → leave allocation requests

### Scenario 1: Happy Path — Create with all fields
- **Given** the HR Administrator has opened the leave allocation request form
- **When** they enter the Leave Type, Employee and Requested Days, add an Attachment and a Description, and save
- **Then** the leave allocation request is created

### Scenario 2: Alternative Success — Optional fields left empty
- **Given** the form is open
- **When** the administrator enters only the required fields (Leave Type, Employee, Requested Days) and saves
- **Then** the request is created without errors

### Scenario 3: Error — Required field missing
- **Given** the form is open
- **When** the administrator tries to save without a Leave Type, Employee or Requested Days
- **Then** the system does not create the request and indicates which required field is missing



### Scenario 4: Permission / Role Boundary
**Status: cannot be established**

### Scenario 5: Edge Case — Review the request
- **Given** an allocation request exists
- **When** the administrator approves, rejects, edits or deletes it
- **Then** the request is updated accordingly **[To confirm: effect of approval on the employee's balance]**


## US-019 — Create restricted leave period

### Feature Summary
> An HR Administrator creates a restricted leave period for a department or job position so employees can't take leave during critical business periods.

**User type:** HR Administrator
**Entry point:** Leave module → configuration → restricted leave periods

### Scenario 1: Happy Path — Create a restricted period
- **Given** the HR Administrator has opened the restricted leave period form
- **When** they enter the Title, Start Date, End Date, Department, Job Position, Excluded Leave Types and Description, and save
- **Then** the restricted leave period is created

### Scenario 2: Alternative Success — Fewer details
- **Given** the form is open
- **When** the administrator completes only the required fields and saves **[To confirm: which fields are required]**
- **Then** the restricted period is created

### Scenario 3: Error — Required details missing
- **Given** the form is open
- **When** the administrator tries to save without the required details
- **Then** the system blocks the save and indicates what is missing



### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-020 — Configure leave approval conditions

### Feature Summary
> An HR Administrator configures approval conditions and adds approval managers per department so leave requests are routed to the right people.

**User type:** HR Administrator
**Entry point:** Leave module → configuration → approval conditions

### Scenario 1: Happy Path — Configure an approval condition
- **Given** the HR Administrator has opened the approval condition form
- **When** they select a Department, a Condition Field and an Approval Manager, and save
- **Then** the approval condition is saved

### Scenario 2: Alternative Success — Add managers to a condition
- **Given** an approval condition exists
- **When** the administrator adds additional managers to it
- **Then** the condition lists the added managers

**Additional conditions:**
- Multiple approval conditions can be configured.

### Scenario 3: Error — Required details missing
- **Given** the approval condition form is open
- **When** the administrator tries to save without the required details
- **Then** the system blocks the save and indicates what is missing



### Scenario 4: Permission / Role Boundary
**Status: cannot be established. The routing of requests to approval managers could not be verified from the employee side.
