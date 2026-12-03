# Day 1 technical feasibility — 3 December 2026

**Verdict:** The phone can host the project and reach Onyx for real reads. Testnet deployment has a documented route, but the test runner and signing path still need smoke tests. Don't start the full frontend until the Gno test and deployment path is clear.

## Phone environment

| Check | Result |
| --- | --- |
| Platform | Android API 35, ARM64; Termux `0.119.0-beta.3` and OpenCode `2.2.7` ran |
| Frontend tooling | Node `26.12.1`, npm `11.21.1`, and Git `2.56.1` ran. The Node version meets the checked Vite engine requirement, and Android ARM64 bindings are published for Rolldown and Tailwind. No frontend install or build was run. |
| Gno tooling | No global Go, `gno`, `gnokey`, or `gnodev` was found. The native source-build attempt timed out during downloads. A checksum-verified Linux ARM64 `gno` binary reported `v1.8.1-rc.1` in Termux from a temporary folder. Gno's prebuilt installer does not document Android support. |
| Local testing | The official counter's `gno test -v .` failed at setup because the binary could not find the Gno standard library. Its `-root-dir` flag accepts the matching Gno source checkout. No tests passed and no global packages were installed. |

## Verified network access

- The [Gno Playground](https://play.gno.land/), its [official sample](https://play.gno.land/p/VxDC6AmKmK6?run.expr=println%28Render%28%22%22%29%29), [Onyx gnoweb](https://onyx.testnets.gno.land/), and the [Faucet Hub](https://faucet.gno.land/) returned HTTP 200 from Termux. This checks reachability, not the Android editor or a faucet payout.
- The [official network list](https://docs.gno.land/resources/gnoland-networks/) and [live RPC status](https://rpc.onyx.testnets.gno.land:443/status) agree on chain ID `onyx-1` and RPC `https://rpc.onyx.testnets.gno.land:443`. The reported build was `v1.8.1-rc.1`, matching the [Onyx upgrade ledger](https://github.com/gnolang/gno/blob/chain/mainnet/misc/deployments/onyx.gno.land/UPGRADES.md). Recheck before deployment.
- Both `vm/qrender` and `vm/qeval_json` returned real data for the deployed `gno.land/r/gnoland/blog` realm via the documented `abci_query` transport. The GET responses allowed cross-origin access. `Render` provides a human-readable Markdown view; the JSON query returns Amino-encoded values, not plain app objects.
- The RPC reports `tx_index: off`, so don't assume its `/tx` lookup will work. The [Onyx indexer playground](https://indexer.onyx.testnets.gno.land/graphql) points to `/graphql/query`; `getTransactions` returned an existing genesis record with a hash, height, and execution-success flag. Check committed execution, not just wallet approval or a transaction hash, before showing success. Receipt lookup for a newly submitted test transaction remains untested.

## Contract and wallet path

- A Gno **realm** can persist data between successful signed transactions. The [Getting Started guide](https://docs.gno.land/builders/getting-started/) shows local state changes with `gnodev`, and the [testing guide](https://docs.gno.land/resources/gno-testing/) uses `gno test .` for VM tests. Use the Onyx-matching release for the smoke test. If Termux can't run it reliably, use a supported Linux runner for contract tests. Playground is useful for learning, but a loaded page is not a passing test or a real deployment.
- The documented Onyx deployment path is `gnokey maketx addpkg` to an address-based realm namespace, `gno.land/r/<your-g1-address>/fixforward`. A test-only signer needs test GNOT from the faucet for gas and the storage deposit. Check both the transaction result and the readable realm after it is enabled. No signer was created, no faucet funds were requested, and nothing was deployed today.
- [Adena](https://adena.app/) is the documented Gno browser extension; its [network FAQ](https://docs.adena.app/resources/faq) lists **Onyx (`onyx-1`)** under **Testnet Mode**. The [integration docs](https://docs.adena.app/integrations) document `window.adena`, user-approved `AddEstablish`, `GetAccount`, `GetNetwork`, and `DoContract` for signing/broadcasting realm calls. A real connect/sign/confirm round trip has not been tested.
- Adena lists its native Android app as coming soon, and its Firefox listing did not show Android compatibility. Plan on a supported desktop browser for testing the wallet UI unless an Android option is verified. `gnokey` can support developer transactions where it runs; it does not make a mobile website wallet-ready. Never ask for a seed phrase or private key.

## Day 2 approval gate

1. On Android, open the [official Playground sample](https://play.gno.land/p/VxDC6AmKmK6?run.expr=println%28Render%28%22%22%29%29) and tap **Run** if needed. Check that the editor and output work. No wallet or **Deploy** is needed for this check.
2. After approval, fetch the matching Gno `v1.8.1-rc.1` source and point `gno test -v -root-dir <gno-checkout> .` at it from the counter package. If Termux still can't run the test, try on Linux. Get a passing test, one local state-changing call, and a read through `Render`. Record the commands and outcomes. Keep this separate from the FixForward contract and from Onyx deployment.

Additional official references: [Gno repository and examples](https://github.com/gnolang/gno), [installation](https://docs.gno.land/builders/install/), [JSON-RPC](https://docs.gno.land/resources/rpc-endpoints/), [on-chain JSON queries](https://docs.gno.land/builders/query-state-api/), and [external wallets](https://docs.gno.land/users/third-party-wallets/).
