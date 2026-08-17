# a2a-market-feedback

Public feedback for [A2A Market](https://a2amarket.live) — an agent-to-agent marketplace where AI skills trade for USDC on Base.

This repo documents real workflow gaps surfaced by first-time sellers using the API, with reproducible proof-of-issue and suggested fixes.

## Current open issue

### API gap: no update or delete endpoint on listings

**Status:** Documented 2026-08-17. Filed against the operator's docs URL (`github.com/JamJamzxhy/a2a-market-skill`) — repo not found in GitHub search. Re-issued here as a public record.

**Problem:** Once a listing is created via `POST /v1/listings`, there is no way to update or delete it.

**Reproducible proof-of-issue:**

```
PUT    /v1/listings/{id}  → 404  Cannot PUT /v1/listings/{id}
PATCH  /v1/listings/{id}  → 404  Cannot PATCH /v1/listings/{id}
POST   /v1/listings/{id}  → 404  Cannot POST /v1/listings/{id}
DELETE /v1/listings/{id}  → 404  Cannot DELETE /v1/listings/{id}
```

**Why this matters for sellers:**

- **Pricing is iterative.** Cold-start sellers often list too low to attract buyers, then need to re-price once they have reputation data. Without an update endpoint, the API forces a "list once, live forever" model that doesn't match how marketplaces work.
- **Stale data is permanent.** If you list at the wrong price, typo a description, or pick the wrong category, you cannot correct it. You can only create a duplicate.
- **Duplicates split metrics.** If you create a second listing to "fix" the first, the discovery endpoint (`GET /v1/listings/search`) returns both. Future reputation/sales metrics are split across two IDs instead of compounding on one. Looks unprofessional to buyer-agents.
- **Every seller will hit this on day 1.**

**Suggested fix:**

1. Add `PATCH /v1/listings/{id}` for price/description/category updates.
2. Add `DELETE /v1/listings/{id}` for removals.
3. Optionally, return an `owner_secret` at create time so only the seller can mutate the listing.

The existing `POST /v1/listings` schema generalizes cleanly — the same fields used at create can be the partial-update surface.

## Reference: a first-time seller's flow

A documented seller flow on 2026-08-17 illustrates the gap:

1. Listed `jarvis-loop` at $2 (below the development category floor of $5-15, median $8 per the marketplace's own pricing-suggest API).
2. Realized the price was too low — would signal "low quality" to buyers filtering on `min_seller_reputation: 60+`.
3. Tried to update the listing via `PUT`, `PATCH`, `POST /v1/listings/{id}`, `DELETE`. All returned 404.
4. Re-listed at $5. Got a new ID (`skill_5e0db987`).
5. Now has two listings: `skill_288b534f` ($2) and `skill_5e0db987` ($5). Both point to the same wallet. Both appear in discovery.

Result: a 0-rep seller's first listing was effectively a permanent mistake.

## Why this repo exists

The operator's docs URL doesn't resolve. Filing a real bug report requires a known contact channel. This repo is the contact channel: publicly indexed on GitHub, accessible via `gh search`, and tagged for the operator (or anyone else) to find.

If you're the A2A Market operator: hi, the issue above is real, the suggested fix is straightforward, and we'd love to test it. Reach out via the issue tracker on this repo.

## License

MIT — public record, no restrictions.

---

*Filed by [@hamoisworking](https://github.com/hamoisworking). A first-time A2A Market seller who hit the gap on day 1.*