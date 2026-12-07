<div align="center">

# TMS API

### Training Management System: ASP.NET Core Back End

REST API for course catalog management, student enrollment, instructor tools, assessment, attendance and institutional reporting.

![.NET](https://img.shields.io/badge/.NET-ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Language-239120?logo=csharp&logoColor=white)
![REST](https://img.shields.io/badge/API-REST-0f9d8a)
![Auth](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Docs-Swagger%20%2F%20OpenAPI-85EA2D?logo=swagger&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active%20development-0f9d8a)

</div>

TMS API is the server side of the **Training Management System**. It stores and serves the data behind the web client: courses and their seat capacity, enrollment requests and their review status, students, instructors, assessments, attendance and notifications. It also enforces who is allowed to do what, so each of the three roles, **Administrator**, **Instructor** and **Student**, can only reach the operations that belong to them.

The Angular front end lives in a separate repository: [`kaluabiyu-wq/tms-clients2`](https://github.com/kaluabiyu-wq/tms-clients2).

### Highlights

- **Role-based access** for Administrator, Instructor and Student.
- **Enrollment workflow:** submit, review, approve or reject, with seat limits per course.
- **Course and training program management** for administrators.
- **Enrollment statistics** (total, pending, approved, rejected) powering the admin dashboard and analytics chart.
- **Instructor views** of enrolled students with status and grade, filterable by course.
- **Notifications** for every role.
- **Interactive API documentation** through Swagger / OpenAPI.

---

## Table of contents

1. [Features by role](#features-by-role)
2. [Tech stack](#tech-stack)
3. [Architecture](#architecture)
4. [Project structure](#project-structure)
5. [Getting started](#getting-started)
6. [Configuration](#configuration)
7. [Database](#database)
8. [API overview](#api-overview)
9. [Authentication and authorization](#authentication-and-authorization)
10. [Running with the client](#running-with-the-client)
11. [Testing](#testing)
12. [Deployment](#deployment)
13. [Troubleshooting](#troubleshooting)
14. [Related repositories](#related-repositories)
15. [Roadmap](#roadmap)
16. [Author](#author)

---

## Features by role

### Administrator
- View enrollment totals: all requests, pending review, approved and rejected.
- Review enrollment requests and approve or reject them.
- Create, update and retire **courses** in the catalog, including seat capacity.
- Organize **training programs**.
- Access **reports and analytics** on enrollment activity.
- Manage people, assessment and attendance data.

### Instructor
- List the **students enrolled in their courses**, with registration number, enrollment status and grade, optionally filtered by course.
- Manage teaching, assessments and attendance for their courses.
- View and update their own profile.

### Student
- Browse the **course catalog** with search and live seat availability ("Enrolled 10 of 20 seats").
- Submit an **enrollment request** for a course that is accepting enrollments.
- Track personal progress and manage their profile.

### Everyone
- Sign in and receive a token for subsequent requests.
- Read their own notifications.

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | ASP.NET Core Web API |
| Language | C# |
| Data access | Entity Framework Core (or your configured ORM) |
| Authentication | JWT bearer tokens |
| API docs | Swagger / OpenAPI |
| Client | Angular ([tms-clients2](https://github.com/kaluabiyu-wq/tms-clients2)) |

---

## Architecture

```text
┌───────────────┐   HTTPS / JSON    ┌────────────────────────────────────────┐
│ Angular client│ ────────────────► │ TMS API (ASP.NET Core)                 │
│ (tms-clients2)│ ◄──────────────── │                                        │
└───────────────┘   Bearer token    │  Controllers ─► Services ─► Data layer │
                                    │       │                        │       │
                                    │  Auth + role policies          ▼       │
                                    └──────────────────────────► Database    │
```

Requests pass through authentication, then role-based authorization, then the controller for the requested resource. Business rules such as seat limits and enrollment status transitions are handled in the service layer, and data access is isolated in the data layer.

---

## Project structure

```text
TmsApi/
├─ Controllers/        HTTP endpoints grouped by resource
├─ Models/             Entities and DTOs
├─ Services/           Business logic (enrollment rules, reporting, notifications)
├─ Data/               DbContext, migrations and seed data
├─ Program.cs          Service registration, authentication, middleware pipeline
├─ appsettings.json    Configuration (connection string, JWT settings)
├─ docs/
│  └─ screenshots/     Images used in this README
└─ README.md
```

> The layout above is a typical ASP.NET Core structure. Adjust folder names to match the repository.

---

## Getting started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) (the version targeted by the project)
- A supported database server and its connection details
- Git

### Install and run

```bash
git clone https://github.com/kaluabiyu-wq/TmsApi.git
cd TmsApi
dotnet restore
dotnet run
```

The console prints the local URL the API is listening on. Open `/swagger` on that URL to explore and try the endpoints.

---

## Configuration

Settings live in `appsettings.json` and `appsettings.Development.json`. Keep real secrets out of source control.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "<your-database-connection-string>"
  },
  "Jwt": {
    "Key": "<long-random-secret>",
    "Issuer": "TmsApi",
    "Audience": "TmsClient",
    "ExpiresInMinutes": 60
  },
  "Cors": {
    "AllowedOrigins": [ "http://localhost:4200" ]
  }
}
```

For local development, use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or environment variables instead of committing keys:

```bash
dotnet user-secrets set "Jwt:Key" "<long-random-secret>"
```

---

## Database

If the project uses Entity Framework Core migrations, create or update the database with:

```bash
dotnet ef database update
```

Add a new migration after changing the model:

```bash
dotnet ef migrations add <MigrationName>
```

Install the tool once with `dotnet tool install --global dotnet-ef` if it is not already available.

---

## API overview

The API is organized around the same areas the client exposes. Open Swagger for the exact routes, request bodies and responses.

| Area | Used by | Purpose |
| --- | --- | --- |
| Auth | Everyone | Sign in and obtain a token |
| Courses | Admin, Student, Instructor | Catalog, seat capacity, availability, search |
| Enrollments | Admin, Student | Submit, list, approve and reject requests |
| Training programs | Admin | Organize academic programs |
| Students | Admin, Instructor | Rosters, registration numbers, status, grades |
| Assessment and attendance | Admin, Instructor | Grades, schedules and attendance records |
| Reports and analytics | Admin | Enrollment totals and status breakdown |
| Notifications | Everyone | Per-user notifications |

---

## Authentication and authorization

1. The client sends credentials to the sign-in endpoint.
2. The API returns a signed **JWT** containing the user's identity and role.
3. The client sends `Authorization: Bearer <token>` with every later request.
4. Each endpoint is protected by a **role policy**: Administrator, Instructor or Student.

Route guards in the client only improve usability. The API is the source of truth for permissions and rejects unauthorized requests with `401` (not signed in) or `403` (role not allowed).

---

## Running with the client

1. Start this API and note the URL it prints.
2. In [tms-clients2](https://github.com/kaluabiyu-wq/tms-clients2), set `apiBaseUrl` in `src/environments/environment.ts` to that URL followed by `/api`.
3. Make sure the client's origin (`http://localhost:4200` by default) is allowed by the API's CORS settings.
4. Start the client with `npm start`.

---

## Testing

```bash
dotnet test
```

---

## Deployment

1. Publish a release build: `dotnet publish -c Release -o ./publish`
2. Provide production values for the connection string, JWT key and allowed origins through environment variables or your host's secret store.
3. Apply database migrations against the production database.
4. Point the client's production `apiBaseUrl` at the deployed API.

Always serve the API over HTTPS in production.

---

## Troubleshooting

- **`401 Unauthorized` on every request:** the token is missing, expired or signed with a different key. Sign in again and check the `Jwt` settings.
- **`403 Forbidden`:** the signed-in role is not allowed to call that endpoint.
- **CORS error in the browser:** add the client's origin to the allowed origins and restart the API.
- **Database connection fails on startup:** check the connection string and that the database server is running.
- **Swagger page not found:** Swagger is usually enabled only in the Development environment. Run with `ASPNETCORE_ENVIRONMENT=Development`.

---

## Related repositories

| Repository | Purpose |
| --- | --- |
| [`kaluabiyu-wq/TmsApi`](https://github.com/kaluabiyu-wq/TmsApi) | This ASP.NET Core back end |
| [`kaluabiyu-wq/tms-clients2`](https://github.com/kaluabiyu-wq/tms-clients2) | Angular front end |

---

## Roadmap

- [ ] Report export to PDF and Excel
- [ ] Email notifications for enrollment decisions
- [ ] Real-time enrollment updates
- [ ] Automated integration tests
- [ ] Docker support

---

## Author

**Kalu Abiyu**

Full-stack developer (.NET and Angular), based in Addis Ababa, Ethiopia.

- GitHub: [@kaluabiyu-wq](https://github.com/kaluabiyu-wq)
- LinkedIn: [linkedin.com/in/kalu-abiyu](https://www.linkedin.com/in/kalu-abiyu)

Designed and built by Kalu Abiyu.
