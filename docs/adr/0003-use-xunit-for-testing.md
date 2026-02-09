# 3. Use xUnit for testing

**Date:** 2026-02-09

**Status:** Accepted

**Deciders:** CRISP Agent (AI-assisted)

## Context and Problem Statement

We need a testing framework for unit and integration tests to ensure code quality and prevent regressions.

## Decision

Use xUnit as the testing framework.

## Rationale

xUnit is the modern testing framework for .NET with excellent async support and extensibility.

## Alternatives Considered

| Alternative | Reason Not Chosen |
|---|---|
| NUnit | xUnit has cleaner syntax and better parallel execution |
| MSTest | xUnit is more widely adopted in the community |

## Consequences

- Tests follow framework conventions
- CI/CD pipeline runs tests on every commit
- Code coverage reports generated during builds

## Related

- **Files:** `tests/NDAWebApi.Tests`, `tests/NDAWebApi.Tests/NDAWebApi.Tests.csproj`

