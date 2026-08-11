## Overview

EMFOS runs as a set of independent worker services (`task_generator`, `model_retriever`, `model_validator`, `cgm_worker`, etc. — see [[Source Code Management](https://github.com/Baltic-RCC/EMF/wiki/Source-Code-Management)](https://github.com/Baltic-RCC/EMF/wiki/Source-Code-Management)). Each worker can be run two ways:

- **Local machine runner** — the worker runs directly as a Python process. Useful for development and testing.
- **Dockerised approach** — each worker has its own image, built and published via the `Build and publish EMFOS workers` GitHub Actions workflow.

Both need the same external dependencies and the same `config/<service_name>/*.properties` configuration — only how the worker process itself is started differs.

## Prerequisites

Regardless of which approach you use, you'll need access to:

- RabbitMQ (message bus between workers)
- MinIO or another S3-compatible object store
- Elasticsearch / ELK
- Credentials for OPDM and EDX (model retriever)

## Option 1: Local machine runner

1. Clone the repo:
   ```
   git clone https://github.com/Baltic-RCC/EMF.git
   cd EMF
   ```
2. Install dependencies (Python version pinned in [`[.python-version](https://github.com/Baltic-RCC/EMF/blob/main/.python-version)`](https://github.com/Baltic-RCC/EMF/blob/main/.python-version)):
   ```
   uv sync
   # or: pip install -r requirements.txt
   ```
3. Set the worker's config — edit or override `config/<service_name>/*.properties` (an environment variable with the same name overrides the file value).
4. Run the worker:
   ```
   [python -m emf.<service_name>.worker]
   ```

## Option 2: Dockerised approach

Each worker under `emf/` has a matching Dockerfile under `docker/`, built and published by CI (see `.github/workflows`).

1. Build (or pull) the image for the worker you need:
   ```
   [docker build -t emf-<service_name> -f docker/<service_name>/Dockerfile .]
   ```
2. Run it, passing configuration as environment variables:
   ```
   [docker run --env-file .env emf-<service_name>]
   ```
3. [If a docker-compose.yml exists that runs several workers together, link it here instead of per-worker commands.]

## Configuration

Every worker reads its settings from `config/<service_name>/*.properties`; any environment variable with the same name overrides the corresponding file value.