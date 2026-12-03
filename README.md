# luo-ai

A personal AI creation platform starter for image generation, video editing and subtitles, multi-provider model access, usage-based credits, and future model fine-tuning.

## Defaults

- Web: Next.js, TypeScript, port 3000
- API: FastAPI, Python, port 8000
- Data/services: PostgreSQL, Redis, Docker Compose
- Billing: Stripe integration planned (credits); no payment processing is enabled in this scaffold
- Auth: email/OAuth integration planned; authentication is not yet enabled
- Models: provider-neutral API foundation; connect hosted and local models in later milestones
- License: MIT

## Run locally

Requirements: Docker Desktop or Docker Engine with the Compose plugin.

```bash
cp .env.example .env
docker compose up --build
```

Then open http://localhost:3000 and http://localhost:8000/health. The API docs are at http://localhost:8000/docs.

## Project status

This is the initial development scaffold. It includes a Next.js landing page, a FastAPI health endpoint, container definitions, and environment-variable templates. Login, Stripe billing, media generation/editing, model execution, and training are not implemented yet; they are planned as incremental milestones. Never put API keys or secrets in source control.

## Roadmap

1. Scaffold web/API and local developer environment.
2. Add accounts, authentication, PostgreSQL persistence, and job status tracking.
3. Add provider adapters and image/video/subtitle workflows with background workers.
4. Add usage metering and Stripe credits, including server-side verification and idempotency.
5. Add local model runners and isolated LoRA training jobs with resource limits.

## License

MIT. See [LICENSE](LICENSE).
