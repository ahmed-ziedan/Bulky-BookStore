# Bulky BookStore

A full-stack bookstore application built with **ASP.NET Core MVC and .NET 8**. Customers can browse a seeded catalog, manage a shopping cart, and place orders through a Stripe checkout flow. Administrative workflows support product catalog and order operations, while ASP.NET Core Identity provides account and role management.

## Features

### Customer experience

- Browse books with category, author, ISBN, and description details.
- View product descriptions and images.
- Add items to a persistent, account-linked shopping cart and adjust quantities.
- See quantity-based pricing for larger orders.
- Enter contact and shipping details during checkout.
- Complete checkout through Stripe.
- Receive order and account notifications through the configured email provider.
- Register and sign in with ASP.NET Core Identity; Facebook authentication is registered as an external provider.

### Administration and operations

- Role-based access for **Admin**, **Employee**, **Company**, and **Customer** accounts.
- Manage books, categories, company accounts, users, and orders through administration areas.
- Upload and associate multiple product images.
- Review order and payment state, update order details, and manage order fulfillment.
- Track shipping carrier and tracking number, and process cancellation or refunds where supported by the workflow.
- Seed initial roles, catalog categories, sample products, companies, and administrator setup through the database initializer.

## Technology

- **ASP.NET Core MVC** and **.NET 8**
- **Entity Framework Core 8** with SQL Server and Code First migrations
- **ASP.NET Core Identity** for authentication and role-based authorization
- Repository Pattern and Unit of Work across the data-access layer
- **Stripe.net** for hosted checkout and payment operations
- **SendGrid** through ASP.NET Core's email sender abstraction
- **Bootstrap 5**, Razor views, and TinyMCE for product content editing

## Solution architecture

The solution separates application responsibilities into projects:

| Project | Responsibility |
| --- | --- |
| `BulkyWeb` | MVC web application, customer/admin areas, authentication, and checkout |
| `Bulky.DataAccess` | EF Core context, migrations, database initialization, and repository implementations |
| `Bulky.Models` | Domain entities and view models for products, users, cart, and orders |
| `Bulky.Utility` | Shared settings, role/status constants, and email sender |

Core data entities include `Product`, `Category`, `ProductImage`, `Company`, `ApplicationUser`, `ShoppingCart`, `OrderHeader`, and `OrderDetail`. The Unit of Work coordinates repositories used by the MVC controllers.

## Run locally

### Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- SQL Server or SQL Server LocalDB
- Stripe test credentials for checkout
- SendGrid credentials for email delivery

### Configure local settings

Set configuration with .NET user secrets so credentials stay out of source control:

```powershell
dotnet user-secrets init --project BulkyWeb
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\mssqllocaldb;Database=BulkyBook;Trusted_Connection=True;TrustServerCertificate=True" --project BulkyWeb
dotnet user-secrets set "Stripe:SecretKey" "your_stripe_test_secret" --project BulkyWeb
dotnet user-secrets set "SendGrid:SecretKey" "your_sendgrid_api_key" --project BulkyWeb
```

External authentication requires valid provider credentials. Keep all provider secrets and production keys out of committed configuration.

### Restore, build, and start

From the repository root:

```bash
dotnet restore Bulky.sln
dotnet build Bulky.sln
dotnet run --project BulkyWeb
```

The application database initializer applies pending EF Core migrations and creates the initial roles and administrator setup during startup. Open the local URL printed by ASP.NET Core. Stripe payment and email flows require valid test/provider credentials.

## Project structure

```text
BulkyWeb/                 # ASP.NET Core MVC web application
  Areas/
    Admin/                # Product, category, company, user, and order management
    Customer/              # Book browsing and shopping cart
    Identity/              # Account registration and sign-in pages
Bulky.DataAccess/         # EF Core context, migrations, repositories, Unit of Work
Bulky.Models/             # Store domain models and view models
Bulky.Utility/            # Shared constants, payment settings, and email service
Bulky.sln                 # Solution file
```

## Author

**Ahmed Ziedan** — [GitHub](https://github.com/ahmed-ziedan)
