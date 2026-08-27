# ⚙️ LicenFlow - ASP.NET Core Web API (Backend)
The core backend service for LicenFlow — a comprehensive Driver and Vehicle Licensing System. Built using modern .NET architectures, this RESTful Web API handles authentication, licensing business logic, application procedures, database transactions, and data transfer via optimized DTOs.

## Features & Core Functionality
RESTful API Architecture: Clean, structured endpoints serving data for both Web and Desktop clients.

## Licensing Workflows: 
Endpoints for issuing, renewing, replacing, detaining, and releasing driving licenses.

## Data Transfer Objects (DTOs):
Encapsulated data transport ensuring security and strict schema compliance.

## Error Handling & Validation:
Built-in middleware validation for input data and smooth error responses.

## SQL Server Database Integration:
Scalable data access layer connected to relational database management systems.

# 🛠️ Tech Stack
Framework: ASP.NET Core Web API (.NET 8.0 / .NET 9.0)

Language: C#

Database: SQL Server / T-SQL

API Documentation: Swagger / OpenAPI

IDE: Visual Studio 2026 / Visual Studio Code

# 📂 Project Architecture
```Plaintext
Controllers/
├── ApplicationTypesController.cs
├── CountriesController.cs
├── DetainedLicensesController.cs
├── DriversController.cs
├── InternationalLicensesController.cs
├── LicenseClassesController.cs
├── LicensesController.cs
├── LocalApplicationsController.cs
├── PeopleController.cs
├── TestAppointmentsController.cs
├── TestsController.cs
├── TestTypesController.cs
├── UsersController.cs
└── WeatherForecastController.cs

DTOs/
├── ApplicationDTO.cs
├── ApplicationTypeDTO.cs
├── CountryDTO.cs
├── DetainedLicenseDTO.cs
├── DetainReleaseDtos.cs
├── DriverDTO.cs
├── InternationalLicenseDTO.cs
├── IssueLicenseDTO.cs
├── LicenseClassDTO.cs
├── LicenseDTO.cs
├── LocalDrivingLicenseApplicationDTO.cs
├── PersonDTO.cs
├── TestAppointmentDTO.cs
├── TestDTO.cs
├── TestTypeDTO.cs
└── UserDTO.cs

.gitignore
appsettings.json
DVLD_Apl_Layer.http
Program.cs
```


# ⚡ Getting Started
## 1. Prerequisites
.NET SDK (v8.0 or later)

Microsoft SQL Server

Visual Studio or VS Code

## 2. Database Setup
Restore or create the DVLD database in your SQL Server instance.

Update the connection string in appsettings.json:

`JSON
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=DVLD;Trusted_Connection=True;TrustServerCertificate=True;"
}`

# 3. Run the API locally
Clone the repository and run the project using .NET CLI:

`
git clone https://github.com/HananAlNosairat/LicenFlow-Backend.git
cd LicenFlow-Backend
dotnet run`


The API will start and provide Swagger documentation UI at:
[https://localhost:5290/swagger](http://localhost:5290/swagger/index.html)

💻 Developer
Developed and maintained by Hanan.
