# ViRit Phase 2 #1 — Booking Widget Report (Dec 25, 2026)

**Status: prepared Dec 25, 2026. NOT yet shared with Tony. Nothing has been sent.**
Fake data only; no real booking/charge, no email/SMS/push to real recipients,
no external credentials, no substitutions.

## What was built

Stack `widget-booking` (`stk_wfb5dnfxmsti`). Shape **widget ×
customer-facing/booking × SMB/consumer** — an embeddable appointment-booking
card a small business pastes into its site.

- **15 components** (catalog-verified exact IDs): access-control, auth-tokens,
  calendar-files, dates, money, templates, qr-generator, search-engine, cache,
  flagsmith-flags, input-validation, ids, humanize, locale-formatting,
  python-slugify.
- **8 tables:** bk_services, bk_providers, bk_slots, bk_customers, bk_bookings,
  bk_ledger, bk_audit, bk_notifications. Indexes `bk-services` (service
  name/slug only) and `bk-verify` (booking code + status only) — customer
  name/email/phone/private note never indexed.
- **9 flows:** bkSetupDemo, bkRegisterCustomer, bkListAvailability, bkBook,
  bkPayBalance, bkCancel, bkReschedule, bkVerifyBooking, bkSearchServices.
- Frontend: `~/workspace/virit-widget-booking-site/` — demo host page framing
  the compact widget card + embed snippet, plain how-to-read, 13-step journey,
  `__CLIENT_KEY__` placeholder (publish pending Joel's client-key paste).

## Journey (tag bkxmwzv, capacity 1/slot, $80 price = $25 deposit + $55 balance)

Non-owner setup 403 → setup 856ms (slug, $80.00) → duplicate setup 409 →
3 customers registered, bad email 400 → availability 3 open slots, private
token absent → service search hit, private-token search 0 hits → wrong
deposit 400, unregistered customer 404 → book 10:00 856ms, confirmation text,
.ics `DTSTART:20270315T100000` → double-book full slot **409** → public verify
confirmed, private token absent from output → pay balance: other customer
403, wrong amount 400, exact $55 paid, re-pay 409, cancel-paid 409 →
**parallel race for 11:00 slot: one 200, one 409 — serialized correctly** →
cancel other's booking 403 → cancel winner (see VIR-BK-002: first attempt
400 after writes persisted; flow fixed, clean cancel retested 615ms) →
re-cancel 409 → verify cancelled → rebook freed slot 200 → reschedule
11:00→12:00 (.ics `DTSTART:20270315T120000`), other-customer reschedule 403,
reschedule onto full slot 409 → availability back to the freed 11:00 slot.

Consistency: ledger BK1 deposit 2,500¢ + balance 5,500¢ = **8,000¢ = price**;
cancelled race booking deposit 2,500¢ + refund −2,500¢ = **0**; slots end
booked_count = capacity on full slots, 0/open on freed slot. Warm steps
283–856ms.

## Defects (VIR-BK-001..008; all recurrences, recorded in tracker OCC-BK-001..010)

- **VIR-BK-001 S1 — Flagsmith cold start 503 after 75,440ms** (getFlag,
  correct `{name}` schema). 13th stack in a row. Recurrence of VIR-M-002.
- **VIR-BK-002 S1 — no rollback on mid-flow failure, again.** First bkCancel
  returned 400 (`bk_audit.detail must be text` — audit detail bound to a
  number) *after* refund ledger row, cancellation, and slot-free had all
  persisted; caller saw failure, booking was actually cancelled, retry 409,
  no partlyDone signal. Flow fixed (audit detail literal), clean cancel
  retested. Recurrence of VIR-M-003 (prog10 VIR-CE-002, prog11 VIR-ML-002).
- **VIR-BK-003 S2 — Feb 30 accepted everywhere:** setup with
  `startsOn 2027-02-30` 200, `isValidDate` true, booking confirmed, .ics
  `DTSTART` silently rolled to `20270302`. Recurrence of VIR-M-007.
- **VIR-BK-004 S2 — past-date booking accepted:** slot `2020-01-01T10:00`
  booked 200; no date comparison in flows. Recurrence of VIR-M-013.
- **VIR-BK-005 S2 — search does not auto-index:** direct `bk_services` insert
  ("Zebra Autoindex Cut") absent from `bk-services` search, 0 hits; manual
  indexing in setup flow required. Recurrence of VIR-M-008.
- **VIR-BK-006 S2 — no flow arithmetic:** booked_count, balance, paid total,
  and refund sign are all caller-computed and unchecked. VIR-M-012.
- **VIR-BK-007 S2 — flow run state privacy:** bkVerifyBooking *output* is
  status/service/start only, but run state exposes the full booking row
  (customer_code, deposit/balance/paid) to the client-key holder. VIR-M-004.
- **VIR-BK-008 S3 — schema discovery + cold latency:** flagsmith getFlag
  `{flag}` rejected (takes `{name}`); cold first calls 2,326–4,137ms vs
  283–856ms warm; audit/notification rows caller-maintained. VIR-M-021/022/030.

## Positives

Race serialized correctly (widget shape, capacity 1); guards held (403/404/
400/409 as designed); public/private search boundary held; .ics DTSTART exact
on real dates; money reconciled to the cent; locale currency `$80.00`,
humanize `1,234,567`; cancel→free→rebook and reschedule propagation clean
after the VIR-BK-002 fix.

## Next

Scoped client key (9 bk* flows) → Joel paste → wire + findings.md → repo
`virit-widget-booking` + Pages. Then Phase 2 continues (widgets/tools/CRM).
Nothing sent to Tony.
