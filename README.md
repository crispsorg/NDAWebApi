# NDAWebApi



## Quick Start

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)

### Setup

```bash
git clone 
cd NDAWebApi
dotnet restore
```

### Run

```bash
dotnet run
```

The application will be available at `http://localhost:8080`.

### Test

```bash
dotnet test
```

## Project Structure

```
NDAWebApi/
├── src/
│   └── NDAWebApi/
│       ├── Controllers/
│       ├── Models/
│       ├── Services/
│       └── Program.cs
├── tests/
├── docs/
├── Dockerfile
└── README.md
```

## Architecture

This project uses **AspNetCoreWebApi** as the web framework. Containerized with Docker for consistent deployments.

## CI/CD

**GitHub Actions** workflow at `.github/workflows/ci.yml`.

Pipeline stages: lint → test → build → SBOM → Docker build

The pipeline runs on every push to `main` and on pull requests.

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/healthz` | GET | Liveness probe |
| `/ready` | GET | Readiness probe |
| `/api/...` | * | Application endpoints |

API documentation is available at `http://localhost:8080/swagger` (if configured).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines.

## Security

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

*This project was scaffolded by [CRISP](https://github.com/strali/crisp).*