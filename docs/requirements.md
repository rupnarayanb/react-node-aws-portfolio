# Software Requirements Specification

**Project:** React + Node.js + AWS Portfolio Application
**Version:** 0.1
**Status:** Draft

## 1. Purpose

This document defines the functional and non-functional requirements for the initial release of the application.

## 2. User Roles

### Visitor

A user who has not authenticated.

A visitor can access the registration and login pages but cannot access protected application pages.

### Registered User

A user who has successfully registered and can authenticate.

An authenticated user can access the protected Welcome page and log out.

## 3. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The application shall provide a registration screen. | Must |
| FR-002 | Registration shall collect display name, email address and password. | Must |
| FR-003 | The application shall validate registration input before creating an account. | Must |
| FR-004 | The system shall prevent duplicate accounts for the same normalized email address. | Must |
| FR-005 | The system shall store registered user information in the database. | Must |
| FR-006 | The application shall provide a login screen accepting email and password. | Must |
| FR-007 | The backend shall authenticate users using their registered credentials. | Must |
| FR-008 | Successful login shall establish an authenticated session. | Must |
| FR-009 | The application shall provide a protected Welcome page. | Must |
| FR-010 | The Welcome page shall display the authenticated user's display name. | Must |
| FR-011 | Unauthenticated users shall not be allowed to access protected pages. | Must |
| FR-012 | The application shall restore authentication state after browser refresh when a valid session exists. | Must |
| FR-013 | The application shall provide a logout function. | Must |
| FR-014 | Logout shall invalidate the user's session. | Must |
| FR-015 | The application shall provide appropriate validation and error messages. | Must |

## 4. Non-Functional Requirements

### 4.1 Security

| ID | Requirement |
|---|---|
| NFR-SEC-001 | All public application and API communication shall use HTTPS. |
| NFR-SEC-002 | Passwords shall never be stored in plain text. |
| NFR-SEC-003 | Passwords shall be protected using an appropriate password-hashing algorithm. |
| NFR-SEC-004 | Authentication sessions shall be protected using appropriately configured secure cookies. |
| NFR-SEC-005 | Authentication endpoints shall have protection against brute-force attempts. |
| NFR-SEC-006 | Backend APIs shall validate untrusted input on the server. |
| NFR-SEC-007 | Database credentials and application secrets shall never be committed to GitHub. |
| NFR-SEC-008 | The frontend shall not connect directly to the database. |
| NFR-SEC-009 | Database operations shall use safe parameterized queries. |
| NFR-SEC-010 | Authentication credentials and session secrets shall not be exposed in application logs. |

### 4.2 Performance

| ID | Requirement |
|---|---|
| NFR-PER-001 | Application pages should load within an acceptable time under normal network conditions. |
| NFR-PER-002 | Authentication APIs should respond without unnecessary processing or database operations. |

Specific performance targets will be established and measured during testing.

### 4.3 Usability and Accessibility

| ID | Requirement |
|---|---|
| NFR-UX-001 | The application shall support desktop and mobile screen sizes. |
| NFR-UX-002 | Forms shall have clearly identifiable labels and validation messages. |
| NFR-UX-003 | Users shall receive understandable feedback during successful and unsuccessful operations. |
| NFR-UX-004 | Core application flows shall be usable with keyboard navigation. |

### 4.4 Maintainability and Testability

| ID | Requirement |
|---|---|
| NFR-MNT-001 | Frontend and backend code shall have clearly separated responsibilities. |
| NFR-MNT-002 | Application configuration shall be separated from source code. |
| NFR-MNT-003 | Backend functionality shall have automated tests. |
| NFR-MNT-004 | API contracts and database design shall be documented. |
| NFR-MNT-005 | Significant architectural decisions shall be documented. |

### 4.5 Deployment and Operations

| ID | Requirement |
|---|---|
| NFR-OPS-001 | The frontend and backend shall be independently deployable. |
| NFR-OPS-002 | The backend shall run in a Docker container. |
| NFR-OPS-003 | The database shall not be publicly accessible. |
| NFR-OPS-004 | Application logs shall be available for operational troubleshooting. |
| NFR-OPS-005 | Production secrets shall be managed outside the source repository. |

## 5. Acceptance Criteria

The following scenarios define the expected behaviour of the initial release.

### AC-001: Successful registration

**Given:** A visitor is on the registration page.

**When:** The visitor enters a valid display name, unique email address and acceptable password and submits the form.

**Then:**
- The backend validates the registration request.
- The account is created in the database.
- The password is stored as a secure hash.
- The user receives confirmation and can proceed to login.

### AC-002: Duplicate registration

**Given:** An account already exists for an email address.

**When:** A visitor attempts to register using the same normalized email address.

**Then:**
- The system rejects the registration.
- No duplicate user account is created.
- The user receives an appropriate error message.

### AC-003: Successful login

**Given:** A registered user is on the login page.

**When:** The user submits valid credentials.

**Then:**
- The backend verifies the credentials.
- An authenticated session is established.
- The user is taken to the Welcome page.
- The Welcome page displays the user's display name.

### AC-004: Invalid login

**Given:** A visitor is on the login page.

**When:** The visitor submits invalid credentials.

**Then:**
- Authentication is rejected.
- No authenticated session is established.
- An appropriate, non-revealing error message is displayed.

### AC-005: Protected page access

**Given:** A visitor is not authenticated.

**When:** The visitor directly navigates to the Welcome page.

**Then:**
- Access to the protected page is denied.
- The visitor is redirected to the login page.

### AC-006: Session restoration

**Given:** A user has a valid authenticated session.

**When:** The browser page is refreshed.

**Then:**
- The application checks the existing session.
- The user remains authenticated.
- The Welcome page remains accessible.

### AC-007: Logout

**Given:** A user is authenticated.

**When:** The user selects Logout.

**Then:**
- The server invalidates the session.
- The browser's session cookie is cleared.
- The user is redirected to the login page.
- Previously protected resources cannot be accessed using the invalidated session.

## 6. Assumptions and Open Questions

The following details require confirmation during technical design:

- Exact password policy.
- Session expiration and renewal policy.
- Whether registration requires email verification in a later release.
- Session storage and CSRF protection implementation.
- Production performance targets.
- Backup and recovery expectations.

## 7. Requirement Traceability

Requirements will be linked to:

- Design components and architecture decisions.
- API endpoints.
- Database entities.
- Implementation tasks.
- Automated and manual test cases.

This will help ensure that every important requirement is implemented and verified.