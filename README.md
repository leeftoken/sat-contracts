# sat-contracts — Smart Ass Trading (SAT)

Source for the SAT smart contracts deployed on WAX mainnet. **Not a firm audit.** Source+mainnet review: [AUDIT-REPORT.md](AUDIT-REPORT.md). Scope sheet: [AUDIT-SCOPE.md](AUDIT-SCOPE.md).

Full contract guides (token, trader, vesting, staking, airdrop fund, launch order, and governance): [docs/README.md](docs/README.md).


| Account | Source | Deployed code hash (sha256) |
|---|---|---|
| `sattoken1111` | `sat.token/sat.token.cpp` | `eba8784582e9cf541c1f3497abad64eaaf63bb0199fc0ff4214083a0573dfa0f` (PR #8, deployed 1 Dec 2026, [exec tx](https://waxblock.io/transaction/abd3c7d615363e515ca169c099a2f0b90dbaead5cc498b5fca27beae7d64d804)) |
| `smartatrader` | `leeftrader/leeftrader.cpp` + `setgov` patch | `7365dcabc4b92195065994d3bdfbf08e292ddfd18693a36a03609c839185d373` (PR #8 + #12 `setgov`, deployed 29 Nov 2026, [exec tx](https://waxblock.io/transaction/13676b17cfed7142ab65babf7a44878acf5e42bbe4d48ba64044dfaf6b03ba7f)) |
| `smartavest11` | `smartavest/smartavest/smartavest.cpp` | `b6166eae6560e8bc43ac2bafed01ec58e7476fa30e297ddbe4c85074a54ae532` |
| `smartastake1` | `smartastake/smartastake/smartastake.cpp` | `557f65faa57a6cdfa500f3ae218fd45db6009314ba399ae55e16e7a90a9c3d79` |

**Live-chain state was re-verified on 1 Dec 2026, 22:17 CET, against WAX mainnet (`wax.greymass.com`).** All `100,000,000.0000 SAT` is issued (completed 14 Nov 2026); supply equals max supply and the issuer is `smartaadmin1`. `smartavest11` and `smartastake1` have been live since 14 Nov 2026. PR #8 is deployed on `sattoken1111` (1 Dec 2026) and on `smartatrader` (29 Nov 2026, together with the PR #12 `setgov` patch). Dated audit documents keep the hashes and mint-headroom figures from their review dates. The resolved record is in [CHAIN-STATE-RECONCILIATION.md](CHAIN-STATE-RECONCILIATION.md). **SAT is not independently audited.**

`mocks/mockswap` is a test stand-in for `swap.alcor` and is not deployed on mainnet.

**Audit (2026-11-09):** [AUDIT-REPORT.md](AUDIT-REPORT.md). Source matches live WASM; top risks are live key/permission centralization, 80M unissued SAT, bot `@active` bypassing `linkauth`, and a same-token `buyback`/`checkout` logic bug. Contract logic is unchanged.

**Audit (2026-11-14):** [AUDIT-2026-11-14.md](AUDIT-2026-11-14.md). Source review of `smartavest` / `smartastake` plus their interaction with `sat.token` and the trader `setgov` patch. High/Medium stake-contract fixes are in this tree; vest wasm is unchanged; live `sattoken1111` / `smartatrader` were not modified.

## Reproducible build
Requires AntelopeIO CDT **4.1.1**.
```bash
CDT_BIN=/path/to/cdt/usr/bin ./build.sh
sha256sum build/sat.token.wasm build/leeftrader.wasm
```
Verified on 2026-10-23 against the then-live code (token `e1702842…`, trader `4ed7d02a…`). After the 29 Nov 2026 trader upgrade and the 1 Dec 2026 token upgrade, a CDT 4.1.1 rebuild of this tree produces the current live hashes `eba87845…` (`sattoken1111`) and `7365dcab…` (`smartatrader`). The generated ABIs still match `abi/`.

Check on-chain:
```bash
curl -s -d '{"account_name":"sattoken1111","code_as_wasm":1}' https://wax.greymass.com/v1/chain/get_code_hash
curl -s -d '{"account_name":"smartatrader","code_as_wasm":1}' https://wax.greymass.com/v1/chain/get_code_hash
```

## Tests
- `tests/run_tests.sh`: local throwaway nodeos chain (needs AntelopeIO Spring).
- `tests/testnet_run.sh`: WAX testnet only, refuses other RPCs.
- `client/`: JS client helpers + `node client/leeftrader-client.test.mjs`.


## smartavest (live as `smartavest11`)

Vesting vault in [`smartavest/`](smartavest/). **Live since 14 Nov 2026, not audited.** Source-reviewed in [AUDIT-2026-11-14.md](AUDIT-2026-11-14.md) with no WASM change. `claim(id)` is permissionless; `claim(1)` moves vested user rewards into `smartastake1`.

`smartavest/sat.token/` is a local test token for `smartavest/tests/run_tests.sh` only. It is not `sattoken1111`. Do not replace `sat.token/` or `leeftrader/` with anything from `smartavest/`.

Local Spring 1.2.2 suite, 2026-11-09: 83 passed, 0 failed. Build with `cd smartavest && ./build.sh` (CDT 4.1.1). Production wasm has no `setnow`.

Design notes: [DESIGN.md](DESIGN.md). Proposed parameters: `params.proposal.json`.

## smartastake (live as `smartastake1`)

Staking and bounded governance in [`smartastake/`](smartastake/). **Live since 14 Nov 2026, not audited.** Source-reviewed in [AUDIT-2026-11-14.md](AUDIT-2026-11-14.md); the deployed wasm includes the High/Medium fixes.

`smartastake/mocks/` is a local test token, a trader stand-in, and a tiny bios for RAM. It is not `sattoken1111` or `smartatrader`. Do not replace `sat.token/` or `leeftrader/` with anything from `smartastake/`.

Local Spring 1.2.2 suite, 2026-11-14: 27 checks passed. Build with `cd smartastake && ./build.sh` (CDT 4.1.1). Production wasm has no `settime`. Checked-in ABIs: `abi/smartastake.abi`, `abi/smartastake_test.abi`. The `setgov` patch in [smartastake/docs/TRADER_PATCH.md](smartastake/docs/TRADER_PATCH.md) is applied on mainnet (`smartatrader` hash `7365dcab…`, deployed 29 Nov 2026) and is part of `leeftrader/leeftrader.cpp` in this tree, together with the PR #8 exact-permission checks (admin@active or gov@active on `setsplit` / `setlimits` only).
