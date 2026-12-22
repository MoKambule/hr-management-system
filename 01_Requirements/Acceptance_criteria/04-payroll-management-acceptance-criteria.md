# Acceptance Criteria: Payroll Management

**Module:** Payroll Management (Horilla HRMS)
**Stories covered:** US-021, US-022, US-023, US-024, US-025, US-026, US-027, US-028
**Author:** Mokgethwa Kambule 
**Date:** 22 December 2026
**Status:** Draft



## US-021 — View and download payslips

### Feature Summary
> An HR Administrator views employees' payslip records and downloads a payslip so it can be shared or filed.

**User type:** HR Administrator
**Entry point:** Payroll module → payslips

### Scenario 1: Happy Path — View and download a payslip
- **Given** the HR Administrator is logged in and payslips have been generated
- **When** they open the payslip records and download a payslip
- **Then** the payslip is downloaded

**Additional conditions:**
- Payslip information includes net pay and batch/employee payment information.

### Scenario 2: Alternative Success — View the generated payslips
- **Given** payslips exist for a pay period
- **When** the administrator opens the list of generated payslips
- **Then** each payslip shows its employee and net pay

### Scenario 3: Error — No payslips available
- **Given** no payslips have been generated
- **When** the administrator opens the payslip records
- **Then** no payslips are listed 

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.** Placeholder:
- **Given** [a user whose role has no access to payslips]
- **When** [they try to open the payslip records]
- **Then** [observed behaviour to be confirmed]


## US-022 — Generate payslips

### Feature Summary
> An HR Administrator creates a batch for a pay period, selects employees and generates their payslips, so employees are paid for the right period.

**User type:** HR Administrator
**Entry point:** Payroll module → payslip generation

### Scenario 1: Happy Path — Generate payslips for a batch
- **Given** the HR Administrator has opened payslip generation
- **When** they complete the three stages: create a batch with a name, period start and period end; select employees; and generate the payslips
- **Then** the payslips are generated and can be viewed in the payslip records

### Scenario 2: Alternative Success — Regularise blocked employees
- **Given** some selected employees are blocked from generation
- **When** the administrator reviews and regularises the blocked employees, then generates
- **Then** payslips are generated for the regularised employees as well **[To confirm: what blocks an employee and what regularising does]**

### Scenario 3: Error — Batch details missing
- **Given** the batch form is open
- **When** the administrator tries to continue without a batch name, period start or period end
- **Then** the system blocks progress and indicates what is missing


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**

### Scenario 5: Edge Case — Blocked employees not regularised
- **Given** blocked employees are among those selected
- **When** the administrator generates without regularising them
- **Then** they are skipped or generation is prevented

---

## US-023— Create loan or salary advance

### Feature Summary
> An HR Administrator creates a loan or salary advance with installment details so repayments are tracked until it is settled.

**User type:** HR Administrator
**Entry point:** Payroll module → loans and salary advances

### Scenario 1: Happy Path — Create a loan
- **Given** the HR Administrator has opened the loan form
- **When** they enter the Title, Employee, Amount, Provided Date, Installment Amount, Total Installments and Installment Start Date, and save
- **Then** the loan is created and appears among the active loans

### Scenario 2: Alternative Success — Create a salary advance or edit a record
- **Given** the loan form is open, or an existing loan record is selected
- **When** the administrator creates a salary advance, or edits an existing record, and saves
- **Then** the record is saved with the new details

### Scenario 3: Error — Required details missing
- **Given** the loan form is open
- **When** the administrator tries to save without the required details
- **Then** the system blocks the save and indicates what is missing, and which fields are required


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-024 — Create reimbursement

### Feature Summary
> An HR Administrator creates and approves an employee reimbursement so employees are paid back for approved expenses.

**User type:** HR Administrator
**Entry point:** Payroll module → reimbursements

### Scenario 1: Happy Path — Create and approve a reimbursement
- **Given** the HR Administrator has opened the reimbursement form
- **When** they enter the Title, Employee, Allowance Date, Amount, an Attachment and a Description, save, and then approve the request
- **Then** the reimbursement is created and approved

### Scenario 2: Alternative Success — Reject, edit or delete
- **Given** a reimbursement request exists
- **When** the administrator rejects, edits or deletes it
- **Then** the request is updated or removed accordingly

### Scenario 3: Error — Required details missing
- **Given** the reimbursement form is open
- **When** the administrator tries to save without the required details
- **Then** [To confirm: the system blocks the save and indicates what is missing, and which fields are required]


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-025 — Terminate employee contract

### Feature Summary
> An HR Administrator changes an employee's contract status (for example, to Terminated) so the contract list only shows relevant contracts.

**User type:** HR Administrator
**Entry point:** Payroll module → contracts

### Scenario 1: Happy Path — Terminate a contract
- **Given** the HR Administrator is viewing an employee's contract
- **When** they change the contract status to Terminated
- **Then** the contract is removed from the contract list

### Scenario 2: Alternative Success — Change to another status
- **Given** a contract is displayed
- **When** the administrator changes its status to another value (Draft, Active or Expired)
- **Then** the contract keeps its place in the list with the new status

### Scenario 3: Error / Failure State
**No failure behaviour was captured in your notes. Suggested check: what the system does if the status is changed with no value selected.**


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-026 — Configure income tax

### Feature Summary
> An HR Administrator creates or edits an income tax configuration and its formula so tax is calculated correctly on payslips.

**User type:** HR Administrator
**Entry point:** Payroll module → income tax

### Scenario 1: Happy Path — Create a tax configuration
- **Given** the HR Administrator has opened the income tax form
- **When** they select a Filing Status, choose what it is Based On (Basic Pay, Gross Pay or Taxable Gross Pay), enter a Python Formula and a Description, and save
- **Then** the income tax configuration is created

### Scenario 2: Alternative Success — Edit the formula
- **Given** an income tax configuration exists
- **When** the administrator modifies its formula and saves
- **Then** the configuration shows the updated formula

### Scenario 3: Error — Invalid formula
- **Given** the income tax form is open
- **When** the administrator enters an invalid Python formula and saves
- **Then** the system rejects the formula or saves it without validation


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**



## US-027 — View payroll component report

### Feature Summary
> An HR Administrator views component reports so they can confirm employees' deductions and allowances.

**User type:** HR Administrator
**Entry point:** Payroll module → reports

### Scenario 1: Happy Path — View a component report
- **Given** payroll data exists
- **When** the HR Administrator opens the component reports
- **Then** the report shows the payroll components for employees, including deductions and allowances 

### Scenario 2: Alternative Success
No second valid path was captured in your notes. Suggested check: filtering the report by employee or pay period.

### Scenario 3: Error — No data to report
- **Given** no payroll data exists for the selection
- **When** the administrator opens the report
- **Then** an empty report or a message is shown

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**

## US-028 — Email a payslip

### Feature Summary
> An HR Administrator sends an employee's payslip by email so the employee receives it without the file being shared manually.

**User type:** HR Administrator
**Entry point:** Payroll module → payslips → send by email

### Scenario 1: Happy Path — Send a payslip by email
- **Given** the HR Administrator has selected a payslip and the mail server is configured
- **When** they send the payslip by email
- **Then** the payslip is sent to the employee's email address

> **Testing note:** Email functionality depends on the mail-server configuration. The invitation attempt in the Employee module produced a mail-server error, so check whether this happy path can be observed.

### Scenario 2: Alternative Success
**[To confirm]** No second valid path was captured in your notes. Suggested check: sending several payslips at once.

### Scenario 3: Error — Mail server not configured
- **Given** the mail server is not configured
- **When** the administrator sends a payslip by email
- **Then**  a mail-server error is shown and no email is sent]=


### Scenario 4: Permission / Role Boundary
**Status: cannot be established.**
