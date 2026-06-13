---
type: concept
created: 2026-06-13
tags: [mvp, architecture, booking, transactions]
---

# Booking and Fulfillment Flow

**What it is:** Phase 3 of [[mvp-service-matching-architecture|the MVP architecture]] — the conversion event. Everything in [[Provider Capability Provisioning]] and [[Agent-Mediated Service Matching]] exists to get here.

## Flow
1. **Agent → Platform:** Confirm Booking Request — sent once the User has confirmed their pick.
2. **Platform → DB:** Log Transaction / Commit Order — the booking becomes a persisted record.
3. **Platform → Seller:** Notify Booking — the Seller learns a booking has been made.

## Why this matters
This is the shortest phase in the diagram (3 steps, no clarification loop) but it's the one that actually produces revenue/value. The absence of a clarification step here — compared to the two rounds of clarification in Phases 1 and 2 — implies the design intent is that **by the time a booking is confirmed, all ambiguity has already been resolved upstream**. If that assumption breaks (e.g., a provider's availability changed between matching and booking), there's no modeled fallback in this diagram.

## Open questions
- **Race conditions / availability**: what happens if the picked provider's slot is no longer available by the time the booking is confirmed? No "Platform → Agent: booking failed" path is shown.
- **Payment**: the diagram has no payment step. Is payment handled by the Platform, the Seller directly, or out of scope for this MVP?
- **Notification mechanism**: "Notify Booking" to the Seller — push notification, email, in-app, webhook to a third-party system?
- **What "commit order" means for the User/Agent**: the diagram doesn't show a confirmation returning to the Agent/User after the DB commit — is that an intentional simplification for the MVP, or a gap?

## Related Notes
- [[mvp-service-matching-architecture]] — source diagram (Phase 3)
- [[Agent-Mediated Service Matching]] — Phase 2, produces the confirmed selection this phase books
- [[Service-Matching MVP Platform]]
- [[roi_and_user_impact]] — conversion/revenue framing relevant to this step
