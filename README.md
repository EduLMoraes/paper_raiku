## Mitigating Sandwich Attacks on Solana: An Analysis of the Raiku Protocol
### Abstract

_This paper analyzes the prevalence of sandwich attacks on the Solana blockchain, particularly in low-liquidity markets. It proposes a novel implementation using the Raiku Protocol to mitigate these risks. By leveraging Raiku's deterministic execution and pre-confirmation features, the proposed solution eliminates the attack vector for front-running bots while optimizing priority fees, offering a superior and safer user experience compared to standard trading interfaces._
### 1. Introduction

Currently, sandwich attacks represent a significant challenge in blockchain ecosystems. While initially prevalent on Ethereum, this vector of attack has become increasingly common on the Solana blockchain. The attack mechanism relies on an adversary detecting a victim's pending buy transaction. The attacker then strategically places a transaction immediately before the victim's (front-running) to increase the asset price, and another immediately after (back-running) to sell the asset at a profit [1]. This process exploits the user's slippage tolerance, as illustrated in Figure 1.

![[Pasted image 20251120205305.png]]
				**Figure 1.** Diagram illustrating the flow of a Sandwich Attack.

This phenomenon generates considerable losses for common users, as the "Sandwich Bot" extracts value (MEV) leaving the victim with a higher execution price. This is particularly critical in low-liquidity pools, where users identifying new opportunities are often trapped—or "sandwiched"—by these automated predatory strategies [2].

### 2. Raiku: A Protocol for Guaranteed Transaction Inclusion

On Solana, the standard transaction propagation protocol prioritizes speed but relies on probabilistic delivery (UDP). Consequently, users depend on statistics for inclusion. If a transaction fails due to slippage or network congestion, it may still be propagated to the network, exposing the user's intent to the public mempool. This visibility allows Sandwich Bots to detect and exploit the transaction before it is finalized.

The **Raiku** protocol addresses this vulnerability by guaranteeing transaction inclusion within a specific block through a deterministic approach. Furthermore, Raiku ensures "silent" execution, meaning the transaction remains private and invisible to the public network until it is confirmed in a block. This mechanism effectively prevents detection by Sandwich Bots, as the transaction is not broadcasted to the mempool where predators operate [3].

### 3.  Proposal and Conclusion

To address the vulnerabilities exposed in standard transaction propagation, **this work proposes the implementation of a specialized trading interface integrated natively with the Raiku Protocol.** Unlike common trading applications where users are often victimized by their lack of technical knowledge regarding slippage and mempools, this solution utilizes Raiku as a protective layer. By routing transactions through Raiku’s deterministic path, the software ensures:

1. **Total Privacy:** The transaction remains invisible to the public mempool until confirmation, rendering sandwich attacks impossible.
2. **Execution Certainty:** The "guaranteed inclusion" feature prevents failed transactions in volatile scenarios.
3. **Cost Efficiency:** The system programmatically calculates the exact priority fee required for the target slot, preventing the user from overpaying unnecessary gas fees.

This approach creates a significant competitive moat. While standard apps compete on basic connectivity, this proposed application competes on **execution quality and security**. By abstracting the complexity of "Anti-MEV" protection into a simple user interface, this solution has the potential to capture a massive market share ("millions of users") of traders who currently suffer from predatory attacks in the DeFi ecosystem.

---

### References (SBC Format)

[1] BARTEK, C. **Exploring sandwich attacks on Solana**. Medium, 2021. Available at: [https://medium.com/coinmonks/exploring-sandwich-attacks-on-solana-442034afc80e](https://medium.com/coinmonks/exploring-sandwich-attacks-on-solana-442034afc80e). Accessed on: Nov. 20, 2025.

[2] WANG, Y.; ZUEST, P.; YAO, Y.; LU, Z.; WATTENHOFER, R. Impact and User Perception of Sandwich Attacks in the DeFi Ecosystem. In: **Proceedings of the 2022 CHI Conference on Human Factors in Computing Systems (CHI '22)**. New York: Association for Computing Machinery, 2022. p. 1–15.

[3] RAIKU. **Documentation of Raiku**. Raiku Protocol, 2025. Available at: [https://docs.raiku.com/](https://docs.raiku.com/). Accessed on: Nov. 20, 2025.
