# Prompt files

Copy this folder to `docs/prompts/` in your repo. Phase 1 files (p1-*) are in the Build Playbook doc.

Run one file per branch, in this order. Use the opener from the playbook:

Read .github/copilot-instructions.md and docs/PROJECT_STATE.md. Then read docs/prompts/<file>.md and follow it exactly. Before changing anything, reply with a plan of at most 8 bullets and list the assumptions you will make. Wait for me to say go.

Order:
P2: p2-articles-items, p2-pieces-measurements, p2-search-filters
P3: p3-customers, p3-availability-engine, p3-booking-wizard, p3-calendar-history
P4: p4-payments-ledger, p4-pickup, p4-return-inspection, p4-cancellation-changes
P5: p5-admin-settings, p5-staff-management, p5-advance-release, p5-audit-viewer
P6: p6-receipts, p6-reminders, p6-dashboard
P7: p7-reports-export, p7-qr-scan, p7-images, p7-csv-import
P8: p8-pwa-shell, p8-local-store, p8-outbox-sync, p8-conflicts, p8-offline-session
P9: p9-tests-a11y, p9-transfers, p9-multi-branch

Before starting a file, read it. Prompts are written from the plan, so adjust anything that no longer matches what was actually built (see PROJECT_STATE.md).
