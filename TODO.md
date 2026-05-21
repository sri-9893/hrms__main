# TODO - HRMS Attendance Punch In/Out Approval Workflow

## Step 1: Backend - Attendance Schema
- Update `backend/src/models/Attendance.js` to required fields:
  - punchInTime, punchOutTime, totalHours, date
  - status + approvalStatus
  - editRequested, originalPunchIn, originalPunchOut
  - remarks, approvedBy, approvedAt
  - keep timestamps; enforce unique per employeeId/date
✅ DONE

## Step 2: Backend - Attendance Controllers
- Update `backend/src/controllers/attendanceController.js`:
  - implement `punch-in`, `punch-out`
  - implement `edit/:id` with 7-day editable window and admin override
  - implement `approve/:id` and `reject/:id`
  - implement `my` and `pending` listing
  - validations: no double punch-in, punch-out after punch-in, prevent future dates, auto-calc totalHours
✅ DONE


## Step 3: Backend - Routes
- Update `backend/src/routes/attendanceRoutes.js` with required endpoints:
  - POST /punch-in
  - POST /punch-out
  - PUT /edit/:id
  - GET /my
  - GET /pending (Admin)
  - PUT /approve/:id (Admin)
  - PUT /reject/:id (Admin)
✅ DONE


## Step 4: Payroll Integration (Approved-only)
- Update `backend/src/controllers/payrollController.js`:
  - salary/payslip/overtime logic should use only attendance records with `approvalStatus === 'Approved'`
✅ DONE


## Step 5: Frontend - Attendance UI + Integration
- Update `frontend/src/pages/Attendance.jsx`:
  - employee punch in/out buttons
  - edit modal (only within 7 days)
  - edit request submission -> pending badge
  - admin pending requests list -> approve/reject

## Step 6: Quick Manual Testing
- Validate end-to-end workflow with test employee/admin actions
- Confirm payroll ignores pending/rejected records

