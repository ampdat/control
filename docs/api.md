# The HTTP API

The MCP tools are a second way in to the same answers. Over HTTP, free routes cover web pages,
`v2` current-state JSON, `CC-BY-4.0` CSV snapshots, and metadata. Paid routes cover historical
change records and the live delta feed using [x402](https://www.x402.org/): a request without a
payment gets `402 Payment Required` with the price. Every paid route answers or refuses (400, 404
or 503) before any payment is asked for.

| Route | Returns | Price |
| --- | --- | --- |
| `GET /ethereum/{address}`, `GET /base/{address}` | a page for people: who holds each role and what that holder is (incl. Zodiac modules/guards), the notice each change gives, and what is pending and who can revoke it | free |
| `GET /` | what is pending across every covered vault, and when it can take effect | free |
| `GET /vaults` | every covered vault, then the stablecoins and covered Safes, each linked to its page | free |
| `GET /llms.txt` | what the service is and the free ways in, for an assistant | free |
| `GET /v1/coverage` | the covered families; every situation id a record can carry, each with `recognised`; the schemas, whether they are frozen and which parts are still provisional; an example address of each kind of contract; `chains` when Base is loaded | free |
| `GET /v1/schemas/{id}` | a published JSON schema (below) | free |
| `GET /v1/ethereum/{address}`, `GET /v1/base/{address}` | the subject envelope: what the contract is, its state, who controls it, and its recent and pending records (`Deprecation: true`) | free |
| `GET /v1/ethereum/{address}/records`, `GET /v1/base/{address}/records` | that contract's records, oldest first (query: `since`, `kind`, `observed_status`, `limit` 1–100, `cursor`; `Deprecation: true`) | paid |
| `GET /v1/records` | the feed across contracts (query: `chain=ethereum\|base`, `since`, `family`, `kind`, `observed_status`, `limit` 1–100, `cursor`; `Deprecation: true`) | paid |
| `GET /v2/coverage` | coverage summary for `v2` routes and open CSV snapshots across Ethereum and Base | free |
| `GET /v2/schemas/{id}` | a published `v2` JSON schema (`subject/v2`, `control/v2`, `paths/v2`, `record/v2`) | free |
| `GET /snapshots/{chain}/{file}` | `CC-BY-4.0` flat CSV snapshots (`manifest.json`, `subjects.csv`, `control-paths.csv`, `pending.csv`, `vault-markets.csv`) for `ethereum` or `base` | free |
| `GET /v2/chains/{chain}/subjects/{address}`, `GET /v2/chains/{chain}/subjects/{address}/paths` | current control state (`subject/v2`) and compact paths (`paths/v2`) | free |
| `GET /v2/chains/{chain}/subjects/{address}/records`, `GET /v2/chains/{chain}/records`, `GET /v2/records` | verified `record/v2` change history and cross-chain feed (query: `chain`, `since`, `family`, `kind`, `observed_status`, `limit` 1–100, `cursor`) | paid |

All routes are on `https://control.ampdat.com`. The OpenAPI document is at `/openapi.json`. For
Base (`eip155:8453`), coverage is **L2 contract-level governance only**; OP-Stack L1 rollup,
bridge, and sequencer upgrade authorities on Ethereum L1 are outside v1 scope.

An address that is not covered is a 404 with `{error, detail, address}`. If it belongs to a
covered contract that is answered at another address (for example one of a stablecoin's other
contracts),
the body also has `part_of`, that address, and the free page redirects there. Every error is
`{error, detail}`. A malformed query is a 400, and so is a `family` that `/v1/coverage` does not
list (families are builds: `safe-1.4.1`, not `safe`).

Records pages are `{as_of, subject, records, next}`, oldest first; the last page has
`next: null`. To follow the feed, ask again with `since` set to the block of the last record you
hold and drop the ids you already have. A record above `as_of.finalised_block` can still be
dropped by a reorg.

## Records

A record's `situation.id` names the kind of change, in one form for every family:
`<rules>/<Event>[/<key>=<value>,...]`, for example `metamorpho/SubmitCap/…`, `vaultv2/SetName`
or `stablecoin-usdc/OwnershipTransferred/contract=token`. The build that ran is the record's
`family`. `situation.recognised` is true when a checked explanation covers that situation; a
record whose situation is not recognised is still published, with the same facts.

## Schemas

Each answer names its schema by id. Fetch `v1` schemas from
`https://control.ampdat.com/v1/schemas/<id>` and `v2` schemas from
`https://control.ampdat.com/v2/schemas/<id>`.

| Schema | What it describes |
| --- | --- |
| `subject/v2` | Lean chain-uniform subject envelope (current state, `control/v2`, pending/recent records) |
| `control/v2` | Lean control graph with Zodiac Roles v2 scopes/conditions, `guard_registry`, and `unresolved[]` |
| `paths/v2` | Compact resolved execution paths, `effective_delays_s`, `abdicated`, and guard registries |
| `record/v2` | Lean change record for `v2` history and cross-chain feed endpoints |
| `record/v1` | One change seen on chain: its before and after values, when it takes effect, who may execute and revoke it, and the evidence it rests on |
| `subject/v1` | The envelope for one address: what it is, its state, who controls it, and its recent and pending records |
| `control/v1` | The control graph around a contract at a block: who holds what, through which Safe, module or DAO |
| `state/metamorpho/v1` | A MetaMorpho vault's terms |
| `state/vaultv2/v1` | A Morpho Vaults V2 vault's terms |
| `state/stablecoin/v1` | A stablecoin's contracts, and who holds each capability on them |
| `state/safe/v1` | A Safe's owners and threshold, modules (incl. Zodiac Roles/Delay), guards, fallback handler and singleton |

v1 is frozen (`GET /v1/coverage` says `"frozen": true`). The only additions allowed are optional
fields and new enum values, and no field's meaning changes. A breaking change becomes a new
version, served beside the old one for a deprecation period. So ignore a field you do not know.
A record's `id`, `situation.id` and `setting`, and a graph edge's `capability` and `role`, are
never renamed.

The freeze covers what the served families use. The parts of the schemas that none uses yet are
listed under `provisional` in `GET /v1/coverage` and may still change until one does.

New families bring new enum values: a unit, a status, a kind of target or of graph node. Treat a
value you do not know as opaque, and never read a number in an unknown unit as a plain quantity.

A graph edge's `delay_s` is that edge's own delay. The notice a reader gets is the sum along the
path behind it: a holder may sit behind a timelock or Zodiac Delay module, so do not read one
edge's 0 as "no notice".
