# zqnt-api

The public contracts of the Zequent platform (protobuf/gRPC) and the code generated from them for
Go, Java and Python, plus the telemetry 2.x <-> 3.x mapping and small helpers the SDKs share.
Customers, the SDKs and zqnt-contracts build against it. Cross-repo rules (branches, release
order, preview pins): the platform tree's `CLAUDE.md`; a contract change through every consumer:
the `zqnt-proto-change` workflow.

## Layout

```
buf.yaml        two buf modules: proto/v2 (MINIMAL lint), proto/v3 (STANDARD lint)
proto/v2/       frozen 2.x contracts, package zqnt; byte-for-byte wire/JSON compatible with 2.0.0
proto/v3/       3.x contracts, zqnt/<domain>/v3/*.proto; COMMAND_CATALOG.md + command_catalog.json
spec/           Edge Link handshake and tiny-frame specs with test vectors (*.vectors.json)
go/             module github.com/zequent/zqnt-api/go/v3: gen/ (generated, committed), telemetry/, edgelink/handshake/
java/           com.zqnt:zqnt-api (package com.zqnt.utils...); protos generated at build time, not committed
python/         package zqnt-api, module zqnt_api: generated/ (committed), telemetry.py, proto_utils.py
```

## Commands

```bash
buf build && buf lint && buf format --diff --exit-code proto/v3     # buf format -w proto/v3 fixes
buf breaking proto/v2 --against .github/buf/v2-2.0.0.binpb          # v2 must stay compatible
(cd go && go build ./... && go vet ./... && go test ./...)          # ~4 s
(cd go && go test ./telemetry -run TestADockSampleSurvivesTheRoundTrip)
(cd python && uv sync --frozen && uv run pytest -q)                 # ~2 s
(cd python && uv run pytest -q tests/test_telemetry.py -k round)
(cd python && uv run ruff check --fix . && uv run ruff format .)
export JAVA_HOME=~/.sdkman/candidates/java/21.0.2-open              # JDK 21, as in CI
(cd java && mvn -o -B -q verify)                                    # ~90 s
(cd java && mvn -o -B -q test -Dtest=TelemetrySampleMapperTest)
```

## Regenerating code (after any .proto edit, in the same PR)
```bash
(cd go && ./scripts/gen_protos.sh)     # needs exactly protoc 3.21.12, protoc-gen-go v1.36.11, protoc-gen-go-grpc v1.6.1 (checked)
(cd python && PYTHONDONTWRITEBYTECODE=1 uv run python scripts/gen_protos.py)   # grpcio-tools from uv.lock
```

Java needs nothing committed. Never hand-edit `go/gen/` or `python/zqnt_api/generated/`.

## Traps

- `proto/v2` is frozen: no field, not even an additive one. New wire data goes into `proto/v3`.
- Nothing here may import a proto from zqnt-contracts; the dependency only goes the other way.
  After a merge here, zqnt-contracts re-vendors these protos (`scripts/sync-api-protos.sh`).
- The telemetry mapping exists three times (`go/telemetry/sample.go`, `python/zqnt_api/telemetry.py`,
  `java/.../telemetry/TelemetrySampleMapper.java`); change all three together.
- `edgelink/handshake` must match the vectors in `spec/`; change code, spec and vectors together.
- uv consumers pin `zqnt-api` at the same rev as the SDK and zqnt-contracts (one source per package).

## CI (`.github/workflows/ci.yml`, skipped for Markdown-only changes)

- Protos: buf build/lint/format and v2 breaking vs 2.0.0 block; v3 breaking vs base only reports.
- Go / Python: build, vet/ruff, tests, then regenerate and fail when the committed code differs.
- Java: `mvn verify` on JDK 21. Secret scan with gitleaks.
- Every PR pushes tag `pr-<n>-<sha>` (Go/Python) and publishes `3.0.0-PR<n>-<sha>-SNAPSHOT` (Java); `<sha>` = merge commit.
- `pr-title.yml`: the PR title is the customer changelog line. Release tags: maintainer only.
