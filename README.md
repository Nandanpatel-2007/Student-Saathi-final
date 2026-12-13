# Student Saathi – Student Attendance and Academic Performance Tracker

Student Saathi is a web-based academic management platform designed to simplify student attendance tracking, academic performance monitoring, and institutional record management. It provides dedicated interfaces for students, faculty, and administrators, enabling centralized access to academic information through role-based workflows.

## Key Features

### Student Module
- Student dashboard with academic summaries.
- Attendance tracking and percentage monitoring.
- Academic performance and assessment records.
- Subject-wise academic overview.
- Notifications and profile management.

### Faculty Module
- Faculty dashboard and dedicated workflows.
- Attendance management.
- Academic and assessment record management.
- Assignment and submission management.

### Administration Module
- Administrative dashboard and management pages.
- Student enrollment management.
- Role-based access and administrative workflows.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, TypeScript |
| Backend | Python, Django |
| Database | PostgreSQL |
| API Communication | HTTP, JSON |
| Frontend Routing | React Router |

## System Architecture

The application follows a frontend-backend architecture:

1. **Frontend:** React provides dedicated interfaces for students, faculty, and administrators.
2. **Authentication:** The authentication provider and context manage the application's authentication state.
3. **API Layer:** Frontend API clients communicate with Django backend endpoints.
4. **Backend Services:** Django handles attendance, accounts, academics, assessments, analytics, administration, and assignment workflows.
5. **Database:** PostgreSQL stores and manages academic and user-related records.

### Architecture Flow

`User → React Application → Authentication → Role-Based Pages → API Clients → Django Services → PostgreSQL`

## Project Structure

The application is organized into separate frontend workflows and backend service domains.

- `frontend/` – React application and user interfaces.
  - `faculty/` – Faculty-facing pages and workflows.
  - `student/` – Student-facing pages and workflows.
  - `admin/` – Administrative pages.
  - `faculty-api.ts` – Faculty API client.
  - `student-api.ts` – Student API client.
  - `admin-api.ts` – Administration API client.
- `backend/` – Django application and service modules.
  - Analytics services
  - Attendance services
  - Accounts services
  - Academic services
  - Assessment services
  - Administration services
  - Assignment services

*Directory names are presented as architectural areas; refer to the actual repository for the complete file structure.*

## Application Workflow

1. Users access the web application.
2. The authentication system validates user access.
3. Users are directed to the appropriate student, faculty, or administrator interface.
4. The frontend communicates with backend APIs.
5. Django processes requests and interacts with PostgreSQL.
6. The frontend displays the returned academic information.

## Project Objective

To provide a centralized academic management platform that improves attendance monitoring, academic performance tracking, assessment management, and access to student information through role-based interfaces.

## Contributors

Developed collaboratively as an academic project, with contributions across frontend development, backend development, database management, and application integration.
