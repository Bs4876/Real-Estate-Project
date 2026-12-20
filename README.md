# Real Estate Platform – AI Property Search & Booking

A full-stack real estate platform where owners publish properties for sale, rent or vacation, and customers find them through filters, semantic search and an AI chat assistant, then book them.

Built as a two-developer team project, with every layer developed jointly.

## Features

- **AI chat assistant:** a chat window on every page. The API sends the conversation history and the property catalog to a Python service, which answers in Hebrew or English and recommends only properties that exist in the catalog.
- **Semantic search:** a search box on the home page. Properties are ranked by embedding similarity with a multilingual model, so users search by meaning and not only by keywords.
- **Bookings without overlaps:** availability checks block overlapping dates, and the property page shows the occupied dates for each month.
- **Customer flows:** registration and login, filters, favorites, cart, checkout form, order history, property inquiries and a contact form.
- **Admin dashboard:** manage users, properties, categories, orders and inquiries, with statistics. Admin routes are protected on both the client and the server.
- **Email notifications** (MailKit), logging with NLog, request logging middleware and rate limiting on the API.

## Architecture

```
Angular client  ──►  ASP.NET Core Web API  ──►  SQL Server
                          │
                          └──►  AI service (FastAPI + Cohere)
                                 /chat    /search
```

The API is built in layers: **Controllers → Services → Repository → Entities**, with DTOs and AutoMapper between the layers and custom middleware for errors and admin authorization.

## Tech Stack

| Layer | Technologies |
|---|---|
| Client | Angular 21, TypeScript, PrimeNG, PrimeFlex, RxJS, SCSS |
| Server | ASP.NET Core 8 Web API, Entity Framework Core, AutoMapper, NLog, MailKit, Swagger |
| Database | SQL Server |
| AI service | Python, FastAPI, Cohere (`command-r-plus` chat, `embed-multilingual-v3.0` embeddings) |
| Tests | Server: xUnit, Moq, EF Core InMemory. Client: Vitest |

## Project Structure

```
real-estate-project/
├── RealEstateClient/     # Angular client
├── RealEstateServer/     # ASP.NET Core solution
│   ├── WebApiShop/       # API: controllers, middleware, Program.cs
│   ├── Services/         # business logic
│   ├── Repository/       # data access (EF Core, DbContext)
│   ├── Entities/         # domain models
│   ├── DTOs/             # data transfer objects
│   └── TestProject/      # unit and integration tests
└── ai_service/           # FastAPI chat and semantic search service
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server (LocalDB, Express or full)
- Node.js and npm
- Python 3.10+
- A Cohere API key

### 1. Server

1. In `RealEstateServer/WebApiShop/appsettings.json`, set the connection string to your SQL Server.
2. Set the email settings (sender address and app password) in User Secrets or environment variables, not in the repository.
3. Run the API:

```bash
cd RealEstateServer/WebApiShop
dotnet run
```

Swagger is available in development mode.

### 2. AI service

Create `ai_service/.env`:

```
COHERE_API_KEY=your-key
STORE_NAME=Your store name
STORE_DESCRIPTION=A short description of the store
```

Then run:

```bash
cd ai_service
pip install -r requirements.txt
uvicorn chat_service:app --port 8001
```

The API calls the service at `http://localhost:8001`. The chat and the semantic search both work over the featured properties (up to 50).

### 3. Client

```bash
cd RealEstateClient
npm install
npm start
```

The client expects the API at `https://localhost:44305`.

## Tests

```bash
cd RealEstateServer
dotnet test TestProject/TestProject.csproj
```

Unit tests mock the repositories; integration tests run real repositories on an in-memory database.

Client tests:

```bash
cd RealEstateClient
npm test
```

## More Documentation

- [Project overview](PROJECT_OVERVIEW.md)
- [Technical guide](TECHNICAL_GUIDE.md)
- [Server API reference](RealEstateServer/README.md)
