# Blinkit Insight Analyser

This repository contains a Python-based project. The checked-in dependency manifest currently lists FastAPI, Google Generative AI, pandas, language detection, Google Play review scraping, PostgreSQL support, and HTTP utilities.

> **Documentation limitation:** A project README and implementation overview were not present at the inspected repository paths when this documentation was prepared. The description below is intentionally limited to what the dependency manifest establishes; it does not claim specific implemented features, endpoints, workflows, or deployment status.

## Technology indicated by dependencies

- Python web API: FastAPI and Uvicorn
- Generative AI integration: Google Generative AI SDK
- Data handling: pandas
- Language detection: langdetect
- Google Play data collection: google-play-scraper
- Database connectivity: psycopg2
- HTTP and form handling: requests, urllib3, python-multipart
- Configuration: python-dotenv

These dependencies indicate available building blocks, not proof that every package is used in the current application.

## Setup

The repository's inspected dependency manifest is `requirements.txt`. A safe starting point for a Python environment is:

```bash
python -m venv .venv
```

Activate it:

Windows:
```powershell
.venv\\Scripts\\activate
```

macOS / Linux:
```bash
source .venv/bin/activate
```

Install the listed dependencies:

```bash
pip install -r requirements.txt
```

The correct application entry point, required environment variables, database schema, and run command must be confirmed from the source code before use. Do not guess credentials or configuration names.

## Security

- Keep API keys, database credentials, and populated environment files out of Git.
- Use environment variables or an appropriate secret manager.
- Avoid storing personal or sensitive review data unless necessary and properly protected.
- See [SECURITY.md](SECURITY.md) for vulnerability reporting guidance.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution expectations.

## Licence

Original repository code and documentation are licensed under the [MIT Licence](LICENSE). Third-party dependencies and external data sources remain subject to their own terms.
