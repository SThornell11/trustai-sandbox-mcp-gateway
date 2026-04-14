# Architecture

## Overview

This sandbox repository demonstrates a governed AI agent workflow:

```
Claude Code  -->  TrustLogix MCP Gateway  -->  GitHub MCP Server
   (CLI)           (policy enforcement)        (api.githubcopilot.com)
```

## Data Flow

1. Claude Code sends MCP tool calls to the TrustLogix gateway.
2. The gateway evaluates user-level policies against the requested tool and arguments.
3. Allowed calls are forwarded to GitHub MCP using a service account.
4. Denied calls return an error to Claude Code with the policy reason.
5. Gated calls (e.g., merges) pause for human approval before forwarding.

## Security Model

- Destructive tools are filtered from the tool inventory at the gateway.
- Sensitive file paths are denied based on pattern matching.
- Merges to protected branches require human approval.
- All operations are audited with user attribution from Okta.
