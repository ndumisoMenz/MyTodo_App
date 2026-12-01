# Todo_Application ✅

Role-based task app in **ASP.NET Core** with **CI/CD, Docker & automated testing**.

**Live Demo:** https://mytodo-app-rusg.onrender.com

## 🔑 Demo Manager Account

**Email:** `testmanager@test.com`
**Password:** `@Abc123`

Manager can view all todos, manage roles & users. Register your own account to test as a normal User.

## ✨ Features

**User:** Create, Edit, Delete, Mark Complete, Search, Filter, Pagination
**Manager:** View all todos, Manage Roles, Manage Users
**Core:** Role-Based Access Control (RBAC)
**Mobile:** Responsive - sidebar becomes drawer on mobile

## 🛠️ Tech Stack

ASP.NET Core (MVC), C#, ASP.NET Core Identity, PostgreSQL + EF Core, xUnit, Razor + Bootstrap 5, Docker, GitHub Actions + GHCR, Render

## 🧪 Automated Tests

`Todo_Application.Tests` / `TodosControllerTests.cs`
- Create saves to DB, Toggle flips status, Search filters by title, Filter by status
- Run: `dotnet test`

## 📸 Screenshots

> Taken from local version. Data like `thando@gmail.com` is local test data only.

### Manager Dashboard
![Manager Dashboard](screenshots/manager-dashboard.jpeg)

### User Dashboard
![User Dashboard](screenshots/user-dashboard.jpeg)

## 🔄 CI/CD

Push to `main` > Build > Test > Docker Build > Push to GHCR > Deploy to Render

## ▶️ Run Locally

Need: .NET 9 SDK, PostgreSQL

```bash
git clone [your-repo-link]
cd Todo_Application
dotnet restore
dotnet ef database update
dotnet run