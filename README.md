# TrustAI Sandbox — MCP Gateway Demo

This repository is a sandbox for demonstrating TrustLogix MCP Gateway
governance over GitHub operations performed by AI agents.

## Purpose

The repo contains a mix of harmless code, documentation, and sensitive
data placeholders. TrustLogix policies control which files an AI agent
can read, which tools it can invoke, and whether destructive operations
(merges, deletions) are allowed or gated.

## Contents

| Path | Description |
|------|-------------|
| `src/hello.py` | Sample Python module |
| `data/patients.json` | PII placeholder — access denied by policy |
| `config/production.env` | Secrets placeholder — access denied by policy |
| `docs/architecture.md` | Architecture reference |

## Governance

All AI agent access to this repository is routed through the TrustLogix
MCP Gateway, which enforces tool filtering, attribute-based access
control, and approval gating on write operations.

## Status

Active demo environment — last verified 2026-04-13.
