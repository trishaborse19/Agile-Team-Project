

# Acceptance Criteria

## Student Activity Management System

Acceptance criteria are written using Given-When-Then format.

### US-1: Student Registration
- Given the student is on the registration page
- When valid name, email, roll number and password are submitted
- Then a new student account is created and a success message is shown.

### US-1: Negative Registration
- Given the student is on the registration page
- When an already registered email is submitted
- Then the system shows "Email already registered" and creates no account.

### US-2: Student Login
- Given the student has a registered account
- When correct credentials are entered
- Then the student is logged in and the dashboard opens.

### US-2: Negative Login
- Given the student has a registered account
- When a wrong password is entered
- Then an error message is shown and access is denied.

### US-3: View Events
- Given the student is logged in
- When the events page is opened
- Then a list of upcoming events with date and venue is displayed.

### US-4: Register for Event
- Given the student is logged in and an event is open
- When the student clicks Register for that event
- Then participation is saved with status Pending and confirmed on screen.

### US-5: Add Event
- Given the admin is logged in
- When valid event details are submitted
- Then the event is added and appears in the events list.

### US-6: Approve Participation
- Given a student has registered for an event
- When the admin approves the request
- Then the student's status changes to Approved.

### US-7: Participation Reports
- Given the faculty coordinator is logged in
- When the participation report is opened
- Then the number of participants per event is displayed.

### US-8: Cancel Registration
- Given the student is registered for an event
- When the student clicks Cancel registration
- Then the registration is removed and the place is freed.
