# Campus Hire – Placement Management System

Campus Hire is a centralized platform designed to manage campus recruitment activities for students, placement officers, and university departments.

It is a collaborative academic project that brings student placement activities, recruitment information, and administrative tasks together in one platform.

## Overview

Campus Hire consists of three main components:

- **Student Mobile Application:** A mobile application for students, developed using Flutter.
- **Staff Web Application:** A web application for placement department staff, developed using Angular.
- **Backend REST API:** A Spring Boot application that handles business logic, authentication, data management, and database communication.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Java 21, Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Database Migration | Flyway |
| Authentication | Spring Security, JWT, BCrypt |
| Student Application | Flutter, Dart |
| Staff Application | Angular, TypeScript, SCSS |
| Build Tools | Maven, npm |

## Project Features

### 1. Student Mobile Application

- Student registration and login.
- JWT-based authentication.
- Student profile management.
- Student profile photo management.
- Access to placement-related information.

### 2. Staff Web Application

- Staff authentication.
- DTPO and UTPO dashboards.
- Interfaces for managing placement activities.
- Announcement management.

### 3. Backend REST API

- RESTful API architecture.
- Student authentication and access control.
- JWT-based security.
- BCrypt password hashing.
- Role-based authorization.
- Student profile photo management.
- Placement and attachment management.
- Announcement management.
- PostgreSQL database integration.
- Flyway database migrations.

*Note: Available features and workflows depend on the current implementation of each module.*

## System Architecture

```text
                    CAMPUS HIRE
                         |
             -------------------------
             |                       |
        Student App              Staff Portal
          Flutter                  Angular
             |                       |
             -------- REST API -------
                         |
                    Spring Boot
                         |
             -------------------------
             |                       |
         PostgreSQL              File Storage
          Database                Attachments
```

## Project Structure

```text
Campus-Hire/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   │           └── db/migration/
│   └── pom.xml
│
├── flutter_app/
│   ├── lib/
│   ├── android/
│   ├── ios/
│   └── pubspec.yaml
│
├── staff-frontend/
│   ├── src/
│   ├── angular.json
│   └── package.json
│
├── docs/
├── presentations/
├── .gitignore
└── README.md
```

## Prerequisites

Install the following tools before running the project:

- Java Development Kit (JDK) 21
- PostgreSQL
- Flutter SDK
- Dart SDK (included with Flutter)
- Node.js and npm
- Angular CLI
- IntelliJ IDEA or another Java IDE
- Visual Studio Code or another frontend editor

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/nimeshVishwakarma0325/Campus-Hire.git
cd Campus-Hire
```

### 2. Configure PostgreSQL

Create the project database in PostgreSQL:

```sql
CREATE DATABASE placement_management;
```

Configure the following environment variables for the backend.

For Windows Command Prompt:

```cmd
set DB_URL=jdbc:postgresql://localhost:5432/placement_management
set DB_USERNAME=your_postgres_username
set DB_PASSWORD=your_postgres_password
set JWT_SECRET=your_long_random_secret
```

Additional configuration options:

```cmd
set SERVER_PORT=8080
set STAFF_ALLOWED_EMAIL_DOMAINS=your_university_domain
set PROFILE_PHOTO_STORAGE_DIR=./var/uploads/profile-photos
```

Do not commit real passwords, JWT secrets, or other sensitive credentials to GitHub.

**Database note:** The project uses Flyway to apply database migrations and Hibernate to validate the database structure. Make sure the required database schema and migrations are available before starting the backend.

### 3. Run the Spring Boot Backend

Open a terminal and navigate to the backend folder:

```cmd
cd backend
```

Run the application:

```cmd
mvn spring-boot:run
```

If Maven Wrapper is available, you can use `mvnw.cmd` instead.

The backend's default address is:

```text
http://localhost:8080
```

### 4. Run the Flutter Student Application

Open another terminal:

```cmd
cd flutter_app
flutter pub get
flutter run
```

Make sure an Android emulator or physical device is available.

### 5. Run the Angular Staff Application

Open another terminal:

```cmd
cd staff-frontend
npm install
npx ng serve
```

Open the application at:

```text
http://localhost:4200
```

Make sure the API base URL in the Angular environment configuration matches your backend and deployment environment.

## Authentication and Security

The backend uses Spring Security and JWT for authentication and authorization.

- Students can register and log in.
- Staff members can log in using provisioned accounts.
- Passwords are hashed using BCrypt.
- Protected API endpoints use JWT-based authentication.
- Access is controlled according to user roles.

For protected API requests, include the JWT token in the Authorization header:

```text
Authorization: Bearer <your-jwt-token>
```

## Screenshots

Add screenshots of the actual student mobile application and staff web portal here.

Suggested screenshots:

- Student application
- Login and registration screens
- Student dashboard
- DTPO dashboard
- UTPO dashboard
- Placement management screens

## Contributors

This is a collaborative academic project.

Update this section with the actual names, GitHub profiles, and contributions of all team members.

## Future Enhancements

- Automate more placement workflows.
- Improve recruitment analytics and reporting.
- Enhance student and staff dashboards.
- Add more notification and communication features.
- Continue improving the overall user experience.

