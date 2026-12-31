# TicketSystem

An open-source helpdesk and customer support ticketing system built with **ASP.NET Core (.NET 10)**, **Entity Framework Core**, **SignalR**, **JWT Authentication**, and a built-in web UI.

## Features

- **Role-Based Access Control (RBAC):** Built-in `Admin`, `SupportAgent`, and `Customer` roles powered by ASP.NET Core Identity.
- **JWT Authentication:** Secure token-based auth for REST endpoints and SignalR hubs (`access_token` query support for WebSockets).
- **Real-Time Notifications:** Live ticket updates and alerts via SignalR (`NotificationHub`).
- **Full Ticket Lifecycle:** Create, assign, comment on, rate support quality, attach files, and delete tickets.
- **Validation & Mapping:** Request validation via `FluentValidation` and DTO mapping via `AutoMapper`.
- **Interactive API Docs:** Swagger / OpenAPI UI enabled in development mode.
- **Built-in Web Frontend:** Multi-role web interface in `wwwroot/` (`admin.html`, `support.html`, `user.html`, `ticket.html`, `roles.html`, `profile.html`) with i18n support.

## Tech Stack

- **Backend:** C# / ASP.NET Core (.NET 10), Entity Framework Core (SQL Server)
- **Real-Time:** ASP.NET Core SignalR
- **Auth & Security:** ASP.NET Core Identity, JWT Bearer, BCrypt password hashing
- **Frontend:** Vanilla HTML/CSS/JS (`wwwroot/`)

## Quick Start

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/)
- SQL Server / LocalDB

### Setup & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/AmazingBaki/TicketSystem.git
   cd TicketSystem
   ```

2. Configure your connection string and JWT signing key using User Secrets or environment variables (do not commit production secrets to `appsettings.json`):
   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\\MSSQLLocalDB;Database=TicketSupportDB;Trusted_Connection=True;TrustServerCertificate=True;"
   dotnet user-secrets set "Jwt:SigningKey" "replace-with-a-strong-32-char-secret-key"
   ```

3. Run the application (EF Core migrations and default roles are applied automatically on startup):
   ```bash
   dotnet run
   ```

4. Open the Web UI or Swagger docs at `https://localhost:<port>/swagger`.

## Project Structure

- `Controllers/` — REST API endpoints (`Auth`, `Tickets`, `Comments`, `Attachments`, `Roles`, `Profile`, `SupportRatings`)
- `Services/` & `Interfaces/` — Business logic, JWT generation, file handling, and notifications
- `Hubs/` — SignalR `NotificationHub`
- `Data/` & `Migrations/` — EF Core `DbContext`, entities, and database migrations
- `DTOs/` & `Validators/` — Data transfer objects and `FluentValidation` rules
- `wwwroot/` — Static web client and i18n assets

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Licensed under the [MIT License](LICENSE).
