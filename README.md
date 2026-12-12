# Learnify

**Learnify** is a learning management system (LMS) REST API built with **ASP.NET Core (.NET 10)**. Teachers create classes, courses and quizzes. Students enroll in courses, take quizzes and see their results. An AI assistant powered by **Google Gemini** recommends courses.

Live deployment: http://learnify-911.runasp.net/

## Features

- **Authentication and accounts:** register, log in, log out, view profile, verify email and change password, using ASP.NET Core Identity and JWT Bearer tokens
- **Role-based access** for **Teacher** and **Student** users
- **Classes:** teachers create and delete classes (categories that group courses)
- **Courses:** teachers create courses; users can list all courses, see their own courses, update descriptions and delete courses
- **Enrollment:** students enroll in courses and manage their enrollments
- **Quizzes:** create, update, delete and list quizzes for a course
- **Results:** students submit quiz answers and view their results; teachers grade and manage results
- **AI course assistant:** answers a fixed set of course-recommendation questions with Gemini 2.5 Flash, using the platform's course catalog as context
- Entity Framework Core migrations for SQL Server
- Docker support

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | ASP.NET Core Web API (.NET 10) |
| ORM | Entity Framework Core 10 |
| Database | Microsoft SQL Server |
| Auth | ASP.NET Core Identity, JWT Bearer, BCrypt.Net |
| AI | Google Gemini API (`gemini-2.5-flash`) |
| Config | DotNetEnv (`.env` support) |
| Deployment | Docker, Web Deploy (runasp.net) |

## Project Structure

```
├── Controllers/
│   ├── AccountController.cs   # Register, login, profile, password
│   ├── ClassController.cs     # Classes (Teacher only)
│   ├── CourseController.cs    # Courses
│   ├── EnrollController.cs    # Enrollments
│   ├── GenAiController.cs     # Gemini-powered course suggestions
│   ├── QuizController.cs      # Quizzes
│   ├── ResultController.cs    # Quiz results
│   └── HomeController.cs
├── Models/                    # Entities, view models and AppDbContext
├── Migrations/                # EF Core migrations
├── Program.cs                 # App startup: DB, Identity, JWT
├── Dockerfile
├── appsettings.json
└── learnify.csproj
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB, Express or a hosted instance)
- A Google Gemini API key

### Installation

```bash
git clone https://github.com/Al-Amin14/Learnify.git
cd Learnify
dotnet restore
```

### Configuration

The app reads these settings:

| Key | Description |
|-----|-------------|
| `ConnectionStrings:Default` | SQL Server connection string |
| `Jwt:Key` | Secret used to sign JWTs (at least 32 characters) |
| `AI:GeminiKey` | Google Gemini API key |

You can set them with user secrets:

```bash
dotnet user-secrets set "ConnectionStrings:Default" "Server=.;Database=LearnifyDb;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets set "Jwt:Key" "your-very-long-secret-key"
dotnet user-secrets set "AI:GeminiKey" "your-gemini-api-key"
```

Or with environment variables, for example in a `.env` file:

```env
ConnectionStrings__Default=...
Jwt__Key=...
AI__GeminiKey=...
```

### Database

```bash
dotnet tool install --global dotnet-ef   # if not installed
dotnet ef database update
```

### Run

```bash
dotnet run
```

### Run with Docker

```bash
docker build -t learnify .
docker run -p 8080:8080 --env-file .env learnify
```

## API Overview

All endpoints are prefixed with `/api`. Endpoints marked 🔒 need an `Authorization: Bearer <token>` header.

### Account: `/api/Account`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register as Teacher or Student |
| POST | `/login` | Log in and receive a JWT |
| POST | `/logout` 🔒 | Log out |
| GET | `/profile` 🔒 | Current user profile |
| POST | `/verify-email` 🔒 | Verify an email |
| POST | `/change-password` 🔒 | Change password |
| GET | `/claims` 🔒 | Show JWT claims |

### Classes: `/api/Class`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` 🔒 Teacher | Create a class |
| DELETE | `/{id}` 🔒 Teacher | Delete a class |

### Courses: `/api/Course`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` 🔒 | List all courses |
| GET | `/my-courses` 🔒 | Courses of the current user |
| POST | `/` 🔒 Teacher | Create a course |
| PUT | `/update-description/{id}` 🔒 | Update a course description |
| DELETE | `/{id}` 🔒 | Delete a course |

### Enrollment: `/api/Enroll`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` 🔒 | Enroll in a course |
| GET | `/my-enrollments` 🔒 | My enrollments |
| PUT | `/update/{id}` 🔒 | Update an enrollment |
| DELETE | `/delete/{id}` 🔒 | Delete an enrollment |

### Quizzes: `/api/Quiz`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` 🔒 | Create a quiz |
| GET | `/my-quizzes` 🔒 | My quizzes |
| PUT | `/update/{id}` 🔒 | Update a quiz |
| DELETE | `/delete/{id}` 🔒 | Delete a quiz |

### Results: `/api/Result`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/submit` 🔒 Student | Submit quiz answers |
| GET | `/my-results` 🔒 Student | My results |
| PUT | `/update/{id}` 🔒 Teacher | Update or grade a result |
| DELETE | `/delete/{id}` 🔒 Teacher | Delete a result |

### AI Assistant: `/api/GenAi`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/suggest` 🔒 | Ask for a course recommendation |

Request body:

```json
{ "question": "Which course should I choose?" }
```

Supported questions:
- Which course should I choose?
- What is the best course for beginners?
- Recommend me a course based on my level.
- Which course is most popular?
- What course is best for getting a job?

## Related

- [FlaskModelTest](https://github.com/Al-Amin14/FlaskModelTest): a Flask and scikit-learn service that gives ML-based course suggestions from Learnify's enrollment data.
