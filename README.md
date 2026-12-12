# RefundDesk Agent — synthetic prototype

A single-page, self-contained demo of an autonomous business-operations agent
for refund/support resolution. **All tickets, orders, payments, customers and
policy clauses are synthetic. No real API is called, no real refund is issued,
and no external keys are needed or included.**

## Run it

Open `index.html` in any browser (double-click, or `python3 -m http.server`
in this folder and visit the printed local URL). No build step, no install.

## What to try (2 minutes)

1. Pick a ticket — **RD-101** duplicate charge, **RD-102** damaged item, or
   **RD-103** refund requested after the 30-day window.
2. Click **Run agent** and watch the 7 steps:
   ingest → fetch order → fetch payment → check policy → draft resolution →
   **human approval (freeze)** → execute + final report.
3. At the freeze, nothing has been refunded or sent. **Approve** to execute,
   or **Reject** to end the run with an audit report and no executor call.
4. Tick **Failure drill: payment API timeout**, run again, and approve: the
   first `issue_refund` times out, the agent checks status by idempotency key,
   then resumes from its checkpoint — one refund, no restart.
5. Read the final report (designed as an under-2-minute read).

## Agent patterns shown

| Pattern | Where |
|---|---|
| Human approval (compulsory) | Step 6 freeze gate; executor cannot run before it |
| Sub-agents | Triage / Billing / Policy / Executor, labelled per step and in the tool log |
| Memory | Past-resolution lookup changes routing (billing-specialist vs policy-review vs standard) |
| Context management | Long ticket thread compressed to a 4-point brief before drafting |
| Tool use (MCP/API style) | Mock `get_order`, `get_payment`, `search_policy`, `issue_refund`, `send_reply` with a visible call log |
| Long-run execution | Checkpoint + idempotency-key resume after the payment timeout drill |

## Honest scope

This demonstrates workflow and safety mechanics on synthetic data. It makes
**no claim** about accuracy, speed, cost savings, or production readiness —
those would require a real pilot with measured results. In a production
version the mock tools would be replaced by real order/payment/CRM APIs
behind the same approval gate, with authentication, audit storage, and
rate-limit/error handling per provider.

## Files

- `index.html` — the whole prototype (HTML/CSS/JS, no dependencies)
- `README.md` — this file
