# ViRit Booking Widget — Phase 2 stack #1

Embeddable appointment-booking widget for a small business site, live on one
ViRit stack (`widget-booking`): 15 components, 8 tables, 9 guarded flows.
Shape: widget × customer-facing/booking × SMB/consumer. Fake data only —
no real booking, no real charge, no email/SMS/push to real recipients.

**How to read the demo:** the page frames a fake barbershop host site; the
dark card is the widget a business would embed. Run steps in order; green =
worked, red "must refuse" steps are supposed to fail (double-book, cancel
someone else's booking). Money: $25 deposit + $55 balance = $80 price.

Journey: setup service/provider/3 slots → register customers → list
availability → book 10:00 (deposit, .ics, QR) → double-book refused →
public verify (status only) → pay balance → book 11:00 → cancel-other
refused → reschedule to 12:00 → cancel with refund → service search.

Findings: [findings.md](findings.md). Prepared Dec 25, 2026 —
**not yet shared with Tony.** Joel approves and sends it himself.
