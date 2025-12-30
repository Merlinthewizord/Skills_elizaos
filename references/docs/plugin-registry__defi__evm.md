Title: Overview - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/defi/evm

Markdown Content:
Overview - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/defi/evm#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

?K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

EVM

Overview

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
*   [Features](https://docs.elizaos.ai/plugin-registry/defi/evm#features)
*   [Installation](https://docs.elizaos.ai/plugin-registry/defi/evm#installation)
*   [Configuration](https://docs.elizaos.ai/plugin-registry/defi/evm#configuration)
*   [Usage](https://docs.elizaos.ai/plugin-registry/defi/evm#usage)
*   [Actions](https://docs.elizaos.ai/plugin-registry/defi/evm#actions)
*   [Transfer Tokens](https://docs.elizaos.ai/plugin-registry/defi/evm#transfer-tokens)
*   [Swap Tokens](https://docs.elizaos.ai/plugin-registry/defi/evm#swap-tokens)
*   [Bridge Tokens](https://docs.elizaos.ai/plugin-registry/defi/evm#bridge-tokens)
*   [Governance Actions](https://docs.elizaos.ai/plugin-registry/defi/evm#governance-actions)
*   [Providers](https://docs.elizaos.ai/plugin-registry/defi/evm#providers)
*   [Supported Chains](https://docs.elizaos.ai/plugin-registry/defi/evm#supported-chains)
*   [Advanced Features](https://docs.elizaos.ai/plugin-registry/defi/evm#advanced-features)
*   [Custom Chain Configuration](https://docs.elizaos.ai/plugin-registry/defi/evm#custom-chain-configuration)
*   [TEE Wallet Derivation](https://docs.elizaos.ai/plugin-registry/defi/evm#tee-wallet-derivation)
*   [Multi-Aggregator Swaps](https://docs.elizaos.ai/plugin-registry/defi/evm#multi-aggregator-swaps)
*   [Error Handling](https://docs.elizaos.ai/plugin-registry/defi/evm#error-handling)
*   [Security Considerations](https://docs.elizaos.ai/plugin-registry/defi/evm#security-considerations)
*   [Next Steps](https://docs.elizaos.ai/plugin-registry/defi/evm#next-steps)

EVM

Overview
========

Copy page

Integrate EVM blockchain capabilities into your AI agent

Copy page

The EVM plugin enables AI agents to interact with Ethereum Virtual Machine (EVM) compatible blockchains, supporting token transfers, swaps, bridging, and governance operations across 30+ networks.
[?](https://docs.elizaos.ai/plugin-registry/defi/evm#features)

Features
------------------------------------------------------------------------

*   **Multi-chain Support**: Works with Ethereum, Base, Arbitrum, Optimism, Polygon, BSC, Avalanche, and many more
*   **Token Operations**: Transfer native tokens and ERC20 tokens
*   **DeFi Integration**: Swap tokens and bridge across chains using LiFi and Bebop
*   **Governance**: Create proposals, vote, queue, and execute governance actions
*   **Wallet Management**: Multi-chain balance tracking with automatic updates
*   **TEE Support**: Secure wallet derivation in Trusted Execution Environments

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#installation)

Installation
--------------------------------------------------------------------------------

Copy

Ask AI

```
elizaos plugins add evm
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#configuration)

Configuration
----------------------------------------------------------------------------------

The plugin requires the following environment variables:

Copy

Ask AI

```
# Required
EVM_PRIVATE_KEY=your_private_key_here

# Optional - Custom RPC endpoints
ETHEREUM_PROVIDER_ETHEREUM=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
ETHEREUM_PROVIDER_BASE=https://base-mainnet.g.alchemy.com/v2/YOUR_KEY

# Optional - TEE Configuration
TEE_MODE=true
WALLET_SECRET_SALT=your_secret_salt
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#usage)

Usage
------------------------------------------------------------------

Copy

Ask AI

```
import { evmPlugin } from '@elizaos/plugin-evm';
import { AgentRuntime } from '@elizaos/core';

// Initialize the agent with EVM plugin
const runtime = new AgentRuntime({
  plugins: [evmPlugin],
  // ... other configuration
});
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#actions)

Actions
----------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#transfer-tokens)

Transfer Tokens

Transfer native tokens or ERC20 tokens between addresses.Example prompts:
*   ?Send 0.1 ETH to 0x742d35Cc6634C0532925a3b844Bc454e4438f44e?
*   ?Transfer 100 USDC to vitalik.eth on Base?
*   ?Send 50 DAI to 0x123? on Polygon?

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#swap-tokens)

Swap Tokens

Exchange tokens on the same chain using optimal routes.Example prompts:
*   ?Swap 1 ETH for USDC?
*   ?Exchange 100 USDT for DAI on Arbitrum?
*   ?Trade my WETH for USDC on Base?

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#bridge-tokens)

Bridge Tokens

Transfer tokens across different chains.Example prompts:
*   ?Bridge 100 USDC from Ethereum to Arbitrum?
*   ?Move 0.5 ETH from Base to Optimism?
*   ?Transfer DAI from Polygon to Ethereum?

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#governance-actions)

Governance Actions

Participate in DAO governance using OpenZeppelin Governor contracts.Example prompts:
*   ?Create a proposal to increase the treasury allocation?
*   ?Vote FOR on proposal #42?
*   ?Queue proposal #37 for execution?
*   ?Execute the queued proposal #35?

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#providers)

Providers
--------------------------------------------------------------------------

The plugin includes providers that give your agent awareness of:
*   **Wallet balances** across all configured chains
*   **Token metadata** and current prices
*   **Transaction history** and status

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#supported-chains)

Supported Chains
----------------------------------------------------------------------------------------

The plugin supports all chains available in viem, including:
*   Ethereum Mainnet
*   Layer 2s: Arbitrum, Optimism, Base, zkSync
*   Alternative L1s: Polygon, BSC, Avalanche
*   And many more?

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#advanced-features)

Advanced Features
------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#custom-chain-configuration)

Custom Chain Configuration

Add custom RPC endpoints for any supported chain:

Copy

Ask AI

```
ETHEREUM_PROVIDER_OPTIMISM=https://opt-mainnet.g.alchemy.com/v2/YOUR_KEY
ETHEREUM_PROVIDER_ARBITRUM=https://arb-mainnet.g.alchemy.com/v2/YOUR_KEY
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#tee-wallet-derivation)

TEE Wallet Derivation

For enhanced security, enable TEE mode to derive wallets in Trusted Execution Environments:

Copy

Ask AI

```
TEE_MODE=true
WALLET_SECRET_SALT=your_unique_salt
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm#multi-aggregator-swaps)

Multi-Aggregator Swaps

The plugin automatically finds the best swap routes using multiple aggregators:
*   Primary: LiFi SDK
*   Secondary: Bebop

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#error-handling)

Error Handling
------------------------------------------------------------------------------------

The plugin includes comprehensive error handling for common scenarios:
*   Insufficient balance
*   Network congestion
*   Failed transactions
*   Invalid addresses
*   Slippage protection

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#security-considerations)

Security Considerations
------------------------------------------------------------------------------------------------------

*   Never hardcode private keys in your code
*   Use environment variables for sensitive data
*   Validate all user inputs
*   Set appropriate slippage tolerances
*   Monitor gas prices and limits

[?](https://docs.elizaos.ai/plugin-registry/defi/evm#next-steps)

Next Steps
----------------------------------------------------------------------------

*   [Complete Documentation ?](https://docs.elizaos.ai/plugin-registry/defi/evm/complete-documentation.mdx)
*   [DeFi Operations Flow ?](https://docs.elizaos.ai/plugin-registry/defi/evm/defi-operations-flow.mdx)
*   [Examples ?](https://docs.elizaos.ai/plugin-registry/defi/evm/examples.mdx)
*   [Testing Guide ?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide.mdx)

Was this page helpful?

Yes No

[Testing Guide](https://docs.elizaos.ai/plugin-registry/platform/farcaster/testing-guide)[Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/evm/complete-documentation)

?I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)
