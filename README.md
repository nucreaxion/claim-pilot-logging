# Claim Pilot Logging

Structured logging library for the Claim Pilot platform. Designed for log aggregation systems (ELK, Datadog, CloudWatch).

## Architecture

![Claim Pilot platform architecture](docs/arch.png)

This library supports **cross-cutting observability** for the platform: structured logs, correlation IDs, and FastAPI middleware align with the logging, metrics, and tracing services called out in the diagram (for example CloudWatch and distributed request tracing across services).

## Features

- Structured JSON output for aggregators
- Correlation IDs for distributed tracing
- Request-scoped context propagation (async-safe via contextvars)
- Performance timing and metrics decorators
- Sensitive data masking (passwords, tokens, SSNs, credit cards)
- FastAPI/Starlette middleware
- Multiple output formats (JSON, console, logfmt, aggregator-specific)

## Installation

```bash
pip install claim-pilot-logging
# With FastAPI middleware support:
pip install claim-pilot-logging[fastapi]
```

## Quick Start

```python
from claim_pilot_logging import setup_logging, get_logger

setup_logging(service_name="claim-pilot-backend", environment="dev")
logger = get_logger(__name__)

logger.info("Processing claim", claim_id="CLM-1001")
```

## Context Management

```python
from claim_pilot_logging import LogContext

with LogContext.request(claim_id="CLM-1001"):
    logger.info("Analyzing coverage")  # Includes claim_id + correlation_id
```

## Performance Metrics

```python
from claim_pilot_logging import timed

@timed("api.coverage_check")
async def check_coverage(claim_id: str):
    ...  # Duration is logged automatically
```

## FastAPI Middleware

```python
from fastapi import FastAPI
from claim_pilot_logging import RequestLoggingMiddleware

app = FastAPI()
app.add_middleware(RequestLoggingMiddleware)
```

## Local Development

```bash
pip install -e ".[dev]"
make test
make lint
```

## Versioning

Calendar Versioning (CalVer): `YYYY.MM.PATCH`

## Maintainer

**Justin Weber** — Blue Lambda Technologies  

This repository is maintained for the **Claim Pilot** platform (Blue Lambda University).

- **Email:** [justin.weber@bluelambdatechnologies.com](mailto:justin.weber@bluelambdatechnologies.com)

For professional inquiries, security-sensitive reports, or questions about this component, please reach out via the address above.
