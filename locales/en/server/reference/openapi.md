---
title: OpenAPI Specification
description: "Browse the Apprise Server OpenAPI 3.2 specification locally with Swagger UI."
sidebar:
  order: 3
---

The [OpenAPI 3.2 specification](https://github.com/caronc/apprise-api/blob/master/openapi.yaml) describes the requests and responses for Apprise Server. The `openapi` field identifies the specification format. `info.version` identifies the server release.

## Browse the API Locally

Run this command from the root of the server repository.

```bash
docker compose -f docker-compose.openapi.yml up -d
```

Open [Swagger UI](http://127.0.0.1:8001/). This command starts only the documentation viewer. After **Try it out**, **Execute** sends a real request to the selected server. Use test credentials and sample data.

To stop the viewer, run `docker compose -f docker-compose.openapi.yml down`.
