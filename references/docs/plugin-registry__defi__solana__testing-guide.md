Title: Testing Guide - ElizaOS Documentation

URL Source: https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide

Markdown Content:
Testing Guide - ElizaOS Documentation
===============

[Skip to main content](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#content-area)

[ElizaOS Documentation home page![Image 1: light logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/light.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=ef25ef0a7ad0c2985928651085d3a8e2)![Image 2: dark logo](https://mintcdn.com/elizalabs/bbIJsUzCDybj9a-t/logo/dark.png?fit=max&auto=format&n=bbIJsUzCDybj9a-t&q=85&s=d696503a5eeb5ccddf46a3e2cdce0190)](https://docs.elizaos.ai/)

Search...

Ctrl K

*   [Join Community](https://discord.gg/ai16z)
*   [elizaos/eliza](https://github.com/elizaos/eliza)
*   [elizaos/eliza](https://github.com/elizaos/eliza)

Search...

Navigation

Solana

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
*   Solana 
    *   [Overview](https://docs.elizaos.ai/plugin-registry/defi/solana)
    *   [Developer Guide](https://docs.elizaos.ai/plugin-registry/defi/solana/complete-documentation)
    *   [Operations Flow](https://docs.elizaos.ai/plugin-registry/defi/solana/defi-operations-flow)
    *   [Examples](https://docs.elizaos.ai/plugin-registry/defi/solana/examples)
    *   [Testing Guide](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide)

On this page
*   [Testing Philosophy](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#testing-philosophy)
*   [Safe Testing Practices](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#safe-testing-practices)
*   [1. Start Small](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#1-start-small)
*   [2. Transaction Costs](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#2-transaction-costs)
*   [3. Progressive Testing](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#3-progressive-testing)
*   [Testing Checklist](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#testing-checklist)
*   [Environment Setup](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#environment-setup)
*   [Basic Tests](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#basic-tests)
*   [Swap Testing](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#swap-testing)
*   [Portfolio Tracking](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#portfolio-tracking)
*   [Monitoring Results](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#monitoring-results)
*   [Common Issues](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#common-issues)
*   [?Insufficient SOL for fees?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dinsufficient-sol-for-fees%E2%80%9D)
*   [?Token account doesn?t exist?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dtoken-account-doesn%E2%80%99t-exist%E2%80%9D)
*   [?Slippage tolerance exceeded?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dslippage-tolerance-exceeded%E2%80%9D)
*   [Production Readiness](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#production-readiness)

Solana

Testing Guide
=============

Copy page

How to test the Solana plugin safely on mainnet

Copy page

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#testing-philosophy)

Testing Philosophy
-------------------------------------------------------------------------------------------------------------

Test with small amounts on mainnet. Solana devnet/testnet tokens have no value and often have different behavior than mainnet.
[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#safe-testing-practices)

Safe Testing Practices
---------------------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#1-start-small)

1. Start Small

Test with minimal amounts:
*   0.001 SOL for transfers (~$0.20)
*   $1-5 worth of tokens for swaps
*   Use common tokens (USDC, USDT) for reliability

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#2-transaction-costs)

2. Transaction Costs

Solana transactions are cheap (~$0.00025 per transaction), making mainnet testing affordable.
### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#3-progressive-testing)

3. Progressive Testing

Copy

Ask AI

```
1. Check wallet connection
2. Test SOL transfers
3. Test SPL token transfers  
4. Test small swaps
5. Test larger operations
```

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#testing-checklist)

Testing Checklist
-----------------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#environment-setup)

Environment Setup

Copy

Ask AI

```
# Use a dedicated test wallet
SOLANA_PRIVATE_KEY=test_wallet_private_key

# Optional - Use premium RPC for reliability
SOLANA_RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#basic-tests)

Basic Tests

1.   **Wallet Connection**Copy  Ask AI   ```
User: What's my wallet address?
Agent: [Should show your Solana address]
```    
2.   **Balance Check**Copy  Ask AI   ```
User: What's my balance?
Agent: [Should show SOL balance and token holdings]
```    
3.   **Small SOL Transfer**Copy  Ask AI   ```
User: Send 0.001 SOL to [another address]
Agent: [Should execute the transfer]
```    
4.   **Token Transfer**Copy  Ask AI   ```
User: Send 1 USDC to [test address]
Agent: [Should handle SPL token transfer]
```    

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#swap-testing)

Swap Testing

Test swaps with small amounts:

Copy

Ask AI

```
User: Swap 0.1 SOL for USDC
Agent: [Should execute via Jupiter]
```

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#portfolio-tracking)

Portfolio Tracking

Copy

Ask AI

```
User: What's my portfolio worth?
Agent: [Should show total USD value and token breakdown]
```

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#monitoring-results)

Monitoring Results
-------------------------------------------------------------------------------------------------------------

1.   **Transaction Verification**
    *   Check on Solscan.io or Solana Explorer
    *   Verify transaction succeeded
    *   Confirm balance changes

2.   **Common Token Addresses**
    *   USDC: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
    *   USDT: Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB
    *   Use these for testing as they?re widely supported

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#common-issues)

Common Issues
---------------------------------------------------------------------------------------------------

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dinsufficient-sol-for-fees%E2%80%9D)

?Insufficient SOL for fees?

*   Need ~0.001 SOL for transaction fees
*   Keep some SOL for rent and fees

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dtoken-account-doesn%E2%80%99t-exist%E2%80%9D)

?Token account doesn?t exist?

*   First transfer to a new token creates the account
*   Costs ~0.002 SOL for account creation

### [?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#%E2%80%9Dslippage-tolerance-exceeded%E2%80%9D)

?Slippage tolerance exceeded?

*   Increase slippage for volatile tokens
*   Try smaller amounts

[?](https://docs.elizaos.ai/plugin-registry/defi/solana/testing-guide#production-readiness)

Production Readiness
-----------------------------------------------------------------------------------------------------------------

Before production use:
1.   Test all operations you plan to use
2.   Verify error handling
3.   Test with your expected token types
4.   Monitor transaction success rates
5.   Set appropriate slippage (1-3% typical)
6.   Ensure adequate SOL for fees

Was this page helpful?

Yes No

[Examples](https://docs.elizaos.ai/plugin-registry/defi/solana/examples)

Ctrl+I

[x](https://x.com/elizaos)[github](https://github.com/elizaos/eliza)[discord](https://discord.gg/ai16z)[youtube](https://www.youtube.com/@elizaOSDeveloper)[linkedin](https://www.linkedin.com/company/elizalabs)

[Powered by](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=elizalabs)

Assistant

Responses are generated using AI and may contain mistakes.
