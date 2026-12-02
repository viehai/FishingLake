# FishingLake

[![Contributors][contributors-badge]][contributors-url]
[![Forks][forks-badge]][forks-url]
[![Stars][stars-badge]][stars-url]
[![Issues][issues-badge]][issues-url]

<h3 align="center">FishingLake</h3>
<p align="center">
  A Windows desktop application for fishing pond owners to manage ponds, customer bookings and daily operations.
</p>
<p align="center">
  <a href="https://github.com/viehai/FishingLake/issues">Report Bug</a> &middot;
  <a href="https://github.com/viehai/FishingLake/issues/new">Request Feature</a>
</p>

---

<details>
<summary>Table of Contents</summary>

1. [About The Project](#about-the-project)
2. [Built With](#built-with)
3. [Key Features](#key-features)
4. [User Roles](#user-roles)
5. [Architecture](#architecture)
6. [Screenshots](#screenshots)
7. [Getting Started](#getting-started)
8. [Database Design](#database-design)
9. [Testing](#testing)
10. [Known Limitations](#known-limitations)
11. [Contributors](#contributors)

</details>

## About The Project

FishingLake brings pond records, walk-in bookings and customer visit history into one desktop workspace. Pond owners can maintain their own ponds, record cash payments, identify returning customers and monitor today's activity without keeping separate paper records.

The project demonstrates a WPF interface, a business service layer, repository interfaces and relational persistence with Entity Framework Core. Its core business rules include checking remaining pond capacity and applying a loyalty discount based on a customer's booking history with the same owner. The existing application windows use the display name **FishingHub**.

## Built With

### Languages and desktop application

[![C#][csharp-badge]](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![XAML][xaml-badge]](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/xaml/)
[![.NET][dotnet-badge]](https://dotnet.microsoft.com/)
[![WPF][wpf-badge]](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/)

### Database and data access

[![SQL Server][sqlserver-badge]](https://www.microsoft.com/en-us/sql-server)
[![Entity Framework Core][efcore-badge]](https://learn.microsoft.com/en-us/ef/core/)
[![Microsoft.Extensions.Configuration][configuration-badge]](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration)

### Testing and development tools

[![xUnit.net][xunit-badge]](https://xunit.net/)
[![Moq][moq-badge]](https://github.com/devlooped/moq)
[![Coverlet][coverlet-badge]](https://github.com/coverlet-coverage/coverlet)
[![NuGet][nuget-badge]](https://www.nuget.org/)
[![Git][git-badge]](https://git-scm.com/)

| Area | Implementation and versions |
| --- | --- |
| Languages | C# and XAML. No explicit `LangVersion` is set; the [target framework defaults](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-versioning) are C# 12 for the application/libraries and C# 13 for tests. |
| Desktop UI | WPF on `net8.0-windows`; built-in controls, data binding and value converters. |
| Business logic | A C# class library targeting `net8.0`, with services for users, ponds, bookings, customers and history. |
| Persistence | SQL Server; Entity Framework Core, SQL Server provider, Design and Tools packages **9.0.6**. The SQL script does not pin a SQL Server release. |
| Configuration dependencies | `Microsoft.Extensions.Configuration` and `.Json` **9.0.6** are declared. `appsettings.json` is copied to the output, but the context currently uses a connection string in `OnConfiguring` instead. |
| Tests | `net9.0`; xUnit **2.9.2**, Moq **4.20.72**, Microsoft.NET.Test.Sdk **17.12.0**, Visual Studio test runner **2.8.2** and Coverlet collector **6.0.2**. |

Authentication is implemented locally with phone/password lookup and an owner-role check. Payments are recorded as **cash** with a payment timestamp. The source contains no web frontend, HTTP API, payment gateway, external service integration, AI or computer vision dependency.

## Key Features

### Owner registration and access

Register an owner account with a name, Vietnamese mobile number and password. Registration checks required fields, phone format and duplicate phone numbers. Sign-in permits only accounts with the pond owner role to open the dashboard.

### Pond and fish species management

Create and edit pond names, locations, descriptions, capacity and fish species assignments from the existing species catalog. Each new pond belongs to the signed-in owner. Hide and restore ponds through an `IsDeleted` flag; hidden rows remain visible with reduced opacity, and their Book/Edit buttons are disabled.

### Booking and loyalty rules

Record a customer's name, phone, booking date, price and optional note. The booking form validates required information, phone format and a non-negative price, and offers dates from today onward. The service reuses a user by phone or creates a customer record, rejects a missing/full pond, records the booking and decrements the pond's remaining capacity.

VIP eligibility is calculated from **at least five existing bookings with the same owner**, across that owner's ponds. An eligible booking receives **20% off**, so a price of 100,000 VND becomes 80,000 VND. The discount starts on the sixth booking when the customer already has five records. A blank note receives an end-of-day expiry message; this is stored text rather than an automatic expiry process.

### Customer records and booking history

View customers derived from the owner's bookings, search by name or phone, and see calculated visit counts and VIP status. Customers are sorted by VIP status, then booking count. Booking history shows the customer, pond, date and price, with name/phone keyword search scoped to the owner.

### Daily operating overview

The dashboard shows today's recorded revenue, distinct customers and booking count for the signed-in owner. Revenue sums prices for today's booking date where a payment timestamp exists. Pond availability and these figures reload after the booking dialog closes.

## User Roles

| Role | Responsibilities | Key Permissions |
| --- | --- | --- |
| Pond owner (`Role = 1`) | Operate ponds and record customer visits. | Register/sign in, create and maintain owned ponds, hide/restore ponds, record bookings, and view owner-scoped customers, history and daily figures. |
| Customer (`Role = 2`) | Represent an angler in booking records. | Created automatically when a booking uses a new phone number. Has no customer-facing workspace and cannot enter the owner dashboard. |

The login window checks the role; owner IDs scope the normal dashboard, customer and history queries. Repository methods also expose some unscoped operations, so this is application-level access control rather than a separate authorization service. VIP is a calculated loyalty status, not an additional login role.

## Architecture

FishingLake is a layered desktop application with a WPF presentation project, a Business Logic Layer (BLL) and a Data Access Layer (DAL). All application layers execute in the desktop process; SQL Server provides persistence.

```mermaid
flowchart LR
    owner["Pond owner"] --> ui["WPF windows and code-behind"]
    ui --> services["BLL services: validation, booking and loyalty rules"]
    services --> contracts["Repository interfaces"]
    contracts --> repositories["DAL repository implementations"]
    repositories --> context["EF Core DbContext"]
    ui -->|"Species catalog in DetailWindow"| context
    context --> db[("SQL Server / FishingManagement")]
```

Services receive repository interfaces through constructors, which enables mocking in BLL tests. Windows instantiate the services and concrete repositories directly. Repositories perform LINQ queries and persistence through `FishingManagementContext`. The pond details window also queries the fish species catalog directly through the context. The UI uses event handlers and data binding in code-behind; there is no separate ViewModel layer.

### Project structure

```text
FishingLake/
├── README.md
├── FishingManagement.sql             # Schema, sample records and inspection queries
├── Fishing_Lake/
│   ├── Fishing_Lake.sln              # Four-project Visual Studio solution
│   ├── Fishing_Lake/                # WPF executable
│   │   ├── App.xaml                 # Starts LoginWindow
│   │   ├── *.xaml / *.xaml.cs        # Login, registration and operating windows
│   │   ├── Converters/              # Hidden-row opacity and button state
│   │   └── appsettings.json          # Copied settings; not used by the context
│   ├── FishingLake.BLL/
│   │   └── Services/                # Business rules and owner-scoped reporting
│   ├── FishingLake.DAL/
│   │   ├── Models/                  # Five relational entity types
│   │   ├── Repositories/            # Interfaces and EF Core implementations
│   │   └── FishingManagementContext.cs
│   └── FishingLake.Tests/
│       ├── BLL/                     # Service tests using Moq
│       └── DAL/                     # Tests using the configured SQL Server
├── docs/assets/readme/screenshots/   # Images used in this README
└── images/                          # Original application screenshots
```

## Screenshots

These are existing application captures from the repository, showing the FishingHub display name and historical example data.

### Owner dashboard

Today's figures and the owner's pond list, including a hidden pond with a Restore action.

![Owner dashboard showing daily revenue, customers, bookings and pond actions](docs/assets/readme/screenshots/dashboard.png)

| Sign in | Owner registration |
| :---: | :---: |
| <img src="docs/assets/readme/screenshots/login.png" alt="Phone and password sign-in window" width="440"> | <img src="docs/assets/readme/screenshots/register.png" alt="Owner registration with name, phone and password fields" width="440"> |

| Booking confirmation | VIP discount |
| :---: | :---: |
| <img src="docs/assets/readme/screenshots/booking.png" alt="Cash booking confirmation with an end-of-day expiry message" width="440"> | <img src="docs/assets/readme/screenshots/bookingVIP.png" alt="VIP booking confirmation reducing 100,000 VND to 80,000 VND" width="440"> |

| Customer overview | Booking history |
| :---: | :---: |
| <img src="docs/assets/readme/screenshots/customerList.png" alt="Customer list with search, VIP status and visit counts" width="440"> | <img src="docs/assets/readme/screenshots/bookingHistory.png" alt="Searchable booking history with customer, pond, date and price" width="440"> |

| Create a pond | Edit species assignments |
| :---: | :---: |
| <img src="docs/assets/readme/screenshots/add.png" alt="New pond form with location, capacity, description and fish species" width="440"> | <img src="docs/assets/readme/screenshots/edit.png" alt="Pond editor with a fish species selection dropdown" width="440"> |

## Getting Started

The following commands use **PowerShell from the repository root**. Setup requires a local SQL Server database and one manual connection configuration step because the current context does not read external settings.

### Prerequisites

| Requirement | Notes |
| --- | --- |
| Windows | Required by the WPF application. |
| .NET SDK | .NET 8 SDK for the application; SDK 9 or later to build the entire solution, including `net9.0` tests. No SDK is pinned by `global.json`. |
| Runtime | .NET 8 Windows Desktop Runtime to run the app; .NET 9 Runtime if running the test project. |
| SQL Server | A local instance. The example below uses Express LocalDB, Windows authentication and the default `MSSQLLocalDB` instance. |
| Database tools | `SqlLocalDB` and `sqlcmd` for the commands below, or SQL Server Management Studio to execute the prepared script manually. |
| Git and NuGet access | Clone the source and restore declared packages. Visual Studio with the **.NET desktop development** workload is optional. |

### Clone and install dependencies

```powershell
git clone https://github.com/viehai/FishingLake.git
cd FishingLake
dotnet restore .\Fishing_Lake\Fishing_Lake\Fishing_Lake.csproj
```

Restoring this project also restores the referenced BLL and DAL libraries. Tests have their own restore command in [Testing](#testing).

### Set up the database

The repository supplies a SQL script rather than EF migrations. Its `Pond` definition is missing a comma between `OwnerId` and `IsDeleted`, and its sample ponds depend on a seeded owner account. The commands below prepare a temporary local copy that corrects that comma and omits seeded users, ponds and pond/fish assignments. They retain the schema and fish species catalog, so you can register your own owner and add ponds through the application.

Use a fresh local instance where `FishingManagement` does not already exist; the script creates this database and is not repeatable against an existing one.

```powershell
SqlLocalDB start MSSQLLocalDB

$setupSql = Get-Content .\FishingManagement.sql -Raw
$setupSql = $setupSql -replace 'REFERENCES Users\(Id\)\s+(?=IsDeleted)', "REFERENCES Users(Id),`r`n    "
$setupSql = $setupSql -replace '(?is)INSERT\s+INTO\s+(?:Users|Pond|PondFish)\b.*?;', ''
$setupFile = Join-Path $env:TEMP 'FishingLake.local.sql'
Set-Content -LiteralPath $setupFile -Value $setupSql -Encoding utf8

sqlcmd -S '(localdb)\MSSQLLocalDB' -E -C -b -f 65001 -i $setupFile
```

For another instance, change `-S` and use the same server in the connection configuration below. Alternatively, open the generated temporary script in SQL Server Management Studio and execute it against that instance. The original repository SQL file is left intact.

### Configure the local connection

Open [`FishingManagementContext.cs`](Fishing_Lake/FishingLake.DAL/FishingManagementContext.cs). In your local checkout, replace the `UseSqlServer(...)` call inside `OnConfiguring` with the following Windows-authenticated example:

```csharp
optionsBuilder.UseSqlServer(
    @"Server=(localdb)\MSSQLLocalDB;Database=FishingManagement;Integrated Security=True;TrustServerCertificate=True");
```

This example is for local development. The database name must match the setup script. `appsettings.json` contains a `ConnectionStrings:DefaultConnectionStringDB` entry, but changing that file, environment variables or user secrets alone does not change the active connection: no configuration loader is wired into the context. Keep any machine-specific connection changes local and do not commit credentials.

### Build and run

```powershell
dotnet build .\Fishing_Lake\Fishing_Lake\Fishing_Lake.csproj
dotnet run --project .\Fishing_Lake\Fishing_Lake\Fishing_Lake.csproj
```

The **Login** desktop window opens; there is no browser URL or HTTP server. Choose **Create Account**, register a new owner with a valid Vietnamese mobile number, then sign in. Add a pond, assign species from the catalog and use **Book** to record a customer visit. **Customers** and **Booking History** open the corresponding owner-scoped lists.

## Database Design

The EF Core models and [`FishingManagement.sql`](FishingManagement.sql) define five entities:

| Entity | Purpose and relationships |
| --- | --- |
| `Users` | Owner and customer records, with a unique phone number and numeric role. An owner can have many ponds; a user can have many bookings. |
| `Pond` | An owner's pond, its location, remaining capacity and hidden flag. Each pond can have many bookings and species assignments. |
| `FishSpecies` | Species catalog with name, description and optional average weight. |
| `PondFish` | Join records connecting ponds and species through `PondId` and `FishId`. |
| `Bookings` | Links a user to a pond with booking date, note, price, payment time and method. |

Customer visit counts and VIP status in the UI are derived from the owner's booking records, rather than relying on the stored `Users.TotalBookings` and `Users.IsVIP` fields. Capacity is a mutable value on the pond, not a per-date availability table.

## Testing

The test project contains xUnit service tests with Moq and DAL tests that connect to the configured SQL Server. **The suite currently has a compilation blocker:** [`CustomerServiceTests.cs`](Fishing_Lake/FishingLake.Tests/BLL/CustomerServiceTests.cs) calls `GetCustomers()`, while the implemented service exposes `GetCustomersByOwner(int ownerId, string keyword = "")`. That test needs updating before any filtered run or coverage collection can execute.

With a .NET 9-capable SDK/runtime and that test corrected, these commands restore the test project and run the BLL test classes without the DAL database tests:

```powershell
dotnet restore .\Fishing_Lake\FishingLake.Tests\FishingLake.Tests.csproj
dotnet test .\Fishing_Lake\FishingLake.Tests\FishingLake.Tests.csproj --filter 'FullyQualifiedName~ServiceTests'
```

The implemented service cases cover VIP discount messaging, duplicate-phone registration, failed authentication, repository delegation and history keyword routing. The VIP test asserts a formatted amount and can depend on the current culture.

DAL tests use concrete repositories, and one inserts a booking referencing user/pond ID `1` without cleanup. Run the full suite only against a disposable, separately prepared database with those records, after pointing the context at it:

```powershell
dotnet test .\Fishing_Lake\FishingLake.Tests\FishingLake.Tests.csproj
dotnet test .\Fishing_Lake\FishingLake.Tests\FishingLake.Tests.csproj --collect:"XPlat Code Coverage"
```

No passing test or coverage result is claimed here.

## Known Limitations

- Passwords are stored and compared directly despite the field name `PasswordHash`; password hashing is not implemented. The current login flow is suitable for a local learning/demo setup and needs hardening before real deployment.
- Database configuration is embedded in `OnConfiguring`. External configuration loading and EF migrations are not implemented; the SQL setup correction is described above.
- Capacity decreases for each booking regardless of its date. There is no automatic daily reset, cancellation/refund workflow or scheduled booking expiry. Concurrent capacity updates have no explicit concurrency protection.
- Hidden pond restrictions are enforced by dashboard controls; booking services do not independently check the hidden flag or the current owner's identity.
- Daily figures are snapshots refreshed by the UI. Weekly trend charts and an automatic background refresh are not implemented.
- The test project needs the service API update described in [Testing](#testing). Customer self-service, an administrator workspace and online payments are outside the current implementation.

## Contributors

The original README credits **Chu Việt Hải** as the author. See the [GitHub contributors graph][contributors-url] for repository contribution history.

[contributors-badge]: https://img.shields.io/github/contributors/viehai/FishingLake?style=for-the-badge
[contributors-url]: https://github.com/viehai/FishingLake/graphs/contributors
[forks-badge]: https://img.shields.io/github/forks/viehai/FishingLake?style=for-the-badge
[forks-url]: https://github.com/viehai/FishingLake/forks
[stars-badge]: https://img.shields.io/github/stars/viehai/FishingLake?style=for-the-badge
[stars-url]: https://github.com/viehai/FishingLake/stargazers
[issues-badge]: https://img.shields.io/github/issues/viehai/FishingLake?style=for-the-badge
[issues-url]: https://github.com/viehai/FishingLake/issues
[csharp-badge]: https://img.shields.io/badge/C%23-512BD4?style=for-the-badge
[xaml-badge]: https://img.shields.io/badge/XAML-0C54C2?style=for-the-badge
[dotnet-badge]: https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[wpf-badge]: https://img.shields.io/badge/WPF-Windows_Desktop-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[sqlserver-badge]: https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge
[efcore-badge]: https://img.shields.io/badge/Entity_Framework_Core-9.0.6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[configuration-badge]: https://img.shields.io/badge/.NET_Configuration-9.0.6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[xunit-badge]: https://img.shields.io/badge/xUnit.net-2.9.2-5E5E5E?style=for-the-badge
[moq-badge]: https://img.shields.io/badge/Moq-4.20.72-624A8E?style=for-the-badge
[coverlet-badge]: https://img.shields.io/badge/Coverlet-6.0.2-2E7D32?style=for-the-badge
[nuget-badge]: https://img.shields.io/badge/NuGet-004880?style=for-the-badge&logo=nuget&logoColor=white
[git-badge]: https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white
