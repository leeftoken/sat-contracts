# SAT mainnet state reconciliation

**Status: resolved — 1 Dec 2026, 22:17 CET.**

The documentation conflicts recorded on 2026-11-26 have been re-checked against WAX mainnet. Live hashes, issuance, and deployment dates below supersede the earlier unresolved claims. Dated audit documents ([AUDIT-REPORT.md](AUDIT-REPORT.md), [AUDIT-2026-11-14.md](AUDIT-2026-11-14.md), [AUDIT-SCOPE.md](AUDIT-SCOPE.md)) keep the figures from their review dates and are not rewritten here.

**SAT is not independently audited.** This file records verified live state only. It is not an audit.

## Verified live state (1 Dec 2026, 22:17 CET)

Queried on WAX mainnet via `https://wax.greymass.com` (`POST /v1/chain/get_code_hash` and `POST /v1/chain/get_currency_stats`).

| Item | Verified value | Source |
|---|---|---|
| SAT issuance | `100000000.0000 SAT` supply equals `100000000.0000 SAT` max; issuer `smartaadmin1`. All 100M was issued on 14 Nov 2026. Nothing remains mintable. | `get_currency_stats` for `sattoken1111` / `SAT` |
| `sattoken1111` code hash | `eba8784582e9cf541c1f3497abad64eaaf63bb0199fc0ff4214083a0573dfa0f` | PR #8, deployed 1 Dec 2026, 10:15:31 CET, [exec tx](https://waxblock.io/transaction/abd3c7d615363e515ca169c099a2f0b90dbaead5cc498b5fca27beae7d64d804) |
| `smartatrader` code hash | `7365dcabc4b92195065994d3bdfbf08e292ddfd18693a36a03609c839185d373` | PR #8 + #12 `setgov`, deployed 29 Nov 2026, 06:13:56 CET, [exec tx](https://waxblock.io/transaction/13676b17cfed7142ab65babf7a44878acf5e42bbe4d48ba64044dfaf6b03ba7f) |
| `smartavest11` code hash | `b6166eae6560e8bc43ac2bafed01ec58e7476fa30e297ddbe4c85074a54ae532` | Live since 14 Nov 2026 |
| `smartastake1` code hash | `557f65faa57a6cdfa500f3ae218fd45db6009314ba399ae55e16e7a90a9c3d79` | Live since 14 Nov 2026 |

PR #8 (exact-permission checks for `sat.token` and `leeftrader`) is deployed on WAX mainnet on both `sattoken1111` and `smartatrader`. The trader upgrade also includes the PR #12 `setgov` patch.

## Earlier conflicts (recorded 2026-11-26, now historical)

These were the disagreements that blocked use of the docs as live-state proof. They are resolved by the table above.

| Item | README.md at the time | AUDIT-2026-11-14.md | Resolution |
|---|---|---|---|
| SAT issuance | All 100M SAT issued | 80M SAT remains unissued / mintable | 100M issued on 14 Nov 2026; the 14 Nov audit predates those issuance batches |
| `smartatrader` code hash | `0a48f389ed1a921b93393278102cc63ac83ba77e87e21352e63ee158581fabb4` | `4ed7d02a7f7107dc03d9c9df61b77fd4927368ea95b669e0d0ba228f1ee729c4` | Both were earlier live hashes. Current live hash is `7365dcab…` (29 Nov 2026) |
| `smartavest11` / `smartastake1` status | Live since 14 Nov | Labeled planned in the audit scope/hash table | Both have been live since 14 Nov 2026; hashes unchanged since then |
| `sattoken1111` hash | `e1702842a5cc049c592abc92aabfbd2e02325c709b401629f5b3634d2dcf7dbc` | Same hash | That hash was live until the 1 Dec 2026 PR #8 token upgrade; current live hash is `eba87845…` |

## Scope and non-claims

- No contract source, ABI, WASM, or account permission was changed as part of this documentation update.
- This does not supersede the specialist audit requirement.
