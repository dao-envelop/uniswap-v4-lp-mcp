# MCP server for Uniswap v4 liquidity management

`envelop-lp-insight` is the hosted MCP server of [unisafe](https://unisafe.envelop.is), by Envelop. It gives an AI agent
what it needs to run Uniswap v4 liquidity: fee APR ranking of a manager's pools, stablecoin and volatile LP strategies, position history,
collected fees and the baseline for impermanent loss.

- Endpoint: `https://unisafe.envelop.is/mcp` (HTTP transport, no API key)
- MCP Registry name: `is.envelop.unisafe/insight`
- Chains: Ethereum, Base, Arbitrum, Unichain

## Connect

Claude Code:

    claude mcp add --transport http envelop-lp-insight https://unisafe.envelop.is/mcp

Cursor (`~/.cursor/mcp.json`):

    {"mcpServers":{"envelop-lp-insight":{"url":"https://unisafe.envelop.is/mcp"}}}

## What an agent can ask

| Task | Tools |
|---|---|
| Which of a manager's pools paid best over the last 24 hours | `rank_pools` |
| Is moving a position worth it | `suggest_move` |
| Positions, collected fees, impermanent-loss baseline | `get_position_history`, `get_manager_ledger` |
| Published strategies for stablecoin and volatile pools | `list_strategies`, `get_strategy` |
| Follow a position against a strategy | `watch_*` |
| Unsigned transactions for the owner's wallet | `prepare_*` |
| Create a manager, or have a cloud operator run it | `quote_create_manager`, `create_manager`, `executor_*` |

Reads are free. Creating a manager through the relayer, the Watcher and the cloud executor are paid in USDC via x402.

## Who can move the money

Liquidity sits in a Manager: a smart-contract wallet controlled by one NFT. Only the NFT holder can withdraw. An
operator, whether a local agent or the cloud executor, can allocate, recenter, move, claim and reinvest. It cannot withdraw,
change the price oracle or add another operator. Value can still be lost to gas, slippage within the oracle's tolerance and
impermanent loss.

## Links

[Documentation for agents](https://unisafe.envelop.is/agents) ·
[Source code (GitLab)](https://gitlab.com/envelop/protocol-v2/stablelp-ui) ·
[Claude connector, read-only edition](https://claude.ai/directory/connectors/unisafe)
