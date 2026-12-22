# RBI KYC Compliance RAG

A question-answering service over the RBI Know Your Customer (KYC) Directions. It answers a compliance question and cites the exact paragraph of the Directions it relied on.

## What it answers

Questions a bank's compliance or operations team would ask about KYC, for example customer due diligence, periodic updation and record keeping.

## Documents covered

- RBI KYC Directions for commercial banks
- RBI KYC Directions for small finance banks

## What it does when the documents don't cover the question

It refuses. If the Directions don't support an answer, the service says so instead of guessing. A wrong compliance answer is worse than no answer.

## Status

Module 0: FastAPI service with a `/health` endpoint, environment-based config, logging, and a Docker setup. Retrieval, citations and answering come in later modules.

## Run it

```powershell
docker compose up --build
```

Then open http://localhost:8000/health. To change the log level, set `RBI_LOG_LEVEL` (DEBUG, INFO, WARNING, ERROR or CRITICAL) before running.
