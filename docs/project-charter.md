# Project Charter

**Project:** React + Node.js + AWS Portfolio Application
**Version:** 0.1
**Status:** Draft
**Project owner:** Developer / Maintainer

## 1. Project Background

The project aims to develop a publicly accessible full-stack web application using modern frontend, backend, database and cloud technologies.

The initial application will provide user registration, login, session management and a protected welcome page.

The application will gradually evolve into a larger portfolio project demonstrating practical software engineering and cloud infrastructure skills.

## 2. Project Objectives

1. Build a responsive frontend using React and TypeScript.
2. Develop REST APIs using Node.js and Express.
3. Design and implement a relational database using PostgreSQL.
4. Implement secure user authentication and session management.
5. Deploy the application using AWS services.
6. Establish professional development practices, testing and documentation.
7. Create a maintainable foundation for future application features.

## 3. Target Stakeholders

| Stakeholder | Interest |
|---|---|
| Visitors | Access the application and register |
| Registered users | Authenticate and access protected pages |
| Developer / Maintainer | Develop, operate and improve the application |
| Portfolio reviewers | Evaluate engineering quality and implementation |

## 4. Initial Release Scope

### In Scope

- User registration.
- User login and logout.
- Authentication and session management.
- Protected welcome page.
- Session restoration after browser refresh.
- Responsive user interface.
- Input validation and authentication security.
- Backend and frontend deployment on AWS.
- Technical documentation.

### Out of Scope

- Social login.
- Email verification.
- Password recovery.
- Role-based access management.
- Payment processing.
- Messaging and chat functionality.
- Mobile applications.
- Microservices architecture.

Features outside the initial release may be considered for future enhancements.

## 5. Technology Direction

| Layer | Proposed Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Local environment | Docker Compose |
| Container registry | Amazon ECR |
| Backend hosting | Amazon EC2 |
| Database hosting | Amazon RDS |
| Frontend hosting | Amazon S3 and CloudFront |
| Operations | IAM, Systems Manager, CloudWatch |

Technology selections will be finalized through architecture design and documented decisions.

## 6. Project Approach

The project will follow these phases:

1. Project initiation and requirements.
2. Architecture and technical design.
3. Database and API design.
4. Backend implementation and testing.
5. Backend deployment.
6. Frontend implementation.
7. Frontend and backend integration.
8. Frontend deployment.
9. Documentation and continuous improvement.

## 7. Constraints

- Development schedule: 1 hour per day, 5 days per week.
- Initial release will prioritize essential functionality.
- AWS resources must be deployed with appropriate access controls.
- The project must avoid unnecessary infrastructure complexity.
- No secrets or credentials may be committed to the public repository.

## 8. Success Criteria

The initial release will be considered successful when:

- A new user can register successfully.
- A registered user can log in.
- Invalid credentials are rejected.
- An authenticated user can access the protected welcome page.
- The authenticated session survives a browser refresh while valid.
- A user can log out successfully.
- The deployed application is publicly accessible over HTTPS.
- Automated tests and project documentation are available.

## 9. Future Direction

The application will be treated as an evolving portfolio rather than a one-time login demonstration.

Potential enhancements include user profile management, account recovery, role-based authorization, dashboard functionality, CI/CD, monitoring and additional AWS services.

## 10. Project Governance

- Source code and documentation will be maintained in GitHub.
- The main branch will contain reviewed and stable changes.
- Feature work will use separate branches and pull requests.
- Significant architectural decisions will be documented as ADRs.
- Project progress and handoff documentation will be maintained throughout development.