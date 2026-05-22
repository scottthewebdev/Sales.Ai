# Sales.Ai
Sales.Ai provides AI-assisted services used by the Sales backend (embeddings, semantic search, text generation and other AI utilities). It is implemented as a .NET 10 class library / service component intended to be consumed by the larger Sales solution.

Key features
- Encapsulated AI client integration (Azure OpenAI / OpenAI compatible)
- Helpers for text embeddings, semantic search, and prompt orchestration
- Configuration-driven endpoints and model selection
- Minimal dependencies so it can be used from other services in the solution

Prerequisites
- .NET 10 SDK
- An OpenAI-compatible endpoint (Azure OpenAI or OpenAI) and credentials if you will call external models

Recommended environment variables
- For Azure OpenAI: AZURE_OPENAI_ENDPOINT, AZURE_OPENAI_KEY
- For OpenAI: OPENAI_API_KEY

Quick start (local development)
1. Restore and build the solution
   dotnet restore
   dotnet build

2. Add environment variables required by your chosen provider (PowerShell example)
   $env:AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com"
   $env:AZURE_OPENAI_KEY = "<key>"

3. Run a service that depends on Sales.Ai (example)
   dotnet run --project ..\Sales.MessageBroker\Sales.MessageBroker.csproj

Usage
- Sales.Ai is intended to be referenced by other projects in the solution. See the consuming services for examples of how the library is used (embedding creation, similarity search, generation flows).

Configuration
- Model names, endpoints, and timeouts are configured via appsettings.json or environment variables in the consuming application.
- Keep keys and secrets out of source control; use user secrets or a secrets store for local development.

Development notes
- Project structure: core AI helpers, provider adapters, and utilities.
- Unit tests (if present) should mock external AI calls.
- Keep operations idempotent; prefer batch embeddings and caching where possible to reduce API usage.

Troubleshooting
- Check logs for provider errors and model rejections.
- Verify environment variables or appsettings values are present in the consuming application.

Contributing
- Open issues or PRs in the repository. Follow the existing coding style and target .NET 10 compatibility.

License
- See repository root for license information.
