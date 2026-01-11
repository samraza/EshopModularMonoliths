# CLAUDE.md

This file provides guidance for Claude Code when working with this repository.

## Project Overview

EShop Modular Monoliths is a .NET 8 e-commerce application demonstrating **Modular Monolith (Modulith)** architecture with **Vertical Slice Architecture (VSA)**, **Domain-Driven Design (DDD)**, **CQRS**, and the **Outbox Pattern**.

## Architecture

### Module Structure
```
src/
├── Bootstrapper/Api/          # Main API host, composes all modules
├── Modules/
│   ├── Catalog/               # Product catalog management
│   │   ├── Catalog/           # Main module implementation
│   │   └── Catalog.Contracts/ # Public contracts for cross-module communication
│   ├── Basket/                # Shopping cart with Redis caching
│   └── Ordering/              # Order processing with DDD patterns
└── Shared/
    ├── Shared/                # Common infrastructure (DDD base classes, behaviors, exceptions)
    ├── Shared.Contracts/      # CQRS interfaces (ICommand, IQuery, ICommandHandler, IQueryHandler)
    └── Shared.Messaging/      # MassTransit integration events
```

### Key Patterns

**Vertical Slice Architecture**: Each feature is self-contained in a folder with:
- `*Handler.cs` - MediatR command/query handler
- `*Endpoint.cs` - Carter minimal API endpoint

**CQRS**: Commands and queries use MediatR with interfaces from `Shared.Contracts`:
- `ICommand<TResponse>` / `ICommandHandler<TCommand, TResponse>`
- `IQuery<TResponse>` / `IQueryHandler<TQuery, TResponse>`

**DDD**: Domain entities extend `Entity<T>` or `Aggregate<T>` from `Shared.DDD`

**Module Registration**: Each module exposes:
- `Add{Module}Module(IServiceCollection, IConfiguration)` - DI registration
- `Use{Module}Module(IApplicationBuilder)` - Middleware/pipeline configuration

## Build & Run Commands

```bash
# Build the solution
dotnet build src/eshop-modular-monoliths.sln

# Run with Docker Compose (from src/ directory)
docker compose -f docker-compose.yml -f docker-compose.override.yml up -d

# Run API locally (requires Docker services running)
dotnet run --project src/Bootstrapper/Api/Api.csproj

# Add EF Core migration (example for Catalog module)
dotnet ef migrations add MigrationName --project src/Modules/Catalog/Catalog --startup-project src/Bootstrapper/Api

# Apply migrations (auto-applied on startup via UseMigration<TContext>())
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| Framework | .NET 8, ASP.NET Core Minimal APIs |
| API Routing | Carter |
| CQRS/Mediator | MediatR |
| Validation | FluentValidation |
| ORM | Entity Framework Core 8 |
| Database | PostgreSQL (isolated schemas per module) |
| Caching | Redis (StackExchange.Redis) |
| Messaging | RabbitMQ with MassTransit |
| Identity | Keycloak (OAuth2/OpenID Connect) |
| Logging | Serilog with Seq sink |
| Mapping | Mapster |

## Docker Services

| Service | Port | Credentials |
|---------|------|-------------|
| API | 5001 | - |
| PostgreSQL | 5432 | postgres/postgres |
| Redis | 6379 | - |
| RabbitMQ | 5672, 15672 (UI) | guest/guest |
| Keycloak | 9090 | admin/admin |
| Seq | 5341, 9091 (UI) | admin/admin |

## API Endpoints

**Catalog Module** (`/products`)
- `GET /products` - List products (paginated)
- `GET /products/{id}` - Get product by ID
- `GET /products/category/{category}` - Get products by category
- `POST /products` - Create product
- `PUT /products` - Update product
- `DELETE /products/{id}` - Delete product

**Basket Module** (`/basket`)
- `GET /basket/{userName}` - Get user's basket
- `POST /basket` - Create basket
- `POST /basket/{userName}/items` - Add item to basket
- `POST /basket/checkout` - Checkout basket
- `DELETE /basket/{userName}` - Delete basket
- `DELETE /basket/{userName}/items/{productId}` - Remove item

**Ordering Module** (`/orders`)
- `GET /orders` - List orders (paginated)
- `GET /orders/{id}` - Get order by ID
- `POST /orders` - Create order
- `DELETE /orders/{id}` - Delete order

## Code Conventions

### Adding a New Feature

1. Create feature folder: `Modules/{Module}/{Domain}/Features/{FeatureName}/`
2. Add handler with query/command records:
   ```csharp
   public record MyCommand(string Data) : ICommand<MyResult>;
   public record MyResult(Guid Id);

   internal class MyCommandHandler(DbContext dbContext)
       : ICommandHandler<MyCommand, MyResult>
   {
       public async Task<MyResult> Handle(MyCommand command, CancellationToken ct) { }
   }
   ```
3. Add endpoint:
   ```csharp
   public class MyEndpoint : ICarterModule
   {
       public void AddRoutes(IEndpointRouteBuilder app)
       {
           app.MapPost("/route", async (MyRequest request, ISender sender) => { });
       }
   }
   ```

### Cross-Module Communication

- **Sync**: Use contracts from `{Module}.Contracts` project with MediatR `ISender`
- **Async**: Publish integration events via MassTransit to RabbitMQ
  - Events defined in `Shared.Messaging/Events/`
  - Handlers implement `IConsumer<TEvent>`

### Database Schemas

Each module uses an isolated PostgreSQL schema:
- Catalog: `catalog` schema
- Basket: `basket` schema
- Ordering: `ordering` schema
- Identity (Keycloak): `identity` schema

## Testing

No test projects currently exist. When adding tests:
- Unit tests for handlers
- Integration tests for endpoints using `WebApplicationFactory`
