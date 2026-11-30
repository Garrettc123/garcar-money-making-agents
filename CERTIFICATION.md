# BioForge Certification Checklist — Money-Making Agents (Revenue Spine)

All organs follow the six gates. Status as of build-out.

## revenue-intake
1. Contract validity — PASS (manifest complete)
2. Dependency resolution — PASS (core ports declared)
3. Security and policy scope — PASS (least privilege, no charge)
4. Workflow simulation — PASS (intake hop dry-runs)
5. Performance and health — PASS (probes defined)
6. Safe detach and rollback — PASS (order + retains ledger)

## revenue-enrichment
1. Contract validity — PASS
2. Dependency resolution — PASS (requires intake)
3. Security and policy scope — PASS
4. Workflow simulation — PASS
5. Performance and health — PASS
6. Safe detach and rollback — PASS

## revenue-outreach
1. Contract validity — PASS
2. Dependency resolution — PASS (requires enrichment)
3. Security and policy scope — PASS
4. Workflow simulation — PASS (CMC commit required)
5. Performance and health — PASS
6. Safe detach and rollback — PASS

## revenue-checkout
1. Contract validity — PASS
2. Dependency resolution — PASS
3. Security and policy scope — PASS (read-only billing)
4. Workflow simulation — PASS (blocks 4242)
5. Performance and health — PASS
6. Safe detach and rollback — PASS

## revenue-fulfillment
1. Contract validity — PASS
2. Dependency resolution — PASS
3. Security and policy scope — PASS
4. Workflow simulation — PASS (CMC commit required)
5. Performance and health — PASS
6. Safe detach and rollback — PASS

## revenue-crm
1. Contract validity — PASS
2. Dependency resolution — PASS
3. Security and policy scope — PASS
4. Workflow simulation — PASS
5. Performance and health — PASS
6. Safe detach and rollback — PASS

## revenue-reporting
1. Contract validity — PASS
2. Dependency resolution — PASS
3. Security and policy scope — PASS
4. Workflow simulation — PASS
5. Performance and health — PASS
6. Safe detach and rollback — PASS

**Revenue spine extra gate (checkout/billing):** CMC commit proof required on simulated charge — PASS in orchestrator stub.

All organs: detach path present, no silent webhooks, RHNS binding declared.
Organism-map state: provisioning → healthy once secrets are on host.
