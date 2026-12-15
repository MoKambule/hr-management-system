# User Stories: Horilla HRMS

**Role:** HR Administrator (all stories are admin-side, as employee-side login could not be tested in the demo)  
**Modules:** Employee Management, Attendance Management, Leave Management, Payroll Management

---

## 1. Employee Management

***US-001 — Create employee record***

As an HR Administrator,  
I want to create a new employee record with their details,  
so that i can find the employee through search if they exist

***US-002 — View employee profile***

As an HR Administrator,  
I want to open an employee's profile,  
so that I can see all of their details in one place.

***US-003 — Edit employee information***

As an HR Administrator,  
I want to edit an employee's details,  
so that the changes are still there after I save and refresh.

***US-004 — Search for employees***

As an HR Administrator,  
I want to search for an employee by name (and filter by badge ID, department or job position),  
so that I can find a particular employee fast.

***US-005 — Reset employee password***

As an HR Administrator,  
I want to reset an employee's password,  
so that I can get newly generated passwords and the employee can regain access to their account

***US-006 — Archive employee record***

As an HR Administrator,  
I want to archive an employee record after reassigning their roles,  
so that former employees no longer appear as active without losing their data.

***US-007 — Delete employee record***

As an HR Administrator,  
I want to delete an employee record after completing the three deletion confirmations,  
so that records that should no longer exist are removed deliberately and not by accident.

***US-008 — Send employee invitation***

As an HR Administrator,  
I want to send an invitation to an employee,  
so that they can be onboarded onto the system.

> Note: the invitation attempt produced a mail-server configuration error.

---

## 2. Attendance Management

***US-009 — View employee attendance records***

As an HR Administrator,  
I want to view and filter attendance records (e.g. late arrival, checked out, pending request),  
so that I can confirm check-in and check-out times.

***US-010 — Update attendance summary***

As an HR Administrator,  
I want to view the monthly attendance summary and update the status of selected employees for a date range,  
so that attendance reflects what actually happened (with the option to undo a mistake).

***US-011 — Export employee attendance data***

As an HR Administrator,  
I want to export employee attendance data,  
so that I can use it for reporting or payroll outside the system.

***US-012 — Create time policy***

As an HR Administrator,  
I want to create a time policy with a grace period (minutes, check-in/out, shift),  
so that employees aren't marked late for minor delays.

***US-013 — Configure validation conditions***

As an HR Administrator,  
I want to set minimum and maximum worked hours and the maximum daily overtime,  
so that attendance and overtime are approved automatically according to company rules.

---

## 3. Leave Management

***US-014 — Approve or reject leave requests***

As an HR Administrator,  
I want to view employees' leave requests and approve or reject the pending ones,  
so that employees get a timely decision.

***US-015 — Cancel my leave request***

As an HR Administrator,  
I want to cancel my own approved leave while it is still upcoming,  
so that my leave plans and balance stay correct.

***US-016 — Manage employee leave balances***

As an HR Administrator,  
I want to view an employee's leave balance and assign leave to them,  
so that their available days are correct.

***US-017 — Create public holiday***

As an HR Administrator,  
I want to create a public holiday (name, dates, recurring or not),  
so that it is recognised company-wide and isn't counted as employee leave.

***US-018 — Create leave allocation request***

As an HR Administrator,  
I want to create a leave allocation request for an employee (leave type, employee, requested days),  
so that additional leave days can be reviewed and approved or rejected.

***US-019 — Create restricted leave period***

As an HR Administrator,  
I want to create a restricted leave period for a department or job position (title, dates, excluded leave types),  
so that employees can't take leave during critical business periods.

***US-020 — Configure leave approval conditions***

As an HR Administrator,  
I want to configure approval conditions and add approval managers per department,  
so that leave requests are routed to the right people for approval.

---

## 4. Payroll Management

***US-021 — View and download payslips***

As an HR Administrator,  
I want to view employees' payslip records and download a payslip,  
so that I can share or file it.

***US-022 — Generate payslips***

As an HR Administrator,  
I want to create a batch for a pay period, select employees and generate their payslips,  
so that employees are paid for the right period.

***US-023 — Create loan or salary advance***

As an HR Administrator,  
I want to create a loan or salary advance with installment details,  
so that repayments are tracked until it is settled.

***US-024 — Create reimbursement***

As an HR Administrator,  
I want to create and approve an employee reimbursement,  
so that employees are paid back for approved expenses.

***US-025 — Terminate employee contract***

As an HR Administrator,  
I want to change an employee's contract status (e.g. to Terminated),  
so that the contract list only shows relevant contracts.

***US-026 — Configure income tax***

As an HR Administrator,  
I want to create or edit an income tax configuration and its formula,  
so that tax is calculated correctly on payslips.

***US-027 — View payroll component report***

As an HR Administrator,  
I want to view component reports,  
so that I can confirm employees' deductions and allowances.

***US-028 — Email a payslip***

As an HR Administrator,  
I want to send an employee's payslip by email,  
so that the employee receives it without me sharing the file manually.

> Note: email functionality depends on the mail-server configuration.