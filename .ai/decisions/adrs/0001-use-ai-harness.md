# ADR 0001: Use AI Harness to Organize AI Documentation

## Status

Accepted

## Context

AI agents and humans need a predictable place to store project instructions, plans, decisions, research, verification results, vocabulary, and durable memory.
Without a shared structure, AI-facing documentation spreads across ad hoc files and becomes difficult to find, maintain, or repair.

## Decision

Use AI Harness as the canonical workspace for AI-facing project documentation.
Store AI artifacts under the paths configured in `.ai/config.json`, and route legacy or popular artifact paths through explicit `pathAliases`.

## Consequences

- Agents and humans have one source of truth for AI artifact locations.
- Existing repositories can keep legacy artifacts until `doctor --fix` moves explicitly mapped files.
- Project-specific documentation outside the harness remains untouched unless it is configured as a harness artifact.
