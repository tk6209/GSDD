# GSDD quickstart

GSDD is a specification-driven governance method for AI-assisted development. Start with a small, explicit scope before asking an agent to change code.

## Explore the repository
- [Specification template](spec-template.md)
- [Valid example](../examples/spec-valid.md)
- [Invalid example](../examples/spec-invalid.md)
- [Governance](../GOVERNANCE.md)
- [Audit contract](../AUDIT_CONTRACT.md)
- [MIT license](../LICENSE)

## First exercise
1. Read the valid and invalid examples. Identify the declared scope, objective, inputs, constraints and expected outcome.
2. Copy the template into your own workspace and describe a bounded, testable change.
3. Review the specification with the responsible owner before execution.
4. From the repository root, inspect the bootstrap CLI with `./scripts/gsdd help` and try `./scripts/gsdd verify examples/spec-valid.md` in a compatible shell.
5. Independently verify implementation outcomes against the specification and record evidence.

## Limitations
The README describes the v0.1.0 CLI as a bootstrap with structure-only verification; snapshot and audit are placeholders at that stage. This guide does not assert that commands have been run for this change, that a specification proves software safety, or that an agent is authorized merely because a structural check passes. Review the current implementation before relying on it.

Contributions: see [CONTRIBUTING.md](../CONTRIBUTING.md).
