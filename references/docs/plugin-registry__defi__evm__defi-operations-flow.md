Title: Operations Flow - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow

Markdown Content:
Operations Flow - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

EVM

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
    *   [Overview](https://docs.elizaos.ai/plugin-registry/defi/evm)
    *   [Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/evm/complete-documentation)
    *   [Operations Flow](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow)
    *   [Examples](https://docs.elizaos.ai/plugin-registry/defi/evm/examples)
    *   [Testing Guide](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide)

*   Solana 

On this page
*   [Overview](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#overview)
*   [Transfer Flow](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#transfer-flow)
*   [1. User Intent](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent)
*   [2. Action Recognition](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-action-recognition)
*   [3. Parameter Extraction](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-parameter-extraction)
*   [4. Execution](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#4-execution)
*   [5. Response](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#5-response)
*   [Swap Flow](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#swap-flow)
*   [1. User Intent](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent-2)
*   [2. Route Discovery](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-route-discovery)
*   [3. Execution](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-execution)
*   [Bridge Flow](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#bridge-flow)
*   [1. User Intent](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent-3)
*   [2. Bridge Route](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-bridge-route)
*   [3. Multi-Step Execution](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-multi-step-execution)
*   [Governance Flow](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#governance-flow)
*   [Proposal Creation](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#proposal-creation)
*   [Voting](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#voting)
*   [Error Handling](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#error-handling)
*   [Key Features](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#key-features)

EVM

Operations Flow
===============

Copy page

How DeFi operations work in the EVM plugin

Copy page

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#overview)

Overview
---------------------------------------------------------------------------------------------

The EVM plugin handles DeFi operations through a structured flow:

Copy

Ask AI

```
User Message ? Action Recognition ? Parameter Extraction ? Execution ? Response
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#transfer-flow)

Transfer Flow
-------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent)

1. User Intent

Copy

Ask AI

```
User: Send 0.1 ETH to alice.eth
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-action-recognition)

2. Action Recognition

The plugin identifies this as a transfer action based on keywords (send, transfer, pay).
### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-parameter-extraction)

3. Parameter Extraction

Using AI, the plugin extracts:
*   Amount: 0.1
*   Token: ETH
*   Recipient: alice.eth (will resolve to address)
*   Chain: Detected from context or defaults

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#4-execution)

4. Execution

*   Validates recipient address
*   Checks balance
*   Builds transaction
*   Estimates gas
*   Sends transaction
*   Waits for confirmation

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#5-response)

5. Response

Copy

Ask AI

```
Agent: Successfully transferred 0.1 ETH to alice.eth
Transaction: https://etherscan.io/tx/[hash]
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#swap-flow)

Swap Flow
-----------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent-2)

1. User Intent

Copy

Ask AI

```
User: Swap 1 ETH for USDC
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-route-discovery)

2. Route Discovery

*   Queries multiple DEX aggregators (LiFi, Bebop)
*   Compares routes for best output
*   Considers gas costs

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-execution)

3. Execution

*   Approves token if needed
*   Executes swap transaction
*   Monitors for completion

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#bridge-flow)

Bridge Flow
---------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#1-user-intent-3)

1. User Intent

Copy

Ask AI

```
User: Bridge 100 USDC from Ethereum to Base
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#2-bridge-route)

2. Bridge Route

*   Finds available bridge routes
*   Estimates fees and time
*   Selects optimal path

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#3-multi-step-execution)

3. Multi-Step Execution

*   Source chain transaction
*   Wait for bridge confirmation
*   Destination chain completion

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#governance-flow)

Governance Flow
-----------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#proposal-creation)

Proposal Creation

Copy

Ask AI

```
User: Create a proposal to increase treasury allocation
? Plugin creates proposal transaction with targets, values, and description
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#voting)

Voting

Copy

Ask AI

```
User: Vote FOR on proposal 42
? Plugin casts vote with correct proposal ID and support value
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#error-handling)

Error Handling
---------------------------------------------------------------------------------------------------------

The plugin handles common errors gracefully:
*   **Insufficient Balance**: Checks before attempting transaction
*   **Network Issues**: Retries with exponential backoff
*   **Invalid Addresses**: Validates all addresses before use
*   **High Slippage**: Warns user if slippage exceeds tolerance

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow#key-features)

Key Features
-----------------------------------------------------------------------------------------------------

1.   **Natural Language Processing**: Understands various ways to express intents
2.   **Multi-Chain Support**: Automatically handles chain selection
3.   **Gas Optimization**: Estimates and optimizes gas usage
4.   **Safety Checks**: Validates all parameters before execution
5.   **Real-Time Feedback**: Provides transaction status updates

Was this page helpful?

Yes No

[Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/evm/complete-documentation)[Examples](https://docs.elizaos.ai/plugin-registry/defi/evm/examples)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
