![The Gas Gauge — preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The Gas Gauge

**Live:** https://thebullbrew.github.io/crypto-gas-gauge/

*Blockchain gas, read honestly — the same contract deployed, or the same NFT minted, on Ethereum, Base, Polygon and Arbitrum, with L1 data fees and the bridge toll counted.*

## What it does

A cost gauge for anyone about to deploy a contract or run a batch of transactions on a Blockchain network. Pick the job — deploy an NFT contract, deploy a token contract, mint one NFT, transfer, swap, or approve — set how many transactions the job really is, and enter each chain's gas price and token price (clearly-labeled sample figures ship as defaults; gas moves by the minute, so use live numbers). The gauge prices all four chains per transaction and all-in, bridge counted, and stamps one of its seals: **POLYGON WINS ON COST** (or Base / Arbitrum), **STAY ON ETHEREUM**, or **CLOSE CALL**. A solver finds how many transactions it takes before the cheapest chain's bridge toll pays for itself, and a sweep reprices the job at Ethereum gas of 5–80 gwei.

On the sample defaults — minting one NFT (145,000 gas) 500 times — Ethereum at 22 gwei and $3,100 ETH costs $9.89 per mint, $4,944.50 for the job. Polygon at 250 gwei and $0.38 POL costs about $0.014 per mint, $24.89 all-in even after its $18 bridge. Seal: **POLYGON WINS ON COST**, bridge break-even at 2 transactions.

## The method

- Cost per transaction = gas units × gas price (gwei, one-billionth of the native token) × token price in USD, plus the per-transaction L1 data fee on Ethereum L2s (Base, Arbitrum), which still pay Ethereum to post their data.
- All-in total = per-transaction cost × transaction count + the one-time bridge-in cost. The bridge is the toll most comparisons leave out, and it is why the winner flips with volume: on a single deploy the bridge can exceed the gas it saves; on five hundred mints it is a rounding error.
- Break-even transactions = bridge cost ÷ per-transaction saving vs Ethereum, rounded up. The sensitivity table moves only Ethereum's gas price and holds the other chains at the entered prices.

## Fine print

Demo calculator. Sample and user-entered figures only — gas and token prices are not a live feed and move constantly, so verify current figures before acting. No wallet connects, no keys, no funds, no transaction is ever sent, and no chain is endorsed or rated. Testnet / demo mode only. Not financial advice.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA; works offline after the first visit.
