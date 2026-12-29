# Şehir Asistanım – Backend

The ASP.NET Core API of Şehir Asistanım ("My City Assistant"), a map-based platform where citizens report problems in their city and the municipality follows them up. The web app is in [SehirAsistanim-Frontend](https://github.com/UmutGuvenUslu/SehirAsistanim-Frontend).

<img src="images/sikayet.png" width="760" alt="A reported issue opened on the map in the web app" />

<sub>The interface is in Turkish. Map data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors.</sub>

## Features

- Registration with an email verification code, and sign-in with JWT
- Reports with a location, category, photo and status: under review, resolved or rejected
- Confirmation of a report by other citizens, once per person
- A sentiment score for each report, calculated from a Turkish word list
- Management of municipal departments, report categories and users
- Email notification when a report is resolved

## Architecture

| Project | Responsibility |
| :--- | :--- |
| `SehirAsistani.Api` | Controllers, authentication and startup |
| `SehirAsistanim.Domain` | Entities, DTOs, enums and interfaces |
| `SehirAsistanim.Infrastructure` | Services, generic repository and Unit of Work |
| `SehirAsistanim.Persistence` | EF Core `DbContext` |

## Tech stack

.NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL, JWT, BCrypt, Swagger, Docker

## Configuration

The repository does not include an `appsettings.json`. Provide these values with user secrets or environment variables:

| Key | Description |
| :--- | :--- |
| `ConnectionStrings:DefaultConnection` | PostgreSQL connection string. `DATABASE_URL` is used instead if it is set |
| `JwtSettings:Key`, `Issuer`, `Audience`, `ExpiresInMinutes` | Token settings |
| `Smtp:Host`, `Port`, `EnableSsl`, `UserName`, `Password` | Email server |

There are no migrations in the repository, so the database schema has to be created separately.

## Getting started

You need the .NET 8 SDK and PostgreSQL.

```bash
git clone https://github.com/UmutGuvenUslu/SehirAsistani-Backend.git
cd SehirAsistani-Backend
dotnet run --project SehirAsistani.Api --launch-profile https
```

Swagger opens at `https://localhost:7272/swagger` in the development environment. Requests from a browser are accepted from `http://localhost:5173`, the default address of the web app.

## Team

- Elif Eryıldırım
- Umut Güven Uslu
- Fatma Buse Özmen
