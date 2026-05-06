# Team Study Buddies
# Study Buddies Project
# Test Procedure (Rev 0)

## 1. Scope
This document defines manual test cases for the Study Buddies web app:
- User registration
- User login/logout
- Study guide generation through Python API
- Subject creation and per-user subject listing
- Basic session/access control

## 2. Test Environment
- Docker Compose stack started with `compose.yaml`
- Services available:
  - PHP web app
  - Python logic API
  - MySQL database
- Browser: Chrome (latest) or Firefox (latest)

## 3. Test Cases

### TC-01: Register a new user successfully
**Preconditions**
- Application is running.
- User email does not already exist.

**Steps**
1. Open the login page.
2. Click/Register via the registration page.
3. Enter valid values for name, email, and password.
4. Submit the registration form.

**Expected Result**
- Registration succeeds without server error.
- User can proceed to login with the new credentials.

---

### TC-02: Prevent duplicate registration
**Preconditions**
- A user account already exists for `student1@example.com`.

**Steps**
1. Open the registration page.
2. Enter a different name but reuse `student1@example.com`.
3. Submit.

**Expected Result**
- Registration is rejected.
- User sees an error message indicating the email already exists (or account creation fails safely).

---

### TC-03: Login with valid credentials
**Preconditions**
- A valid user account exists.

**Steps**
1. Open the login page.
2. Enter valid email/password.
3. Click **Login**.

**Expected Result**
- User is redirected to `index.php`.
- Welcome message appears with the user name.

---

### TC-04: Login fails with invalid password
**Preconditions**
- A valid user email exists.

**Steps**
1. Open the login page.
2. Enter valid email and incorrect password.
3. Click **Login**.

**Expected Result**
- Login is denied.
- User remains on login page and sees failure message.

---

### TC-05: Access control redirects anonymous users
**Preconditions**
- User is not logged in.

**Steps**
1. In browser, directly navigate to `/index.php`.

**Expected Result**
- User is redirected to `login.php`.
- Protected page content is not visible.

---

### TC-06: Generate AI study guide successfully
**Preconditions**
- User is logged in.
- Python logic API container is running.

**Steps**
1. On `index.php`, locate **Study Guide Generator**.
2. Enter topic `Binary Search Trees`.
3. Click **Generate AI Guide**.

**Expected Result**
- Page displays heading `Result for: Binary Search Trees`.
- A result box appears containing non-empty generated guide text.

---

### TC-07: Handle logic API unavailable
**Preconditions**
- User is logged in.
- Temporarily stop Python API service.

**Steps**
1. Enter topic `Sorting Algorithms`.
2. Click **Generate AI Guide**.

**Expected Result**
- App displays an error indicating it could not reach the Python logic API.
- PHP page does not crash.

---

### TC-08: Add new subject
**Preconditions**
- User is logged in.

**Steps**
1. In **Add Subject** form, enter `Calculus`.
2. Submit.

**Expected Result**
- Page reloads successfully.
- Table shows a new row with subject name `Calculus`.

---

### TC-09: Subject list is user-specific
**Preconditions**
- User A and User B accounts exist.
- User A has added subject `Physics`.
- User B has added subject `History`.

**Steps**
1. Log in as User A and review subject table.
2. Log out.
3. Log in as User B and review subject table.

**Expected Result**
- User A sees `Physics` but not `History`.
- User B sees `History` but not `Physics`.

---

### TC-10: Logout clears session
**Preconditions**
- User is logged in on `index.php`.

**Steps**
1. Click **Logout**.
2. Attempt browser back button to return to protected page.
3. Directly browse to `/index.php` again.

**Expected Result**
- User is sent to `login.php`.
- Protected content remains inaccessible until login again.

## 4. Traceability (Feature to Test Case)
- Registration: TC-01, TC-02
- Authentication & Session: TC-03, TC-04, TC-05, TC-10
- AI Guide Generation: TC-06, TC-07
- Subject Management: TC-08, TC-09

## 5. Result Log Template
Use the following per test execution:
- **Test Case ID:**
- **Tester:**
- **Date:**
- **Build/Commit:**
- **Status:** Pass / Fail
- **Notes / Defects:**
