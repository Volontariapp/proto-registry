# proto-registry

Single source of truth for the gRPC contracts (Protocol Buffers) of the Volontariapp platform.

## Overview

- Every gRPC request, response, entity and service used between the API gateway and the domain microservices is defined here, and only here. Microservices never define contracts locally: a payload or RPC change starts in this repository.
- Contracts are split CQRS style: each domain has separate `*.command.proto` and `*.query.proto` files for its messages, and most domains also split command and query services.
- `buf` checks the schemas (lint locally and in CI, breaking-change detection locally).
- On merge to `main`, CI generates TypeScript with `ts-proto` and opens a pull request in [npm-packages](https://github.com/Volontariapp/npm-packages) that updates `@volontariapp/contracts` (plain TypeScript types) and `@volontariapp/contracts-nest` (types plus NestJS gRPC decorators).

## Contracts

All files live under `proto/volontariapp/<domain>/`. Services are declared in `<domain>.services.proto`.

| Package | Services | Implemented by |
| :--- | :--- | :--- |
| `volontariapp.user` | `UserService`, `BadgeService` | ms-user |
| `volontariapp.event` | `EventCommandService`, `EventQueryService`, `TagCommandService`, `TagQueryService` | ms-event |
| `volontariapp.post` | `PostService` (posts and comments) | ms-post |
| `volontariapp.social` | `SocialUserNodeCommandService`, `SocialUserNodeQueryService`, `RelationshipCommandService`, `RelationshipQueryService`, `PublicationCommandService`, `PublicationQueryService`, `InteractionCommandService`, `InteractionQueryService`, `ParticipationCommandService`, `ParticipationQueryService`, `EventPostLinkCommandService`, `EventPostLinkQueryService` | ms-social |
| `volontariapp.storage` | `StorageService` | ms-storage |
| `volontariapp.ranking` | `RankingCommandService`, `RankingQueryService` | ms-ranking |
| `volontariapp.common` | none (shared messages: `geo.proto`, `pagination.proto`, `timestamp.proto`) | shared |

## Tech stack

| Technology | Role |
| :--- | :--- |
| Protocol Buffers (proto3) | Interface definition language for the contracts. |
| gRPC | Transport between the API gateway and the microservices, and between microservices. |
| Buf (config `v2`) | Lint, breaking-change detection and code generation. |
| ts-proto | `protoc-gen-ts_proto` plugin that produces TypeScript interfaces and NestJS decorators. |
| GitHub Actions | Validation and propagation of the generated contracts, through reusable workflows in [ci-tools](https://github.com/Volontariapp/ci-tools). |

## Getting started

### Prerequisites

- [Buf CLI](https://buf.build/docs/installation) (`brew install bufbuild/buf/buf`, or `npm install -g @bufbuild/buf`).
- Node.js and `ts-proto` (`npm install -g ts-proto`) if you want to run `buf generate`: `buf.gen.yaml` uses the local plugin `protoc-gen-ts_proto`, which must be on your `PATH`.

No environment variables are needed.

```bash
git clone git@github.com:Volontariapp/proto-registry.git
cd proto-registry
buf --version
```

### Lint

```bash
buf lint
```

The rules are `STANDARD` minus `PACKAGE_VERSION_SUFFIX`, `FILE_LOWER_SNAKE_CASE`, `RPC_REQUEST_STANDARD_NAME` and `RPC_RESPONSE_STANDARD_NAME` (see `buf.yaml`).

### Breaking changes

Check your change against `main` before opening a pull request. CI does not run this check, so run it locally:

```bash
buf breaking --against '.git#branch=main'
```

### Generate TypeScript locally

```bash
buf generate
```

Output goes to `gen/ts` (ignored by git). This is only useful to inspect the generated code: the published packages are produced by CI.

## CI/CD

| Workflow | Trigger | What it does |
| :--- | :--- | :--- |
| `sync-to-npm.yml` | push to `main`, pull request, manual | Calls `ci-tools/.github/workflows/proto-sync.yml`, then updates the `proto-registry` submodule in the deploy repository (on `main` only). |
| `security.yml` | push and pull request to `main`, manual | Calls the shared `security-scan.yml` workflow. |
| `emergency-reset.yml` | pull request labeled `reset` | Calls `proto-reset.yml` for a full regeneration (the head branch must start with `debug/`). |

`proto-sync.yml` works in three steps:

1. It looks for changed `proto/**.proto` files (against the base branch on a pull request, against the previous commit on a push). If none changed, everything else is skipped, so a change that touches only docs or config never regenerates the packages.
2. On a pull request with `.proto` changes, it runs `buf lint`.
3. On a push to `main` with `.proto` changes, it runs `buf generate`, copies the generated files of the changed domains (plus `common`) into `npm-packages/packages/contracts` and `npm-packages/packages/contracts-nest`, bumps both packages and opens the pull request `chore: sync proto typings` in npm-packages. That pull request must be merged and published before consumers can upgrade.

The push check compares `HEAD~1` with `HEAD`: when several commits land on `main` in one push (rebase merge), only the last one is inspected. Squash merge avoids this.

The emergency reset currently regenerates only the `user`, `post`, `event` and `common` domains (see `proto-reset.yml` in ci-tools).

## Project structure

```text
proto/volontariapp/
  common/    shared messages (geo, pagination, timestamp)
  event/     events, requirements, tags
  post/      posts and comments
  ranking/   event recommendation and user locations
  social/    Neo4j graph: follows, blocks, likes, participations
  storage/   file upload and attachment
  user/      users, badges, leaderboard
buf.yaml       module and lint configuration
buf.gen.yaml   ts-proto generation options
ci-tools/      git submodule with the shared CI
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for more on the design.

## Related repositories

- [npm-packages](https://github.com/Volontariapp/npm-packages): publishes `@volontariapp/contracts` and `@volontariapp/contracts-nest`.
- [ci-tools](https://github.com/Volontariapp/ci-tools): reusable workflows `proto-sync.yml` and `proto-reset.yml`.
- [api-gateway](https://github.com/Volontariapp/api-gateway): gRPC client of every service.
- Implementations: [ms-user](https://github.com/Volontariapp/ms-user), [ms-event](https://github.com/Volontariapp/ms-event), [ms-post](https://github.com/Volontariapp/ms-post), [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage), [ms-ranking](https://github.com/Volontariapp/ms-ranking).
- Organization: [github.com/Volontariapp](https://github.com/Volontariapp).
