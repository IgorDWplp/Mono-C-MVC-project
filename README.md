
# Mono C# MVC Project — Vehicle Management

A vehicle catalogue management application developed in 2020 as an MVC architecture project for **Sfera Adria**. The project demonstrates a layered C# web application with a relational database, repository-based data access and server-rendered views.

The primary goal was to apply the **Model–View–Controller (MVC)** architectural pattern and separate the presentation layer from business logic and database operations.

## Features

- Management of vehicle manufacturers and vehicle models.
- Create, read, update and delete (CRUD) operations.
- Search by name and abbreviation.
- Sorting by name or abbreviation and paginated lists (five records per page).
- Selection of a manufacturer when creating or editing a vehicle model.
- Entity-to-DTO mapping using AutoMapper.
- Repository interfaces and dependency injection.
- Database migrations and initial data seeding with Entity Framework Core.

## Technology stack

| Technology | Purpose |
| --- | --- |
| C# | Application and data access logic |
| ASP.NET Core MVC 2.2 | Web application framework |
| .NET Standard 2.0 | Service class library |
| Entity Framework Core 2.2 | Object-relational mapping |
| Microsoft SQL Server | Relational database |
| AutoMapper 6.1.0 integration package | Entity and DTO mapping |
| Razor Views | Server-rendered user interface |
| LINQ | Querying, filtering and sorting |
| X.PagedList.Mvc.Core 8.0.5 | Pagination |
| ReflectionIT.Mvc.Paging 2.1.0 | Registered paging dependency |
| Visual Studio / NuGet | Development environment and dependencies |

## Application architecture

The main solution consists of two projects:

- **ProjectMono** — the ASP.NET Core MVC application, containing controllers, views, DTOs, configuration and database migrations.
- **Project.Service** — the service/data access library, containing domain entities, repository interfaces, repository implementations and the Entity Framework database context.

The following diagram illustrates the intended layered architecture and the repository-based flow used by the mapper and vehicle model controllers:

```mermaid
flowchart TD
    A["User / Browser"] --> B["MVC Controllers"]
    B --> C["Repository interfaces"]
    C --> D["Repository implementations"]
    D --> E["Entity Framework Core"]
    E --> F[("SQL Server")]
    B --> G["AutoMapper / DTOs"]
    G --> H["Razor Views"]
    H --> A
```

Dependency injection is configured in `Startup.cs`, where the repository interfaces are registered with scoped lifetimes:

| Interface | Implementation |
| --- | --- |
| `IVehicleMakeRepository` | `VMakeRepository` |
| `IVehicleModelRepository` | `VModelRepository` |

This structure supports separation of concerns and the Single Responsibility Principle (SRP). The repository also preserves an alternative `HomeController` implementation which accesses the database context directly, reflecting the development and refactoring stages of the original project.

## Data model

A manufacturer can have multiple vehicle models. A model references its manufacturer through `MakeId`.

```mermaid
erDiagram
    VehicleMake ||--o{ VehicleModel : has

    VehicleMake {
        int Id PK
        string Name
        string Abrv
    }

    VehicleModel {
        int Id PK
        string Name
        string Abrv
        int MakeId FK
    }
```

| Entity | Description |
| --- | --- |
| `VehicleMake` | Vehicle manufacturer, identified by name and abbreviation |
| `VehicleModel` | Vehicle model associated with a manufacturer |
| `VehicleMakeDTO` | Manufacturer data transferred to the presentation layer |
| `VehicleModelDTO` | Model data transferred to the presentation layer |

## Repository structure

```text
Mono-C-MVC-project/
├── ProjectMono/
│   ├── ProjectMono.sln
│   ├── ProjectMono/                 # MVC application
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── Views/
│   │   ├── Migrations/
│   │   ├── wwwroot/
│   │   ├── Program.cs
│   │   ├── Startup.cs
│   │   └── appsettings.json
│   └── Project.Service/             # Service and data access library
│       └── Models/
│           ├── DbContext.cs
│           ├── IVehicleMakeRepository.cs
│           ├── IVehicleModelRepository.cs
│           ├── VMakeRepository.cs
│           ├── VModelRepository.cs
│           ├── VehicleMake.cs
│           └── VehicleModel.cs
├── SQL/
│   └── Create_me.sql
├── mono/                            # Additional .NET Framework 4.7.2 project
├── dokumentcija.odt                # Original project feedback
└── README.md
```

Generated files and IDE-specific directories are omitted from this overview.

## Getting started

### Prerequisites

For reproducing the original application in an isolated development environment:

- Visual Studio with ASP.NET web development support.
- Compatible historical .NET Core 2.2 SDK/runtime and NuGet dependencies.
- Microsoft SQL Server and a test database.

> This is a historical project. .NET Core 2.2 is no longer supported. Do not deploy this version to production without upgrading its framework, dependencies and security controls.

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/IgorDWplp/Mono-C-MVC-project.git
   cd Mono-C-MVC-project
   ```

2. Open [ProjectMono/ProjectMono.sln](ProjectMono/ProjectMono.sln) in Visual Studio.
3. Restore the NuGet packages.
4. Configure the `ConnectionStrings:MyConnection` setting in the MVC application to point to a dedicated local test database. Use an environment variable or development secrets rather than committing credentials.
5. Review the [SQL script](SQL/Create_me.sql) and the existing [EF Core migrations](ProjectMono/ProjectMono/Migrations) to select the appropriate database initialization method. Do not run both blindly against an existing database.
6. Set the MVC `ProjectMono` project as the startup project and run it using Visual Studio.

These steps describe the expected setup based on the source configuration; the application has not been built or executed as part of this documentation update.

## Main application routes

| Route | Responsibility |
| --- | --- |
| `/Home/Index` | Manufacturer list through the original controller |
| `/HomeMapper/Index` | Manufacturer list using the repository and AutoMapper |
| `/VehicleModels/Index` | Vehicle model list and related management operations |

The routes follow the conventional ASP.NET Core MVC routing configured in `Startup.cs`.

## Development focus

This project was designed to demonstrate and practice:

- Model–View–Controller architecture and separation of concerns.
- Layered application design and the Repository Pattern.
- Dependency injection using interfaces.
- Object-relational mapping and relational data modelling.
- DTO mapping with AutoMapper.
- CRUD operations, asynchronous database access and LINQ.
- Search, sorting, pagination and server-rendered views.

## Status and future improvements

Historical portfolio project (2020). It retains examples from different stages of development rather than representing a production-ready solution.

Potential improvements include migrating to a supported .NET version, completing the separation of database access from controllers, moving filtering and pagination into the service layer, reviewing request validation and authorization, and adding automated tests.

## Author

**Igor Jerčić**  
[GitHub](https://github.com/IgorDWplp)

Originally developed as an MVC architecture project for Sfera Adria.

No explicit open-source license is included in this repository; public availability does not itself grant permission to reuse the code.
