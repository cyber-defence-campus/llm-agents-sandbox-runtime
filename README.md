# Sandbox Runtime

FastAPI service that creates and removes per-session Docker containers for
agent tools. The service owns container lifecycle and forwards tool requests to
the tool server inside each container. The standalone API uses a Docker socket.
Keep the API on a trusted network and apply the deployment's access controls
to its published port.

## Start here

| Topic | Guide |
| --- | --- |
| HTTP contract | [API implementation](src/sandbox_runtime/api.py) |
| Client integration | [Client example](examples/client_usage.py) |
| Development commands | [Makefile](Makefile) |

## Setup

Use Docker Engine with Compose to run the service. Keep
`llm-agents-orchestrator` as a sibling checkout because the base container
copies the orchestrator's tool server. Local Python development requires
Python 3.11 or newer and Poetry.

```sh
make run
make logs
```

The default host port is 8000. Set `SANDBOX_PORT` to change that mapping.
The running service serves the OpenAPI reference at `/docs`.
`make stop` tears down the Compose services and removes any remaining
Docker containers whose names match `platform-`, including sessions created
by another deployment on the same Docker daemon.

## Verification

Run `poetry install` and `make test` to check the Python service and client.

## API and client

| Request | Purpose |
| --- | --- |
| `GET /sandboxes` | List sessions |
| `POST /sandboxes` | Create or find a session |
| `GET /sandboxes/{session_id}/network` | Inspect an existing session's network configuration |
| `POST /execute` | Forward a named tool request to the session |
| `DELETE /sandboxes/{session_id}` | Request session removal |

The endpoint implementations and request models are in
[api.py](src/sandbox_runtime/api.py) and [models.py](src/sandbox_runtime/models.py).
The [Python client](src/sandbox_runtime/client.py) uses `SANDBOX_RUNTIME_URL`
when constructed without a URL. The [client example](examples/client_usage.py)
shows the session lifecycle and cleanup. The [terminal client](cli.py) can also
inspect and manage sessions.
