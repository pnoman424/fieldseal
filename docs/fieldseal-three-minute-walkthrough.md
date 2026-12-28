# FieldSeal three-minute walkthrough

This script uses only the synthetic US demonstration path. It does not use real worker, customer, or site records, and it does not submit a live Midnight transaction.

Target length: under three minutes.

## Setup

1. Start the local app with synthetic data only.
2. Sign in as a manager in a demonstration organization.
3. Keep the public report available at `/en/demo-report`.

If a live preprod worker is not configured, stop at the local integrity receipt and say that anchoring is `not_submitted`. Do not describe a queued or synthetic fixture as a new network transaction.

## Timed path

| Time | Screen | What to show |
|---|---|---|
| 0:00–0:25 | Manager overview | Create or open the synthetic Level 2 EV charger work order. Point out that assignment does not grant competence, license, or professional responsibility. |
| 0:25–0:50 | Assignment brief | Show the known scope: hardwired 48 A charger, dedicated 60 A / 240 V circuit, fictional Bradenton residence. |
| 0:50–1:20 | Planning | The field professional records the understood scope, isolation method, and open questions. Planning considerations come from the US source pack: OSHA, AHJ / adopted code, residential documentation, and communications boundaries. These are prompts, not legal conclusions. |
| 1:20–1:45 | Review gate | A reviewer accepts or returns the frozen plan version. The private draft stays hidden from the reviewer until submission. |
| 1:45–2:15 | Evidence and completion | Show timestamped evidence from more than one worker, then the completion record: tests, safe closure, deviations, and handover notes. |
| 2:15–2:40 | Issue and archive | After completion review, issue the encrypted package. Report content, names, measurements, and files stay in FieldSeal. |
| 2:40–3:00 | Recipient verification | Open `/en/demo-report`. Verify the issued version, show purpose-limited access, then revoke access. Midnight, if shown, is only the commitment and recorded proof state. |

## What not to claim

- FieldSeal does not certify the electrical or communications work.
- Source prompts do not replace the adopted code, permit, inspection, or qualified review.
- A local receipt is not a Midnight confirmation.
- The public demo API must not return user, recipient, organization, credential, or arbitrary database content.

## Demo seed

Use `seed_demo_team.py` with a demonstration organization to add the synthetic US team:

- Maya Chen (synthetic), journeyman electrician
- Luis Ortega (synthetic), communications technician
- Priya Shah (synthetic), apprentice
- Dana Whitaker (synthetic), reviewer / AHJ

All names, emails, and roles are fictional. Emails use the `.invalid` domain.
