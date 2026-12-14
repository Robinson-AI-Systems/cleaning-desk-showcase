# Cleaning Desk — Proof

Dated evidence of the product working, in plain words. Every entry below was produced by an acceptance pass whose verdicts are backed by screenshots and records; the screenshots in this repository come from those same passes. All of it ran on our practice copy with fictional companies and people — no real customer's data is ever used as test material.

## December 13–14, 2026 — Work filed with no signal

A cleaner with no connection used the phone app to file an "I already started" note giving the time work actually began. The note saved on the phone at once; when signal returned it sent itself without the app being reopened, and the office's time review showed the real start time alongside the correction waiting for approval — nothing lost, nothing re-typed.

## December 13, 2026 — Who is here, and who is not

The office recorded the day's crew presence and the record held everywhere it was checked: a person marked not here was stopped from starting work, a person swapped in partway through saw the visit and counted as part of the crew, and a team visit closed once the people actually there had finished. On the office phone view, a crew card showed the same picture — who was here, who was not, and who was on a break.

## December 13, 2026 — An alert on a real phone

A crew-check alert was sent while the office marked a crew member not here, and it was delivered to a real phone — not a test device or an emulator — with notifications turned on. Tapping the alert opened the app on the day view, showing the not-here record it was about.

## December 6–7, 2026 — The assistant's two levels of access

An office user with no go-ahead from the owner opened the in-app assistant in the installed Android app and got guide mode: a how-to question was answered from the product guide, and questions about records and requests to draft work were plainly refused — all at zero cost. The owner then switched that person on, and a fresh sign-in reached the full assistant; switching them off again restored guide mode, word for word. The web had already passed the same checks; the installed app now matches it.

## December 6, 2026 — Access ending on its date

A staff account whose access was set to end on a named date was checked before and after that date arrived: while the access was live, only the record it covered could be seen; once the date passed, that record was gone from the list and from search on desktop, on phone-width web and in the installed Android app. Restoring the access brought the record back exactly as it was.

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
