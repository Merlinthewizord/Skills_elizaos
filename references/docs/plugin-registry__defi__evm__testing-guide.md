Title: Testing Guide - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide

Markdown Content:
Testing Guide - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

EVM

Testing Guide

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
*   [Testing Philosophy](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#testing-philosophy)
*   [Safe Testing Practices](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#safe-testing-practices)
*   [1. Start Small](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#1-start-small)
*   [2. Test on Low-Cost Chains First](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#2-test-on-low-cost-chains-first)
*   [3. Progressive Testing](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#3-progressive-testing)
*   [Testing Checklist](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#testing-checklist)
*   [Environment Setup](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#environment-setup)
*   [Basic Tests](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#basic-tests)
*   [Swap Testing](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#swap-testing)
*   [Error Handling](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#error-handling)
*   [Monitoring Results](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#monitoring-results)
*   [Common Issues](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#common-issues)
*   [?Insufficient funds for gas?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dinsufficient-funds-for-gas%E2%80%9D)
*   [?Transaction underpriced?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dtransaction-underpriced%E2%80%9D)
*   [?Nonce too low?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dnonce-too-low%E2%80%9D)
*   [Production Readiness](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#production-readiness)

EVM

Testing Guide
=============

Copy page

How to test the EVM plugin safely on real networks

Copy page

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#testing-philosophy)

Testing Philosophy
----------------------------------------------------------------------------------------------------------

The best way to test DeFi plugins is with small amounts on real networks. Test networks often have reliability issues and don?t reflect real-world conditions.
[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#safe-testing-practices)

Safe Testing Practices
------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#1-start-small)

1. Start Small

Always test with minimal amounts first:
*   0.001 ETH for transfers
*   $1-5 worth of tokens for swaps
*   Smallest viable amounts for bridges

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#2-test-on-low-cost-chains-first)

2. Test on Low-Cost Chains First

Start testing on chains with low transaction fees:
*   Polygon: ~$0.01 per transaction
*   Base: ~$0.05 per transaction
*   Arbitrum: ~$0.10 per transaction

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#3-progressive-testing)

3. Progressive Testing

Copy

Ask AI

```
1. Test basic transfers first
2. Test token transfers
3. Test swaps with small amounts
4. Test bridges last (they're most complex)
```

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#testing-checklist)

Testing Checklist
--------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#environment-setup)

Environment Setup

Copy

Ask AI

```
# Use a dedicated test wallet
EVM_PRIVATE_KEY=test_wallet_private_key

# Start with one chain
ETHEREUM_PROVIDER_BASE=https://base-mainnet.g.alchemy.com/v2/YOUR_KEY
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#basic-tests)

Basic Tests

1.   **Wallet Connection**Copy  Ask AI   ```
User: What's my wallet address?
Agent: [Should show your wallet address]
```    
2.   **Balance Check**Copy  Ask AI   ```
User: What's my balance?
Agent: [Should show balances across configured chains]
```    
3.   **Small Transfer**Copy  Ask AI   ```
User: Send 0.001 ETH to [another test address]
Agent: [Should execute the transfer]
```    
4.   **Token Transfer**Copy  Ask AI   ```
User: Send 1 USDC to [test address]
Agent: [Should handle ERC20 transfer]
```    

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#swap-testing)

Swap Testing

Test swaps with minimal amounts:

Copy

Ask AI

```
User: Swap 0.01 ETH for USDC
Agent: [Should find best route and execute]
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#error-handling)

Error Handling

Test error scenarios:
*   Insufficient balance
*   Invalid addresses
*   Network issues
*   High slippage

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#monitoring-results)

Monitoring Results
----------------------------------------------------------------------------------------------------------

1.   **Transaction Verification**
    *   Check block explorers (Etherscan, BaseScan, etc.)
    *   Verify transaction status
    *   Confirm balances updated

2.   **Gas Usage**
    *   Monitor gas costs
    *   Ensure reasonable gas estimates
    *   Check for failed transactions

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#common-issues)

Common Issues
------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dinsufficient-funds-for-gas%E2%80%9D)

?Insufficient funds for gas?

*   Ensure you have native tokens for gas
*   Each chain needs its native token (ETH, MATIC, etc.)

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dtransaction-underpriced%E2%80%9D)

?Transaction underpriced?

*   RPC may be congested
*   Try alternative RPC endpoints

### [?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#%E2%80%9Dnonce-too-low%E2%80%9D)

?Nonce too low?

*   Previous transaction may be pending
*   Wait for confirmation or reset nonce

[?](https://docs.elizaos.ai/plugin-registry/defi/evm/testing-guide#production-readiness)

Production Readiness
--------------------------------------------------------------------------------------------------------------

Before using in production:
1.   Test all intended operations
2.   Verify error handling works
3.   Ensure proper logging
4.   Set appropriate gas limits
5.   Configure slippage tolerances
6.   Test with your expected volumes

Was this page helpful?

Yes No

[Examples](https://docs.elizaos.ai/plugin-registry/defi/evm/examples)[Overview](https://docs.elizaos.ai/plugin-registry/defi/solana)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
