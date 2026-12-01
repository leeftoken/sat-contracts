# SAT contract guides

## Live status (re-checked on-chain 1 Dec 2026, 22:17 CET)

The SAT lock batches B0a–B6 were signed by the 2-of-3 admin multisig and executed on WAX mainnet on 14 Nov 2026, 19:02–19:19 CET. PR #8 was then deployed on `smartatrader` (29 Nov 2026, with the PR #12 `setgov` patch) and on `sattoken1111` (1 Dec 2026). **SAT is still not independently audited.** The 2026-11-14 review is an internal source review, not a firm audit.

| Account | Code hash (sha256) on mainnet | Source |
|---|---|---|
| `sattoken1111` | `eba8784582e9cf541c1f3497abad64eaaf63bb0199fc0ff4214083a0573dfa0f` | `sat.token/` on `main` (PR #8). Deployed 1 Dec 2026, [exec tx](https://waxblock.io/transaction/abd3c7d615363e515ca169c099a2f0b90dbaead5cc498b5fca27beae7d64d804) |
| `smartatrader` | `7365dcabc4b92195065994d3bdfbf08e292ddfd18693a36a03609c839185d373` | `leeftrader/` on `main` (PR #8 + #12 `setgov`). Deployed 29 Nov 2026, [exec tx](https://waxblock.io/transaction/13676b17cfed7142ab65babf7a44878acf5e42bbe4d48ba64044dfaf6b03ba7f) |
| `smartavest11` | `b6166eae6560e8bc43ac2bafed01ec58e7476fa30e297ddbe4c85074a54ae532` | `smartavest/` (unchanged in `main`) |
| `smartastake1` | `557f65faa57a6cdfa500f3ae218fd45db6009314ba399ae55e16e7a90a9c3d79` | `smartastake/` at `76dd2f8` (PR #7; unchanged in `main`) |
| `smartadrop11` | no code (zero hash) | Airdrop fund; `active` is `smartastake1@eosio.code` only |

- Supply: `100000000.0000 SAT` issued of `100000000.0000 SAT` max (issuer `smartaadmin1`). Nothing more can be minted.
- Vesting streams in `smartavest11` (all started 2026-11-14 19:16 CET): 0 `lpreserve` 25,000,000 SAT to `smartaadmin1` over 4 years; 1 `rewards` 23,750,000 SAT to `smartastake1` over 4 years; 2 `treasury` 15,000,000 SAT to `smartaadmin1` over 4 years; 3 `team` 15,000,000 SAT to `smartaadmin1`, 12-month cliff then 36 months linear.
- Staking (`smartastake1`): cooldown 7 days (adjustable 3–30 by vote), proposal threshold 10,000 SAT, quorum 10%, approval 50%, voting 3 days, timelock 2 days, guardian `smartaadmin1`, SAT LP fee share 50%, buyback share 0. Funders: `smartavest11`, `smartafees11`. The 1,250,000 SAT airdrop fund is staked as `smartadrop11` (novote, proposal-only).
- `smartatrader.config.gov` = `smartastake1`.

**Rewards only reach stakers when someone calls `smartavest11::claim(1)`.** The action is permissionless and always pays `smartastake1`; the transfer is booked as rewards and distributed pro rata in one step. Until it is called, unlocked rewards stay in the vesting contract. Since 21 Nov 2026 the project keeper bot calls it about once a day (when at least 5,000 SAT is claimable), so rewards arrive in small steps. Anyone else may call it too.


This folder is the full guide set for the Smart Ass Trading (SAT) contracts on WAX (Antelope).

**SAT is not audited yet.** `smartavest` and `smartastake` were deployed on 14 Nov 2026 by owner-approved multisig batches without an independent audit. See *Live status* above.

These guides describe contract behaviour on [leeftoken/sat-contracts](https://github.com/leeftoken/sat-contracts) `main` after [PR #5](https://github.com/leeftoken/sat-contracts/pull/5) (review fixes, commit `385f945`). They add documentation only. They do not change contract code, tests, or audit files.

| Guide | Account | Status |
|---|---|---|
| [sat.token.md](sat.token.md) | `sattoken1111` | **LIVE.** Account exists. Contract deployed. On-chain code hash matches this repo (verified 2026-11-14). |
| [leeftrader.md](leeftrader.md) | `smartatrader` | **LIVE.** Account exists. Contract deployed. On-chain code hash matches this repo (verified 2026-11-14). A later `setgov` patch is required before staking governance can change splits or caps. |
| [smartavest.md](smartavest.md) | `smartavest11` | **LIVE** since 14 Nov 2026. Not audited. |
| [smartastake.md](smartastake.md) | `smartastake1` | **LIVE** since 14 Nov 2026. Not audited. |
| [airdrop-fund.md](airdrop-fund.md) | `smartadrop11` | **LIVE** since 14 Nov 2026: 1,250,000 SAT staked, no-vote, inside `smartastake1`. Not its own contract. |

Related older notes, kept as planning history (the 2026-11-14 decisions below supersede draft numbers where they differ):

- [briefs/grok-vesting-brief.md](briefs/grok-vesting-brief.md)
- [briefs/grok-staking-gov-brief.md](briefs/grok-staking-gov-brief.md)
- [lock-plan/sat-lock-plan.md](lock-plan/sat-lock-plan.md)
- [smartavest/README.md](../smartavest/README.md), [smartavest/docs/SPEC.md](../smartavest/docs/SPEC.md)
- [smartastake/README.md](../smartastake/README.md), [smartastake/docs/TRADER_PATCH.md](../smartastake/docs/TRADER_PATCH.md)
- [AUDIT-REPORT.md](../AUDIT-REPORT.md), [AUDIT-SCOPE.md](../AUDIT-SCOPE.md), [DESIGN.md](../DESIGN.md)

## System overview

SAT is a fixed-supply token (100,000,000.0000 SAT, 4 decimals, no inflation). The token contract is `sattoken1111`; the issuer account (the only account that can `issue` or `retire`) is `smartaadmin1`. Since the lock batches of 14 Nov 2026, all `100000000.0000 SAT` is issued and nothing more can be minted. The first 20M was the 10% community allocation plus the SAT deposited into locked Alcor position 153128 (see the allocation table; the SAT amount still sitting in that CLMM position moves with price). The remaining 80M was issued in batches B2 (the 1.25M airdrop fund) and B4 (the 78.75M in the four vesting streams).

`smartatrader` (source: `leeftrader/`) is the live treasury and automation guard. It splits incoming revenue into buckets, lets one bot account run capped buybacks, locked LP adds, fee collection and whitelisted payouts, and is configured by a 2-of-3 admin multisig.

`smartavest11` holds the long-dated SAT streams (locked-LP reserve, staking rewards, treasury, team). Anyone may call `claim`, and the contract always pays the stream's fixed beneficiary. There is no withdraw, revoke, pause, or beneficiary change.

`smartastake1` holds user SAT stakes, pay staking rewards, and run bounded governance. `smartadrop11` is the future-airdrop fund: 1,250,000 SAT staked at genesis, no voting power, cannot unstake. Stakers vote on airdrops from that fund. After a trader `setgov` patch, passed votes can also change the trader's revenue split and per-action caps, inside hard bounds.

### Accounts and flows

```mermaid
flowchart TB
  users[Users and stakers]
  adm[smartaadmin1<br/>2-of-3 admin and guardian]
  sat[sattoken1111<br/>SAT token]
  tr[smartatrader<br/>treasury and bot guard]
  bot[smartabot111<br/>bot]
  fee[smartafees11<br/>fee recipient]
  vest[smartavest11<br/>vesting vault]
  stake[smartastake1<br/>stake and governance]
  drop[smartadrop11<br/>airdrop fund]
  alcor[swap.alcor<br/>locked LP]

  adm -->|issue remaining SAT| sat
  sat --> adm
  adm -->|seed 1.25M then stake| drop
  drop -->|memo stake| stake
  adm -->|open and fund 4 streams| vest
  vest -->|claim rewards stream| stake
  vest -->|claim team, treasury, LP reserve| adm
  users -->|memo stake / unstake / vote / claim| stake
  users -->|revenue and subscriptions| tr
  bot -->|buyback, addlp, payout, collectfees| tr
  tr -->|payout rewards| stake
  fee -->|forward SAT as funder| stake
  tr -->|lockpos and collect| alcor
  stake -->|setsplit / setlimits after setgov| tr
  stake -->|merkle airdrop claims| users
  adm -->|veto queued proposals| stake
```

### Account map

| Account | Role |
|---|---|
| `sattoken1111` | SAT token contract. Issuer: `smartaadmin1`. |
| `smartatrader` | Live treasury / leeftrader contract. |
| `smartaadmin1` | 2-of-3 admin multisig. Token issuer, vest admin, stake admin and guardian, team / treasury / LP-reserve beneficiary. Signers: `danishcrypto@active`, `smart.ass@active`, `leef@active`, threshold 2, weight 1 each. |
| `smartafees11` | Fee recipient (same 2-of-3 pattern). Whitelisted payout target. Will be a staking funder so it can forward SAT as rewards. |
| `smartabot111` | The only bot actor on `smartatrader`. Cannot be a trading account. May pause, not unpause. |
| `smartavest11` | Vesting vault (live). |
| `smartastake1` | Staking and governance (live). |
| `smartadrop11` | Airdrop fund account (live). No contract code. Staked in `smartastake1`. |
| `swap.alcor` | Alcor swap and CLMM. Locked positions cannot be removed through `smartatrader` (the contract has no `subliquid`). |

Mainnet existence as verified on 2026-11-14 *before* the lock batches ran. For current state see *Live status* above.

| Account | Exists? | Code? | Code hash (sha256) | Notes |
|---|---|---|---|---|
| `sattoken1111` | Yes (created 2026-10-23) | Yes | `e1702842…7dbc` (matches this repo) | `active` is `smartaadmin1@active`. Issuer in `stat`: `smartaadmin1`. Supply `20000000.0000 SAT` / max `100000000.0000 SAT`. |
| `smartatrader` | Yes (created 2026-10-22) | Yes | `4ed7d02a…29c4` (matches this repo) | `active` includes `smartaadmin1@active` and `smartatrader@eosio.code`. |
| `smartaadmin1` | Yes (created 2026-10-23) | No | zero hash | 2-of-3 `active`: `danishcrypto`, `smart.ass`, `leef`, each weight 1, threshold 2. Token issuer. Liquid `530.00000000 WAX` as of this check. |
| `smartafees11` | Yes (created 2026-10-23) | No | zero hash | Same 2-of-3 `active` pattern. Owns locked LP 153128. |
| `smartabot111` | Yes (created 2026-10-23) | No | zero hash | Bot actor for `smartatrader`. |
| `smartavest11` | **No** | — | — | PLANNED vesting vault. |
| `smartastake1` | **No** | — | — | PLANNED staking and governance. |
| `smartadrop11` | **No** | — | — | PLANNED airdrop-fund account (no wasm). |

Trading accounts (`mywaxgallery`, `danishcrypto`, `qu.ui.wam`, `skgaw.wam`, `dustwizard42`, `niftywarlord`, `smart.ass`) cannot be the bot or a payout destination. The only exception is as **signers** of the admin and fee multisigs, and the fee multisig as a payout target.

## Approved allocation (2026-11-14)

Of the 100,000,000.0000 SAT max supply. Signing the issuance and stream-open batches waits for an external audit.

| Bucket | Share | Amount | Destination | Schedule |
|---|---|---|---|---|
| Community (LEEF holders) | 10% | 10,000,000 | Issued for the 2026-11-09 airdrop. **9,999,999.9635 SAT** was sent to 706 wallets; **0.0365 SAT** remains in `smartaadmin1`. | Done (dust leftover is still on the issuer) |
| Locked liquidity | 35% | About 10,000,000 SAT was deposited into Alcor locked position **153128** (pool 12905, owner `smartafees11`, `lockpos` unlock 2068-10-22 16:19 Europe/Copenhagen, unix `3118144759`). It is a full-range CLMM position, so the SAT/LEEF mix changes with price. As of 2026-11-14 the position held **7,324,936.2550 SAT** and **1,452,418,676.2071 LEEF**, plus unclaimed fees of about 1,635.6918 SAT and 1,477,818.5436 LEEF. **25,000,000** still to stream. | `smartavest11` stream `lpreserve`, beneficiary `smartaadmin1` | Cliff 0, 4-year linear (`1461 * 86400` = 126,230,400 s). Released SAT is added to Alcor `lockpos` in tranches, paired with WAX or LEEF. |
| User rewards | 25% | **23,750,000** | `smartavest11` stream `rewards`, beneficiary `smartastake1` | Cliff 0, 4-year linear. Claims arrive as staking rewards after `setfunder` for `smartavest11`. |
| Future airdrop fund | (5% of the rewards bucket) | **1,250,000** | `smartadrop11`, staked in `smartastake1` at genesis | Permanently staked, no vote, cannot unstake. Grows by compounding its own staking rewards. Airdrops: at most 25% of the fund per drop, at most one every 30 days, 7-day vote, 48-hour timelock. |
| Treasury | 15% | 15,000,000 | `smartavest11` stream `treasury`, beneficiary `smartaadmin1` | Cliff 0, 4-year linear. |
| Team | 15% | 15,000,000 | `smartavest11` stream `team`, beneficiary `smartaadmin1` | 12-month cliff (`365 * 86400` = 31,536,000 s), then 36-month linear (`1095 * 86400` = 94,608,000 s). |

After these issues, circulating supply is 100,000,000.0000 SAT and nothing remains mintable under `max_supply`. New issuance is 1,250,000 (fund seed) + 78,750,000 (four streams) = 80,000,000.

The airdrop fund is taken from the 25% rewards bucket, not from a sixth allocation. A rejected alternative (half staked, half streamed to the fund) is not used, because later vest claims would need a human key on `smartadrop11@active`, which conflicts with locking that permission to `smartastake1@eosio.code`.

## Approved governance numbers

Set at `smartastake1` init. Stakers can later vote to change several of them, but only inside the hard bounds in the contract.

| Parameter | Approved value | Stored units | Later change? |
|---|---|---|---|
| Proposal threshold | 10,000 SAT staked | `proposal_threshold = 100000000` | Not a votable kind in v1 (fixed at init). |
| Quorum | 10% of votable-stake snapshot | `quorum_bps = 1000` | Not a votable kind in v1. |
| Approval | more than or equal to 50% of votes cast | `approval_bps = 5000` | Not a votable kind in v1. |
| Voting period | 3 days | `voting_period_secs = 259200` | Not a votable kind in v1. Airdrop votes are at least 7 days even if this is shorter. |
| Timelock | 2 days | `timelock_secs = 172800` | Not a votable kind in v1. Airdrop timelock is at least 48 hours. |
| Unstake cooldown | 7 days, adjustable 3–30 days | `cooldown_secs = 604800`, `min_cooldown = 259200`, `max_cooldown = 2592000` | Yes, kind `setcooldown`. |
| Guardian | `smartaadmin1` (veto while queued) | `guardian` | Not votable. See [Multisig signer management](#multisig-signer-management). |
| SAT LP fee share (bot knob) | 50% | `sat_lp_fee_share_bps = 5000` | Yes, kind `setsatlps` (bounds 10%–80%). |
| Buyback share (bot knob) | 0% | `buyback_share_bps = 0` | Yes, kind `setbuyback` (bounds 0%–50%). |
| Airdrop fund recorded share | 5% of the rewards bucket | `airdrop_alloc_bps = 500` | Recorded at init only (allowed range 2.5%–5%). The contract does not skim this off transfers. |
| Novote at init | `smartadrop11`, `smartaadmin1`, `smartafees11` | `novote` table | Fund cannot be removed. Other entries can be removed by kind `delnovote`. |

Passing `setsplit` or `setlimits` also requires the trader `setgov` patch described in [leeftrader.md](leeftrader.md#governance-patch-setgov) and [smartastake/docs/TRADER_PATCH.md](../smartastake/docs/TRADER_PATCH.md). Until that patch is live, those proposals cannot execute on `smartatrader`.

## Deploy and launch order

Operational order. The contracts now revert reward transfers until the airdrop fund is staked. Other prerequisites (setfunder, trader `setgov`) are still operational: doing them out of sequence can strand vest claims or leave `setsplit`/`setlimits` unable to execute.

| Batch | What | Why this position |
|---|---|---|
| Before B0 | External audit. Fund `smartaadmin1` with about 530 WAX for RAM and CPU. Already done as of 2026-11-14: liquid balance `530.00000000 WAX`. Do not send another 530 unless that balance has been spent down. | Accounts cannot be created on an empty payer. |
| **B0** | Create `smartavest11`, `smartastake1`, `smartadrop11`. Set vest and stake code. Active authorities include `eosio.code` on the two contract accounts. | Accounts and code first. Planned hashes: vest `b6166eae…a532` (unchanged), stake `557f65fa…3d79` (this audit's fixes). Rebuild with CDT 4.1.1 to confirm. |
| **B1** | `smartavest11::init` and `smartastake1::init` with the governance numbers above. | Once only. |
| **B2** | Issue 1,250,000 SAT, move it to `smartadrop11`, stake it (`memo: stake`) **before any reward arrives**. | Reward / vest-claim transfers revert with `fund not staked` until the fund has a positive stake, so a first-staker sniper cannot capture parked rewards. After the fund is in, `total_staked` cannot return to zero (airdrops take at most 25% of the fund). |
| **B3** | `setfunder` for `smartavest11` and `smartafees11`. | Vest claims use memo `vesting claim`. Without this, those claims revert. Must happen before the stake admin is retired. |
| **B4** | Issue 78,750,000 SAT and open the four streams, in order `lpreserve`, `rewards`, `treasury`, `team`. | Stream ids follow that open order (0..3 if nothing else is opened first). Supply then equals max supply. |
| **B5** | Patch `smartatrader` with `binary_extension<name> gov` and call `setgov("smartastake1")` from `smartaadmin1`. | Must happen before governance queues `setsplit` or `setlimits`. A plain `name gov` field bricks the live config singleton. |
| **B6** | Set `smartadrop11@active` to `smartastake1@eosio.code` only. Optional later freezes (code freeze, retiring the vest/stake admin) are separate, partly irreversible decisions. | Freezes last. |
| After | Prefer many small reward transfers over rare large lumps (see known limits). | Reward streaming is not in v1. |

Unsigned draft packs for B0–B6 live in the operator working tree, not in this public guide. Nothing in those packs is signed, proposed, or broadcast as of this writing.

## Multisig signer management

`smartaadmin1` (and the same pattern on `smartafees11`) is a 2-of-3 account: `danishcrypto@active`, `smart.ass@active`, and `leef@active`, each weight 1, threshold 2.

The two contract suites do not freeze this. The admin multisig can, at any time, add a signer, remove a signer, or change the threshold by a normal `updateauth` that itself needs 2 of the current 3 `active` approvals. That is how a leaked wallet is rotated:

1. Create or designate a replacement account. Do not reuse the leaked key.
2. Two of the current signers approve an `updateauth` on `smartaadmin1@active` (and on `smartafees11@active` if that account uses the same set) that swaps the leaked actor for the new one, or removes it and adjusts the threshold if you are temporarily going to 2-of-2.
3. Repeat for `owner` if the leaked actor is also an owner signer, so the leaked key cannot restore itself.
4. Confirm the new authority with `get account`, then treat the leaked key as burned.

Example shape (illustrative names only; fill in the live signer list at the time of the change, and do not commit keys or a filled-in permission JSON with private material):

```bash
# Requires 2-of-3 on smartaadmin1@active. Replace LEAKED with NEWACCT.
cleos set account permission smartaadmin1 active '{
  "threshold": 2,
  "keys": [],
  "accounts": [
    {"permission":{"actor":"REMAINING1","permission":"active"},"weight":1},
    {"permission":{"actor":"REMAINING2","permission":"active"},"weight":1},
    {"permission":{"actor":"NEWACCT","permission":"active"},"weight":1}
  ],
  "waits": []
}' owner -p smartaadmin1@owner
```

Stakers cannot vote the guardian or the multisig signers in or out. Those stay with the multisig itself.

## Reproducible builds

AntelopeIO CDT **4.1.1**.

```bash
CDT_BIN=/path/to/cdt/usr/bin ./build.sh
sha256sum build/sat.token.wasm build/leeftrader.wasm

cd smartavest && ./build.sh
cd ../smartastake && ./build.sh
```

Code hashes as of 2026-11-14, matching a CDT 4.1.1 `-O3` rebuild of this repo at that date. Re-checked on WAX mainnet on 2026-11-14 (`get_code_hash`; `last_code_update` for both was then 2026-10-23). For current live hashes see *Live status* above.

| Account | sha256 | Mainnet |
|---|---|---|
| `sattoken1111` | `e1702842a5cc049c592abc92aabfbd2e02325c709b401629f5b3634d2dcf7dbc` | LIVE, hash matches |
| `smartatrader` | `4ed7d02a7f7107dc03d9c9df61b77fd4927368ea95b669e0d0ba228f1ee729c4` | LIVE, hash matches |

Planned, **not on mainnet** (accounts `smartavest11`, `smartastake1`, and `smartadrop11` do not exist; verified 2026-11-14). Rebuild with CDT 4.1.1 to verify. Production wasm is not committed to git. The hashes below are a CDT 4.1.1 `-O3` production build of this tree after the 2026-11-14 audit fixes (no test clock):

| Account | sha256 (CDT 4.1.1, `-O3`, no test clock) | Mainnet |
|---|---|---|
| `smartavest11` | `b6166eae6560e8bc43ac2bafed01ec58e7476fa30e297ddbe4c85074a54ae532` | PLANNED — account does not exist (unchanged) |
| `smartastake1` | `557f65faa57a6cdfa500f3ae218fd45db6009314ba399ae55e16e7a90a9c3d79` | PLANNED — account does not exist (changed by this audit) |
| `smartadrop11` | (no contract; no wasm) | PLANNED — account does not exist |

Production vest and stake ABIs must not contain `setnow` or `settime`. The test builds that add a clock are for local suites only and must not be deployed.

`mocks/` and the `sat.token/` trees under `smartavest/` and `smartastake/mocks/` are local test stand-ins. Do not deploy them and do not copy them over the root `sat.token/` or `leeftrader/` sources.
