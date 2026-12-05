# Cleaning Desk — Proof

Dated evidence of the product working, in plain words. Every entry below was produced by an acceptance pass whose verdicts are backed by screenshots and records; the screenshots in this repository come from those same passes. All of it ran on our practice copy with fictional companies and people — no real customer's data is ever used as test material.

## December 5, 2026 — Access control, proven three ways

A staff account with access limited to its assigned records was checked on desktop, on phone-width web, and in the installed Android app: the allowed record opened everywhere, and the record outside its access was absent from both the list and search. In a companion pass, when a cleaner's employment at one of two companies was ended, signing in and switching to that company was refused on the spot — and the location service that follows time punches was shown, at the operating-system level, running for the surviving company's shift instead.

## December 5, 2026 — An invoice's full life

A test invoice was created, sent, and paid online by card; a partial refund was then decided and recorded, and the invoice, the payment record and the books agreed at every step.

## December 4–5, 2026 — Production rehearsal

A fresh deployment shaped exactly like production was proven before any real company is allowed near it:

- The version served read back as the accepted build — not assumed, read.
- The database was fully set up: all 103 setup steps applied, with zero differences from the expected state.
- A fictional owner signed in end-to-end, including the two-step verification a new owner must complete before uploading files.
- Files stored by one company round-tripped byte-for-byte; a second company, asking for the same files, correctly got nothing.
- A backup was taken and restored, and the restored copy behaved identically.
- The scheduled-jobs handler answered an authenticated call on time and processed its queue with no errors.

## Ongoing — the standing standard

- Every fix is re-tested on the build that carries it; a fix is counted only when the re-test passes.
- Test reports quote only text that appears in screenshot evidence taken during the pass.
- A pass that could not run in full is reported as partial, never rounded up to a pass.

---

© 2026 Robinson AI Systems. All rights reserved.
