<!-- Design owner: Rahil Design / Proofline 1.0.0, adapted to GitHub-native Markdown. -->
# Rahil Bhavan

I design processors in SystemVerilog, stress-test on-chain lending markets, and build tools that trace financial answers to SEC filings. At the University of Michigan, I'm studying Computer Engineering (B.S.E.) and Economics (B.S.), with an expected graduation of May 2028.

[Website](https://rahilbhavan.com) · [LinkedIn](https://www.linkedin.com/in/rahil-bhavan/) · [Email](mailto:rbhavan@umich.edu)

## Project index

<pre>
     |   |   |   |   |
  +--+---+---+---+---+--+
--| <a href="#rv32i--dot4">RV32I + DOT4</a>        |--
--| <a href="#spine">Spine</a>               |--
--| <a href="#financial-metrics-mcp">Financial MCP</a>       |--
  +--+---+---+---+---+--+
     |   |   |   |   |
</pre>

### RV32I + DOT4

A five-stage SystemVerilog CPU with a custom INT8 dot-product instruction. Step through recorded RTL traces to see what happens when an instruction stalls or a branch flushes the pipeline.

**39/39** RV32I architecture tests matched Spike. **253** programs passed in Icarus and Verilator. The median FPGA place-and-route estimate was **36.05 MHz** across five seeds.

[Step through the CPU](https://rahilbhavan.com/riscv/pipeline-machine) · [CPU source](https://github.com/RahilBhavan/riscv)

### Spine

What happens to Coinbase's on-chain loan book when collateral prices fall? Spine tracks loans on Morpho Blue and replays liquidations against historical price shocks.

**$1.63B** borrowed across **nine markets** in the September 23, 2026 snapshot.

[Open the dashboard](https://spine.rahilbhavan.com) · [Spine source](https://github.com/RahilBhavan/spine)

### Financial Metrics MCP

An MCP server that calculates financial metrics from SEC filings using exact decimal arithmetic. Each answer points to its source, and ambiguous requests trigger a clarification.

**2,736/2,736** source and intent evaluation cases passed.

[Evaluation report](https://github.com/RahilBhavan/financial-metrics-analyst/blob/main/reports/evaluation.json) · [MCP server source](https://github.com/RahilBhavan/financial-metrics-analyst)

## More builds

- **Cortex-M replay.** A firmware debugger that matched **100,000/100,000** instruction snapshots on replay in a host emulator. [Replay debugger source](https://github.com/RahilBhavan/cortex-m-deterministic-replay)
- **DAT Accretion.** Measures how **104 filing-linked capital actions** changed net coins per share at Strategy, BitMine and SharpLink. [Explore the analysis](https://rahilbhavan.github.io/dat-accretion/) · [DAT Accretion source](https://github.com/RahilBhavan/dat-accretion)

## Project archive

<details>
<summary>On-chain risk and DeFi</summary>

- [**Guardian pipeline**](https://github.com/RahilBhavan/guardian-pipeline): the same 12 invariants for a Solidity lending vault, checked by Foundry fuzzing in CI (99 tests, 2,000-run invariant campaign) and by a TypeScript runtime monitor. The solvency invariant caught a one-wei repayment bug. It is a testnet demo, not production. [Live](https://guardian.rahilbhavan.com)
- [**MEV sandwich study**](https://github.com/RahilBhavan/mev-sandwich-batch-study): sandwich losses on the Uniswap v3 WETH/USDT 0.01% pool over 5 to 11 Oct 2026. 236 sandwiches cost 244 victims $12,387. Under Chan, Wu and Shi's per-block two-phase clearing, no sandwich made money in replay.
- [Spine Midnight](https://github.com/RahilBhavan/spine-midnight): outcomes of Morpho Midnight fixed-maturity loans on Base. Of 148 positions due on 25 Sep 2026, 122 were repaid, 2 rolled into Morpho Blue and 24 were liquidated after maturity.
- [Yield/Fidelity](https://github.com/RahilBhavan/beefy-yield-fidelity-monitor): compares reported Beefy vault yield on Base with realized on-chain growth and the cost break-even. [Live](https://yield.rahilbhavan.com)
- [Ondo flows](https://github.com/RahilBhavan/Ondo): weekly OUSG and USDY instant mint and redeem volume, net flow and unique wallets from public on-chain data. [Live](https://ondo-nexus.vercel.app/flows)
- [x402 exception desk](https://github.com/RahilBhavan/x402-exception-desk): synthetic x402 payment exception desk on Base, with queue-policy experiments over 3,600 scenarios. [Report](https://rahilbhavan.github.io/x402-exception-desk/)
- [Limit canvas](https://github.com/RahilBhavan/limit-canvas): visual builder and verifier for 1inch Limit Order Protocol v4.3.2 extensions.
- [ShadowSolve](https://github.com/RahilBhavan/shadowsolve): advisory-only shadow solver for constant-product auctions in Rust, with Postgres provenance and fail-closed ingestion. It never submits transactions.

</details>

<details>
<summary>Filings and financial analysis</summary>

- [**Strategy preferred coverage model**](https://github.com/RahilBhavan/strategy-preferred-coverage-model): Excel model of Strategy's preferred dividend coverage, common issuance capacity and convertible puts. At 15 Oct 2026 prices, Strategy's $4,880M reserve covers 37.5 months of cash charges before principal. [Live](https://rahilbhavan.github.io/strategy-preferred-coverage-model/)
- [**Filing research assistant**](https://github.com/RahilBhavan/filing-research-assistant): answers questions about SEC 10-K and 10-Q filings with cited source passages, or abstains. On a held-out set, checked Claude Haiku answers were correct on 26/30 questions and abstained on 10/10 unanswerable ones. The build agent wrote the labels, and no human has reviewed them.
- [COIN revenue bridge](https://github.com/RahilBhavan/coin-revenue-bridge): splits Coinbase's $863.8M Q3 to Q4 2024 consumer revenue rise into volume and yield effects from SEC filings. [Live](https://revenue.rahilbhavan.com)
- [MARA credit case](https://github.com/RahilBhavan/mara-credit-case): credit committee case on a hypothetical $5M secured revolver to MARA Holdings. [Live](https://mara.rahilbhavan.com)
- [Filing tracker](https://github.com/RahilBhavan/filing-tracker): what changed between two 10-K filings, as aligned diffs of Risk Factors and MD&A with citations.
- [AuctionFlow](https://github.com/RahilBhavan/auctionflow): offline, deterministic replay of CME Micro E-mini (MES) sessions with a fail-closed risk journal. It is research only and never places orders.

</details>

<details>
<summary>Strategy capital structure</summary>

- [8-K ledger](https://github.com/RahilBhavan/strategy-8k-ledger): source-traceable treasury ledger with frozen SEC evidence and reconciliation checks.
- [Preferred accrual ledger](https://github.com/RahilBhavan/preferred-accrual-ledger): replays five sourced preferred dividend schedules and reports reconciliation gaps.
- [Credit curve](https://github.com/RahilBhavan/strategy-credit-curve): sourced comparisons of Strategy's preferreds and convertible scenarios.
- [STRC rate controller](https://github.com/RahilBhavan/strc-rate-controller): replays STRC's discretionary rate resets.
- [Coverage Monte Carlo](https://github.com/RahilBhavan/strategy-coverage-montecarlo): conditional funding exhaustion across reserve, common ATM and BTC-sale scenarios.
- [Fair-value earnings](https://github.com/RahilBhavan/strategy-fair-value-earnings): reproduces BTC fair-value earnings and simplified CAMT scenarios.
- [Issuance router](https://github.com/RahilBhavan/strategy-issuance-router): dated financing rules compared with SEC-disclosed weekly issuance.
- [Ask filings](https://github.com/RahilBhavan/strategy-ask-filings): answers set questions from dated filing evidence, with explicit refusals.
- [Proof of reserves](https://github.com/RahilBhavan/treasury-proof-of-reserves): regtest demo with BIP-322 asset signatures and Merkle-sum liability proofs. [Live](https://rahilbhavan.github.io/treasury-proof-of-reserves/)
- [did:btc resolver](https://github.com/RahilBhavan/did-btc-resolver): independent resolver for the did:btc draft, checked through a Bitcoin Core regtest lifecycle.
- [Mismatch investigator](https://github.com/RahilBhavan/strategy-mismatch-investigator): explains a gap between two report totals by rerunning one report with the other's filter. Synthetic records and a simulated adapter; not affiliated with Strategy.

</details>

[All public repositories](https://github.com/RahilBhavan?tab=repositories)

Open to internships in software engineering, product and crypto finance. I am a U.S. citizen and need no visa sponsorship.
