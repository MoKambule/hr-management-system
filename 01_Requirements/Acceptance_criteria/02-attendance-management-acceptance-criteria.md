# Acceptance Criteria: Attendance Management

**Module:** Attendance Management (Horilla HRMS)
**Stories covered:** US-009, US-010, US-011, US-012, US-013
**Author:** Mokgethwa Kambule
**Date:** 22 December 2026
**Status:** Draft


## US-009 — View employee attendance records

### Feature Summary
> An HR Administrator views and filters employee attendance records so they can confirm check-in and check-out times.

**User type:** HR Administrator
**Entry point:** Attendance module → attendance records

### Scenario 1: Happy Path — View attendance records
- **Given** the HR Administrator is logged in and employees have attendance records
- **When** they open the attendance records
- **Then** the employees' attendance records are listed, including their check-in and check-out times

### Scenario 2: Alternative Success — Filter records by status
- **Given** the attendance records are displayed
- **When** the administrator filters by one of: Checked in, Checked out, Late arrival, On time, or Pending request
- **Then** only the records matching that status are shown

### Scenario 3: Error — No records match the filter
- **Given** the attendance records are displayed
- **When** the administrator applies a filter that matches no records
- **Then** no records are listed 

### Scenario 4: Permission / Role Boundary
**Status: cannot be established**


## US-010 — Update attendance summary

### Feature Summary
> An HR Administrator views the monthly attendance summary and updates the status of selected employees for a date range, so attendance reflects what actually happened.

**User type:** HR Administrator
**Entry point:** Attendance module → monthly attendance summary

### Scenario 1: Happy Path — Update statuses for selected employees
- **Given** the HR Administrator is viewing the monthly attendance summary
- **When** they select one or more employees, choose a status, select a date range and apply the update
- **Then** the attendance table reflects the new status for the selected employees across that date range

**Additional conditions:**
- Available statuses are: Full Present, Half Day, Half Absent, Absent, Paid Leave, Unpaid Leave, Holiday and Week Off.
- Multiple employees can be selected at once.

### Scenario 2: Alternative Success — Undo an update
- **Given** an attendance update has just been applied
- **When** the administrator uses the undo option
- **Then** the affected attendance statuses return to what they were before the update **[To confirm: how long the undo option stays available]**

### Scenario 3: Error — Incomplete update
- **Given** the monthly summary is displayed
- **When** the administrator tries to apply an update without selecting an employee, a status or a date range
- **Then** the system blocks the update

### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**


## US-011 — Export employee attendance data

### Feature Summary
> An HR Administrator exports employee attendance data so it can be used for reporting or payroll outside the system.

**User type:** HR Administrator
**Entry point:** Attendance module → export action

### Scenario 1: Happy Path — Export attendance data
- **Given** the HR Administrator is in the attendance area and records exist
- **When** they export the employee attendance data
- **Then** the attendance data is exported **[To confirm: file format and what the file contains]**

### Scenario 2: Alternative Success — Export a filtered set
- **Given** a status filter is applied to the attendance records
- **When** the administrator exports
- **Then** the export contains only the filtered records 

### Scenario 3: Error — Nothing to export
- **Given** no attendance records match the current view
- **When** the administrator attempts to export
- **Then** the system shows a message or exports an empty file


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**


## US-012 — Create time policy

### Feature Summary
> An HR Administrator creates a time policy with a grace period so employees aren't marked late for minor delays.

**User type:** HR Administrator
**Entry point:** Attendance module → time policies

### Scenario 1: Happy Path — Create a time policy with a grace period
- **Given** the HR Administrator has opened the time policy form
- **When** they enter the grace period settings (number of minutes, check-in, check-out or both, and the applicable shift) and save
- **Then** the time policy is created with that grace period

### Scenario 2: Alternative Success — Grace period on check-in only
- **Given** the time policy form is open
- **When** the administrator applies the grace period to check-in only (or check-out only) and saves
- **Then** the policy is saved and the grace period applies only to the selected event

### Scenario 3: Error — Required details missing
- **Given** the time policy form is open
- **When** the administrator tries to save without completing the required grace period details
- **Then** the system blocks the save and indicates what is missing


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**


## US-013 — Configure validation conditions

### Feature Summary
> An HR Administrator sets worked-hours and overtime limits so attendance and overtime are approved automatically according to company rules.

**User type:** HR Administrator
**Entry point:** Attendance module → attendance validation conditions

### Scenario 1: Happy Path — Configure and save validation conditions
- **Given** the HR Administrator has opened the validation conditions form
- **When** they enter the limits and save
- **Then** the validation conditions are saved

**Additional conditions:**
- The available fields are: Minimum Worked Hours to Auto Approve, Maximum Worked Hours to Auto Approve, Minimum Hour to Approve Overtime, Maximum Allowed Overtime Per Day, Auto Approve OT and Shifts.

### Scenario 2: Alternative Success — Enable automatic overtime approval
- **Given** the validation conditions form is open
- **When** the administrator turns on Auto Approve OT and saves
- **Then** the setting is saved

### Scenario 3: Error — Invalid limits
- **Given** the validation conditions form is open
- **When** the administrator enters inconsistent values (for example, a minimum greater than the maximum) and saves
- **Then** the system blocks the save 


### Scenario 4: Permission / Role Boundary
**Status: cannot be established from current notes.**


