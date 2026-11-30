# Garcar Money-Making Agents
## BioForge Revenue Spine — Full-Stack Sales & Revenue Automation

**Product:** Garrett.ai / Garcar Enterprise  
**Default Wedge:** LLA-47 Lead Leak Audit ($47)  
**Live Payment Link:** https://buy.stripe.com/3cI00j7YV0hQgDp8BR43S2v  
**Stripe Account:** `acct_1SS3dpFKGbk21LK5` (livemode)  
**Storefront:** https://garrettc123.github.io/  

This package builds out the money-making agents as attachable BioForge organs. Each agent is a governed organ with contract, RHNS binding, CMC gate, certification, and detach path.

### Walking Skeleton (closes money)

1. **Intake** — Capture lead from form, scrape, or HubSpot
2. **Enrichment** — Normalize + estimate first-response gap (the money)
3. **Outreach** — Gate and send LLA-47 email with live payment link
4. **Checkout** — Detect Stripe `paid=true` + last4 != 4242
5. **CRM Sync** — Log paid order to HubSpot
6. **Fulfillment** — Deliver 48-hour leak map same day
7. **Reporting** — Executive revenue event + proof hash

### Organs

- `revenue-intake`
- `revenue-enrichment`
- `revenue-outreach`
- `revenue-checkout`
- `revenue-fulfillment`
- `revenue-crm`
- `revenue-reporting`

### Quick Start

```bash
# Set secrets on host (never in chat)
export STRIPE_SECRET_KEY=sk_live_...
export STRIPE_WEBHOOK_SECRET=whsec_...
export HUBSPOT_API_KEY=...
export OPENAI_API_KEY=...   # optional for enrichment

python3 orchestrator.py --demo
```

### Live Rules

- Never charge or test with card 4242 on livemode.
- Cash = Stripe charge with `paid=true` and last4 != 4242.
- Outreach and fulfillment require CMC `commit`.
- Proof hash attaches to every paid order for Sovereign One / ZEUS handoff.

See `organs/` for manifests and the orchestrator for the walking skeleton.
