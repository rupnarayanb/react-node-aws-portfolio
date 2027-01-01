# Solution Architecture

**Project:** React + Node.js + AWS Portfolio Application
**Version:** 0.1
**Status:** Proposed

## 1. Architecture Overview

The application follows a decoupled frontend and backend architecture.

The frontend is a React single-page application delivered through
Amazon CloudFront and Amazon S3.

The backend is a modular monolithic application built using
Node.js and Express, deployed using Docker on Amazon EC2.

PostgreSQL provides persistent data storage.

## 2. Architecture Principles

1. Frontend and backend shall be independently deployable.
2. React shall execute in the user's browser.
3. Backend business logic shall reside in the Express application.
4. The frontend shall communicate with the backend through REST APIs.
5. PostgreSQL shall only be accessed by the backend.
6. Authentication shall use server-managed sessions.
7. Infrastructure shall follow least-privilege access principles.
8. The initial architecture shall avoid unnecessary complexity.

## 3. System Context Architecture

The system interacts with:
- Visitors and registered users.
- User browsers.
- CloudFront and S3 for frontend delivery.
- Express API for application operations.
- PostgreSQL for persistent storage.

```mermaid
flowchart LR
    User["Visitor / Registered User"]
    Browser["User's Browser"]

    subgraph DELIVERY["Frontend Delivery"]
        CDN["Amazon CloudFront"]
        S3["Amazon S3<br/>React static files"]
    end

    API["Application API<br/>Node.js + Express"]
    DB[("PostgreSQL<br/>Application data")]

    User -->|"Uses"| Browser
    Browser -->|"Website request"| CDN
    CDN -->|"Fetches frontend files"| S3
    CDN -->|"Delivers HTML / CSS / JS"| Browser

    Browser <-->|"HTTPS REST API<br/>JSON and session cookie"| API
    API <-->|"SQL queries and results"| DB
```

## 4. Application Component Architecture

### Frontend Components
- UI components and pages.
- Application routing.
- Authentication state.
- API communication layer.

### Backend Components
- API routes and controllers.
- Validation and security middleware.
- Authentication service.
- Session management.
- Database access layer.

### Database
- Users.
- Sessions.

```mermaid
flowchart TB

    subgraph FRONTEND["Frontend - React running in browser"]

        START["Application bootstrap"]

        UI["Pages and UI components<br/>Login / Register / Welcome"]

        AUTH_PROVIDER["Auth Provider<br/>Authentication state and actions"]

        ROUTER["Application Router<br/>Public and protected routes"]

        API_CLIENT["API Client<br/>HTTP communication"]

        START -->|"Initialize authentication"| AUTH_PROVIDER

        UI -->|"Login / Register / Logout actions"| AUTH_PROVIDER

        AUTH_PROVIDER -->|"Update authentication state"| ROUTER

        ROUTER -->|"Select and render pages"| UI

        AUTH_PROVIDER -->|"API requests"| API_CLIENT

    end

    subgraph BACKEND["Backend - Node.js + Express"]

        APP["Express Application"]

        COMMON["Common Middleware<br/>CORS / Request handling"]

        SESSION_MW["Session Middleware<br/>Load and validate session"]

        ROUTES["API Routes and Controllers"]

        AUTH_SERVICE["Authentication Service<br/>Registration / Login / Logout"]

        USER_REPO["User Repository<br/>User database operations"]

        SESSION_STORE["Session Store Adapter<br/>Session persistence"]

        APP --> COMMON
        COMMON --> SESSION_MW
        SESSION_MW --> ROUTES
        ROUTES --> AUTH_SERVICE

        AUTH_SERVICE --> USER_REPO
        AUTH_SERVICE -->|"Create / Invalidate session"| SESSION_STORE
        SESSION_MW -->|"Load / Validate session"| SESSION_STORE

    end

    subgraph DATABASE["PostgreSQL Database"]

        USERS[("Users Table")]
        SESSIONS[("Sessions Table")]

    end

    API_CLIENT <-->|"HTTPS / JSON<br/>HttpOnly session cookie"| APP

    USER_REPO <-->|"SQL"| USERS

    SESSION_STORE <-->|"SQL"| SESSIONS

```

## 5. Deployment Architecture

### Frontend
- React production build stored in S3.
- CloudFront delivers frontend assets.
- S3 bucket is private.

### Backend
- Node.js and Express application.
- Docker container on EC2.
- HTTPS reverse proxy.
- Container image stored in ECR.

### Database
- PostgreSQL hosted on RDS.
- Private database network access.

### AWS Operations
- IAM roles.
- Systems Manager.
- Parameter Store.
- CloudWatch.


```mermaid
flowchart TB

    B["User's Browser"]

    subgraph FRONTEND["Frontend Hosting"]

        CF["Amazon CloudFront"]

        S3["Private S3 Bucket<br/>React Production Build"]

        CF -->|"Origin Access Control"| S3

    end

    subgraph COMPUTE["Backend Hosting - Amazon EC2"]

        RP["Nginx Reverse Proxy<br/>HTTPS Termination"]

        DE["Docker Engine"]

        API["Node.js + Express<br/>Docker Container"]

        RP -->|"HTTP to published container port"| API

        DE -.->|"Runs and manages"| API

        AGENT["AWS Systems Manager Agent"]

        IAM["EC2 IAM Role"]

        AGENT -->|"Outbound HTTPS connection"| SSM

    end

    subgraph DATABASE["Private Database Environment"]

        RDS[("Amazon RDS<br/>PostgreSQL")]

    end

    ECR["Amazon ECR<br/>Container Image Registry"]

    SSM["AWS Systems Manager<br/>Session Manager"]

    PARAM["AWS Systems Manager<br/>Parameter Store"]

    CW["Amazon CloudWatch<br/>Log Groups"]

    B -->|"Website request"| CF

    CF -->|"Frontend assets"| B

    B -->|"HTTPS API requests"| RP

    API <-->|"PostgreSQL connection"| RDS

    DE -->|"HTTPS: Pull container image"| ECR

    API -->|"Retrieve runtime configuration<br/>AWS API"| PARAM

    IAM -.->|"Authorizes AWS access"| DE

    IAM -.->|"Authorizes AWS access"| API

    SSM <-->|"Administrative session"| AGENT

    DE -->|"Docker awslogs logging driver"| CW

```


## 6. Application Communication

| Source | Destination | Communication |
|---|---|---|
| Browser | CloudFront | HTTPS |
| CloudFront | S3 | AWS origin access |
| Browser | Express API | HTTPS REST |
| Express API | PostgreSQL | PostgreSQL protocol |
| EC2 Docker Engine | ECR | HTTPS image pull |
| EC2 | Parameter Store | AWS API |
| Application | CloudWatch | Log delivery |

## 7. Authentication Flow

1. User registers through the React application.
2. Express validates input and hashes the password.
3. User information is persisted in PostgreSQL.
4. User logs in using registered credentials.
5. Express creates a server-side session.
6. Browser receives a secure HttpOnly cookie.
7. Express validates sessions on protected API requests.
8. Logout invalidates the session.

## 8. Security Boundaries

- Browser-to-API communication uses HTTPS.
- PostgreSQL is not publicly accessible.
- Only authorized backend infrastructure can access the database.
- Passwords are stored as hashes.
- Sessions use secure cookies.
- Application secrets are excluded from source control.
- EC2 administration uses Systems Manager rather than public SSH.

## 9. Open Architectural Decisions

- Reverse proxy and HTTPS termination approach.
- EC2 subnet placement and ingress design.
- Custom domain and DNS configuration.
- CORS and cookie configuration.
- PostgreSQL session storage implementation.
- Parameter Store versus Secrets Manager.
- Database backup and availability configuration.

These decisions will be reviewed and documented through Architecture Decision Records.

## 10. Architecture Status

Current status: Proposed.

Architecture review and technology decisions are planned for the
next project session.