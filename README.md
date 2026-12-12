# ADK Secure Agent Lab

Combined Google ADK security lab based on:

- `alphinside/adk-agent-hardening`: Model Armor, fixed read-only MCP tools, caller scope, and response masking.
- `alphinside/adk-agent-runtime-deployment`: Agent Runtime sandbox, skills, Agent Identity, private Cloud Run MCP Toolbox, and least-privilege IAM.

## Layout

- `wallet_agent/`: Model Armor + least-privilege wallet support agent.
- `runtime_spending_agent/`: Agent Runtime deployment example.
- `mcp-toolbox/`, `data/`, `scripts/`: local Model Armor lab.
- `runtime-mcp-toolbox/`, `runtime-data/`, `runtime-scripts/`: Agent Runtime lab.
- `solution/`: hardening step scripts.

## Safety

Do not commit `.env`, credentials, API keys, service-account keys, or captured traces. Use a dedicated Google Cloud project with billing controls and delete lab resources after testing.

The red-team target is external to this repository. Use it only with the lab agent and synthetic data.

## Start

See the original codelab instructions for provisioning. Run `scripts/check.sh` before setup. Runtime setup is separate: `runtime-scripts/setup.sh`.
