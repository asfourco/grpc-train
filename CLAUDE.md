# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A gRPC demo of a train booking system. A single Go module (`github.com/asfourco/grpc-train`, pinned to go 1.17) with three services: an API gateway (`api-gw/`) and two backends (`trains/`, `passengers/`). Backends serve hardcoded in-memory data — there is no real booking logic or persistence yet. Modeled after https://github.com/kostyay/grpc-api-gateway-example.

## Commands

```console
make proto        # regenerate all gRPC Go code (needs protoc, protoc-gen-go, protoc-gen-go-grpc)
make build        # cross-compile the 3 services into ./dist, then docker-compose build
make clean        # remove ./dist
make run-servers  # docker-compose up (gateway exposed on host port 9090)
```

Per-service proto targets: `make proto-api`, `make proto-trains`, `make proto-passengers`. The README Usage section shows the same flow (`make clean`, `make proto`, `make build`, then compose up).

There are no tests in the repo. Linting runs through pre-commit (`.pre-commit-config.yaml`): gofmt, `go mod tidy`, and golangci-lint. `.golangci.yaml` skips generated `*.pb.go` files.

## Architecture

- One binary per service directory, all listening on `0.0.0.0:9090`. Only the gateway's port is published in docker-compose.
- **The gateway owns a separate copy of the API proto.** `api-gw/api/v1/*.proto` redefines the same messages as the backend protos under different proto packages (`api.trains.v1` vs `trains.v1`), and the gateway handlers (`api-gw/trains_service.go`, `api-gw/passengers_service.go`) map fields between the two type sets by hand. Changing a backend proto usually requires updating the gateway's proto and handler mapping, then regenerating both.
- The gateway dials backends with hardcoded Docker service hostnames (`passengers:9090`, `trains:9090` in `api-gw/main.go`), so it only works inside the docker-compose network; running it locally with `go run` requires overriding those addresses.
- Generated gRPC code is **committed** under `<service>/api/goclient/v1/` and imported as `<service>/api/goclient/v1` (Go package `v1`). Never edit `*.pb.go` by hand — regenerate with protoc.

## Known build quirk

- The Makefile proto targets use `$(ROODIR)` — a typo of `ROOTDIR` — so the `rm -rf` cleanup lines expand to a no-op. Stale generated files are *not* deleted by `make proto`; remove them manually if a proto file was renamed or removed.
