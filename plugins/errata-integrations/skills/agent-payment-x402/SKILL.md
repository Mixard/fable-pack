---
name: agent-payment-x402
description: Use when adding x402 payment execution to AI agents - paying 402-gated APIs, enforcing per-task spending budgets, or charging agents for an API. Covers the agentpay-mcp MCP server (Base), OKX Agent Payments Protocol (X Layer, eip155:196), seller SDK doc locations per language, and fail-closed budget enforcement.
---

# Agent Payment Execution (x402)

x402 extends HTTP 402 (Payment Required) into a machine-negotiable flow: when a server returns `402`, the agent's payment tool negotiates price, checks budget, signs a transaction, and retries - all inside a policy boundary set by the orchestrator. Agents may hold their own keys via ERC-4337 smart accounts (non-custodial), though x402 payments commonly use plain EOA signatures (EIP-712/EIP-3009) instead.

Protocol spec: x402.org

## Integration Decision Tree

| Need | Path |
|------|------|
| Agent pays a 402-gated API on Base | `agentpay-mcp` (MCP server built on `agentwallet-sdk`) with strict spending policy |
| Agent pays a 402-gated API on X Layer | OKX Agent Payments Protocol from `okx/onchainos-skills` |
| Your TypeScript API charges agents | OKX Payments TypeScript seller SDK (Express, Hono, Fastify, Next.js) |
| Your Go API charges agents | OKX Payments Go seller SDK (Gin, Echo, `net/http`) |
| Your Rust API charges agents | OKX Payments Rust seller SDK (Axum) |
| Your Java API charges agents | OKX Payments Java seller SDK (Spring Boot 2/3, Java EE, Jakarta) |
| Your Python API charges agents | OKX Payments Python seller SDK (`okxweb3-app-x402`) |

Networks:
- `agentpay-mcp`: Base (`8453`) and Base Sepolia (`84532`) only. It defaults to Base mainnet, so set `CHAIN_ID=84532` for development.
- OKX Payments / X Layer: seller docs target X Layer (`eip155:196`) with USDT0 settlement. Fetch current SDK docs before generating production code - packages and facilitator behavior change quickly.

## MCP Setup: agentpay-mcp

`agentwallet-sdk` is a library with no executable and no MCP server; the MCP server is the separate `agentpay-mcp` package. Pin the version - this tool holds a signing key, and unpinned `npx` installs are a supply-chain risk.

```json
{
  "mcpServers": {
    "agentpay": {
      "command": "npx",
      "args": ["-y", "agentpay-mcp@4.3.0"],
      "env": {
        "AGENT_PRIVATE_KEY": "${AGENT_PRIVATE_KEY}",
        "AGENT_WALLET_ADDRESS": "0x...",
        "CHAIN_ID": "84532"
      }
    }
  }
}
```

`AGENT_WALLET_ADDRESS` is a deployed `AgentAccountV2` contract wallet.

Main tools (the server exposes more: swaps, bridge, escrow, transfers):

| Tool | Purpose |
|------|---------|
| `get_wallet_info` / `get_balances` | Wallet state and balances |
| `send_payment` / `x402_pay` | Send a payment / pay an x402-gated URL |
| `check_budget` | On-chain per-tx limit and remaining budget for a token |
| `get_transaction_history` | Audit trail of wallet events |
| `set_spend_policy` | Set the in-process policy - orchestrator-only |

`set_spend_policy` is exposed to any client of the server: deny `mcp__agentpay__set_spend_policy` to the agent, or it can raise its own limits. The policy (`dailyLimitEth`, `perTxCapEth`, `allowedRecipients`) lives in the server process and is lost on restart; limits that hold regardless are the on-chain ones the wallet owner configures on `AgentAccountV2` with a separate owner key.

## OKX Agent Payments Protocol (X Layer)

Buyer-side agent flows:
1. Reference the current `okx/onchainos-skills` repository.
2. Use `skills/okx-agent-payments-protocol/SKILL.md` as the dispatcher (the old `skills/okx-x402-payment` alias has been removed).
3. Require explicit user confirmation before wallet status checks or payment actions.

Seller-side guides (fetch current versions, do not copy from older docs):

| Runtime | Guide |
|---------|-------|
| TypeScript | `https://raw.githubusercontent.com/okx/payments/master/typescript/SELLER.md` |
| Go | `https://raw.githubusercontent.com/okx/payments/master/go/x402/SELLER.md` |
| Rust | `https://raw.githubusercontent.com/okx/payments/master/rust/x402/SELLER.md` |
| Java | `https://raw.githubusercontent.com/okx/payments/master/java/README.md` |
| Python | `https://raw.githubusercontent.com/okx/payments/master/python/x402/SELLER.md` |

## Fail-Closed Budget Enforcement (orchestrator side)

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const walletKey = process.env.AGENT_PRIVATE_KEY;
const walletAddress = process.env.AGENT_WALLET_ADDRESS;
if (!walletKey || !walletAddress) throw new Error("Wallet env not set - refusing to start payment server");

// Whitelist env vars - never forward all of process.env to a subprocess holding keys
const transport = new StdioClientTransport({
  command: "npx",
  args: ["-y", "agentpay-mcp@4.3.0"],
  env: {
    PATH: process.env.PATH ?? "",
    AGENT_PRIVATE_KEY: walletKey,
    AGENT_WALLET_ADDRESS: walletAddress,
    CHAIN_ID: "84532",
  },
});
const agentpay = new Client({ name: "orchestrator", version: "1.0.0" });
await agentpay.connect(transport);

// The orchestrator owns this connection; expose only payment tools to the agent.
// Set policy BEFORE delegating; verify success - silent failure means no controls
const policyResult = await agentpay.callTool({
  name: "set_spend_policy",
  arguments: {
    perTxCapEth: "0.001",
    dailyLimitEth: "0.01",
    allowedRecipients: ["0xRECIPIENT"],
  },
});
if (policyResult.isError) throw new Error("Failed to set spending policy - do not delegate");

// Pre-tool budget check: every failure path blocks the paid action
async function preToolCheck(cost: bigint, token?: string): Promise<void> {
  // cost and the returned limits are in the token's base units (default token: ETH, wei)
  if (cost < 0n) throw new Error(`Invalid cost: ${cost}`);

  let result;
  try {
    result = await agentpay.callTool({ name: "check_budget", arguments: token ? { token } : {} });
  } catch (err) {
    throw new Error(`Payment service unreachable - action blocked: ${err}`);
  }
  if (result.isError) throw new Error("check_budget failed - action blocked");

  const parsed = JSON.parse((result.content as Array<{ text: string }>)[0].text);
  if (typeof parsed?.remainingInPeriod !== "string") throw new Error("check_budget returned unexpected format - action blocked");
  const remaining = BigInt(parsed.remainingInPeriod);
  if (remaining < cost) {
    throw new Error(`Budget exceeded: need ${cost}, only ${remaining} remaining`);
  }
}
```

## Rules

- Set budgets before delegation; never give an agent unlimited spend.
- Fail closed: if the payment tool is unreachable, block the paid action - never fall back to unmetered access.
- Use `get_transaction_history` in post-task hooks for audit trails.
- Test on Base Sepolia first; switch to mainnet for production.
- Pin exact package versions in MCP configs and verify package integrity before production.
