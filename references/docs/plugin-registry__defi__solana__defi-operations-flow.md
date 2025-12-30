Title: Operations Flow - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow

Markdown Content:
Operations Flow - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Solana

Operations Flow

[Docs](https://docs.elizaos.ai/)[REST Reference](https://docs.elizaos.ai/rest-reference/agents/create-a-new-agent)[CLI Reference](https://docs.elizaos.ai/cli-reference/overview)[Plugin Registry](https://docs.elizaos.ai/plugin-registry/overview)[Launch Resources](https://docs.elizaos.ai/launch-resources)

*   [Docs for LLMs](https://docs.elizaos.ai/llms-full.txt)

##### Getting Started

*   [Plugin System Overview](https://docs.elizaos.ai/plugin-registry/overview)
*   [Plugin Registry](https://docs.elizaos.ai/plugin-registry/registry)

##### Core Plugins

*   Bootstrap 
*   SQL 
*   Knowledge 

##### LLM Providers

*   [Language Model Configuration](https://docs.elizaos.ai/plugin-registry/llm)
*   [OpenAI Plugin](https://docs.elizaos.ai/plugin-registry/llm/openai)
*   [Anthropic Plugin](https://docs.elizaos.ai/plugin-registry/llm/anthropic)
*   [Google GenAI Plugin](https://docs.elizaos.ai/plugin-registry/llm/google-genai)
*   [Ollama Plugin](https://docs.elizaos.ai/plugin-registry/llm/ollama)
*   [OpenRouter Plugin](https://docs.elizaos.ai/plugin-registry/llm/openrouter)

##### Platform Integrations

*   Discord 
*   Telegram 
*   Twitter 
*   Farcaster 

##### DeFi Plugins

*   EVM 
*   Solana 
    *   [Overview](https://docs.elizaos.ai/plugin-registry/defi/solana)
    *   [Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/solana/complete-documentation)
    *   [Operations Flow](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow)
    *   [Examples](https://docs.elizaos.ai/plugin-registry/defi/solana/examples)
    *   [Testing Guide](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide)

On this page
*   [Overview](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#overview)
*   [Transfer Flow](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#transfer-flow)
*   [1. User Intent](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-intent)
*   [2. Action Recognition](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-action-recognition)
*   [3. Parameter Extraction](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-parameter-extraction)
*   [4. Execution Steps](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#4-execution-steps)
*   [5. Response](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#5-response)
*   [Swap Flow](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#swap-flow)
*   [1. User Intent](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-intent-2)
*   [2. Jupiter Integration](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-jupiter-integration)
*   [3. Execution](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-execution)
*   [4. Special Cases](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#4-special-cases)
*   [Portfolio Flow](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#portfolio-flow)
*   [1. User Request](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-request)
*   [2. Data Aggregation](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-data-aggregation)
*   [3. Response Format](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-response-format)
*   [Key Features](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#key-features)
*   [Real-Time Updates](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#real-time-updates)
*   [Smart Token Resolution](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#smart-token-resolution)
*   [Transaction Optimization](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#transaction-optimization)
*   [Error Handling](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#error-handling)
*   [Common Errors](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#common-errors)
*   [Safety Features](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#safety-features)

Solana

Operations Flow
===============

Copy page

How DeFi operations work in the Solana plugin

Copy page

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#overview)

Overview
------------------------------------------------------------------------------------------------

The Solana plugin processes DeFi operations through this flow:

Copy

Ask AI

```
User Message ? Action Recognition ? AI Parameter Extraction ? Execution ? Response
```

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#transfer-flow)

Transfer Flow
----------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-intent)

1. User Intent

Copy

Ask AI

```
User: Send 1 SOL to alice.sol
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-action-recognition)

2. Action Recognition

The plugin identifies transfer keywords (send, transfer, pay).
### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-parameter-extraction)

3. Parameter Extraction

AI extracts:
*   Amount: 1
*   Token: SOL
*   Recipient: alice.sol (resolves to address)

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#4-execution-steps)

4. Execution Steps

*   Resolve .sol domain if needed
*   Check balance
*   Build transaction with priority fee
*   Sign and send
*   Wait for confirmation

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#5-response)

5. Response

Copy

Ask AI

```
Agent: Successfully sent 1 SOL to alice.sol
Transaction: https://solscan.io/tx/[signature]
```

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#swap-flow)

Swap Flow
--------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-intent-2)

1. User Intent

Copy

Ask AI

```
User: Swap 10 SOL for USDC
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-jupiter-integration)

2. Jupiter Integration

*   Get quote from Jupiter API
*   Calculate output amount
*   Check price impact

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-execution)

3. Execution

*   Build swap transaction
*   Add priority fees
*   Execute and monitor

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#4-special-cases)

4. Special Cases

*   ?Swap all? - calculates max balance
*   Custom slippage - applies user preference
*   Route selection - optimizes for best price

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#portfolio-flow)

Portfolio Flow
------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#1-user-request)

1. User Request

Copy

Ask AI

```
User: What's my portfolio worth?
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#2-data-aggregation)

2. Data Aggregation

*   Fetch SOL balance
*   Get SPL token balances
*   Query prices from Birdeye API

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#3-response-format)

3. Response Format

Copy

Ask AI

```
Total Value: $X,XXX.XX (XX.XX SOL)

Token Balances:
SOL: 10.5 ($850.50)
USDC: 250.25 ($250.25)
BONK: 1,000,000 ($45.20)
```

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#key-features)

Key Features
--------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#real-time-updates)

Real-Time Updates

*   WebSocket subscriptions for balance changes
*   Automatic portfolio refresh every 2 minutes
*   Instant transaction notifications

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#smart-token-resolution)

Smart Token Resolution

*   Common symbols (USDC, USDT, BONK) auto-resolved
*   .sol domain support
*   Token metadata caching

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#transaction-optimization)

Transaction Optimization

*   Priority fees for faster confirmation
*   Compute unit optimization
*   Automatic retry on failure

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#error-handling)

Error Handling
------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#common-errors)

Common Errors

*   **Insufficient Balance**: Pre-checks prevent failed transactions
*   **Token Not Found**: Clear error messages for unknown tokens
*   **Network Issues**: Automatic retry with backoff
*   **High Slippage**: Warns before executing

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow#safety-features)

Safety Features

1.   Balance validation before execution
2.   Address verification
3.   Slippage protection
4.   Transaction simulation when possible

Was this page helpful?

Yes No

[Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/solana/complete-documentation)[Examples](https://docs.elizaos.ai/plugin-registry/defi/solana/examples)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
