---
name: csharp-testing
description: C# and .NET testing patterns with xUnit, FluentAssertions, mocking, integration tests, and test organization best practices.
metadata:
  origin: ECC
---

# C# project tests

Use for C# tests once the target project and behavior are known. Read [shared .NET guidance](../../../skills/evidence-based-acceptance/references/testing/dotnet-testing.md) for unit vs integration boundaries, fixtures and data fidelity.

- Follow the project’s runner and assertion conventions. Where present, use xUnit Fact for a single behavior and Theory for named boundary cases. Keep build flags and test filters consistent with the project.
- Assert public results, typed errors and relevant state after the action. Use mock interaction assertions for an actual contract. For ASP.NET Core HTTP expectations include the relevant role, status, payload and persistent result.
- Pick a compiler- and package-compatible optional pattern by heading in [preserved examples](references/examples.md). The in-memory WebApplicationFactory example demonstrates HTTP wiring. Relational behaviors require the database setup described in the shared guide.
