# Test API

API ASP.NET Core serverless application.

## Prerequisites

- .NET 8.0 SDK or later
- PowerShell 5.1 or later (for deployment scripts)

## Project Structure

```
test-api/
├── Controllers/          # API controllers
├── Models/              # Data models
├── Properties/          # Configuration files
├── build.ps1           # Build script
├── Program.cs          # Application entry point
├── serverless.template # AWS Lambda configuration
└── test-api.csproj     # Project file
```

## Building the Project

```powershell
dotnet build
```

## Publishing and Deployment to AWS Lambda

### 1. Build the Release Version

```powershell
dotnet build
```

### 2. Publish the Application

```powershell
dotnet publish -c Release -o ./publish
```

### 3. Create Deployment Package

```powershell
Compress-Archive -Path ./publish/* -DestinationPath ./test-api.zip -Force
```

The `test-api.zip` file can now be uploaded to AWS Lambda.

## Running Locally

```powershell
dotnet run
```

The API will be available at `http://localhost:5000` (or the port specified in `launchSettings.json`).

## API Endpoints

### Local Development
- **Health Check**: `GET /health`
- **Users**: `GET /api/users`
- **Swagger UI**: http://localhost:5000/swagger/index.html

### Production (AWS Lambda)
- **Swagger UI**: https://zhs39dav0i.execute-api.sa-east-1.amazonaws.com/prod/swagger/index.html
- **Health Check**: https://zhs39dav0i.execute-api.sa-east-1.amazonaws.com/prod/api/health

## Testing with cURL

### Health Check (Production)
```bash
curl -X GET https://zhs39dav0i.execute-api.sa-east-1.amazonaws.com/prod/api/health
```

### Users Endpoint (Production)
```bash
curl -X GET https://zhs39dav0i.execute-api.sa-east-1.amazonaws.com/prod/api/users
```

### Local Testing
```bash
# Health Check
curl -X GET http://localhost:5000/api/health

# Users
curl -X GET http://localhost:5000/api/users
```

## Swagger Documentation

The API includes Swagger/OpenAPI documentation for interactive testing:
- **Local**: Navigate to `http://localhost:5000/swagger/index.html`
- **Production**: Navigate to `https://zhs39dav0i.execute-api.sa-east-1.amazonaws.com/prod/swagger/index.html`

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
