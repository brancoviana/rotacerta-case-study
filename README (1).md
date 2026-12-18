# RotaCerta: A Real-Time Copilot for Rideshare Drivers

> **Case study.** The source code is private. This page covers the problem, the architecture and the engineering
> decisions. Demo and code walkthrough available on request.

![Offer cards](images/cards.png)

## The problem

In Brazil, rideshare drivers get an offer from Uber, 99 or inDrive and have **about 10 seconds** to accept or decline.
The offer shows a price, a distance and a time, but not what the driver actually cares about:

- How much do I earn **per km** and **per hour**?
- What's my **profit** after fuel and car costs?
- Does this ride take me **closer to or farther from home**?

Doing that math while driving is unsafe and too slow. Drivers end up accepting bad rides or declining good ones.

## The solution

RotaCerta is an Android app that **reads each offer from the screen as it arrives** and shows a color-coded card on top
of the rideshare app in under a second:

🟢 good · 🟡 average · 🔴 bad, based on the driver's own goals.

It also tracks completed rides (pickup → trip → completed / cancelled), checks its numbers against the platform's own
earnings counter, and builds daily and monthly reports with profit, hourly earnings and Excel export.

**One design rule:** the app **only reads and informs**. It never taps, accepts or declines anything inside the
rideshare apps.

## Architecture

```
┌──────────────────────── Android device (all processing on-device) ─────────────────────────┐
│                                                                                            │
│  Uber / 99 / inDrive screen                                                                │
│        │                                                                                   │
│        ├──► Accessibility Service ──► text nodes ─┐                                       │
│        │                                          ├──► OfferParser ──► Validation ──► Card │
│        └──► Screen capture ──► OCR ──────────────┘    (multi-app)     (cross-check   overlay│
│                     (ML Kit on-device;                                  vs. platform's      │
│                      Tesseract fallback)                                 own R$/km)         │
│                                                                                            │
│  TripTracker (GPS + screen state machine) ──► SQLite ──► Day / Month reports ──► .xlsx     │
│  IBGE census neighborhood gazetteer (embedded) ──► "closer to / farther from home"         │
└────────────────────────────────────────────────────────────────────────────────────────────┘
                     │ HTTPS only (events & venues; anonymous data only with consent)
                     ▼
        Python backend on a Linux VPS (systemd + Caddy, automatic TLS)
        Scrapes and normalizes city events, venues and hotels from many public sources
```

## Hard engineering problems

### 1. Reading screens you don't control
Rideshare apps change their layouts without notice, and some hide their text from accessibility services.
- **Two input channels**: accessibility text when available, **on-device OCR** when it's hidden.
- **Self-validation**: the parsed price is cross-checked against the platform's own "R$ X/km" estimate. Inconsistent
  readings are marked *"checking"* and re-read before the card is shown.
- **Negative cases matter**: the test corpus includes screens that look like offers but **are not**, so the parser
  never shows a card for them.

### 2. Getting money right
Drivers trust the app only if its daily total matches what the platform pays.
- A trip state machine handles stops, ride queues across apps, cancellations and app restarts.
- Totals are **reconciled** against the platform's "TODAY" earnings counter and earnings history.
- **Invariant tests** guarantee that the same day shows the same numbers on every screen and in the Excel export.

### 3. Privacy by design
- All reading and math run **on the device**. The network is used only for the project's own HTTPS backend.
- OCR analytics are disabled. A release gate blocks any build with cleartext traffic or unexpected permissions.
- Test fixtures use fictitious passenger names and addresses.

## Quality: reality-driven testing

| Metric | Value |
|---|---|
| Automated tests (Java) | **2,000+** (`@Test`) |
| Backend tests (Python) | **260+** |
| Real offer screens as fixtures | **160+** (including non-offer screens) |
| Full working days replayed end to end | **85+** |
| Android versions in the test matrix | 8 → 16 (API 26–36) |
| Production code | ~33k lines of Java, plus a Python backend |

- **Every production bug becomes a failing test first**: a real screen goes into `offers/`, or a real day goes into
  `dias/`. Only then is it fixed.
- **Fuzz testing** with fixed seeds across the parser, detector and trip tracker.
- **Visual and accessibility tests**: automatic screenshots at 360/412 dp, touch targets ≥ 48 dp, no clipped text.
- **Field audits**: offers exported from real use are re-read and compared with screenshots, and every mismatch
  becomes a new test case.

## Delivery: CI/CD with hard quality gates

- GitHub Actions: unit, integration (Robolectric) and end-to-end OCR tests, plus a parallel matrix across Android
  versions.
- An **APK verifier** blocks releases missing OCR assets, with wrong permissions, with non-HTTPS traffic or with
  analytics enabled.
- A **release gate script** (forbidden files → tests → fuzz with 4 seeds → backend → verified APK) must pass, and a
  git push hook **blocks pushing any commit the gate didn't approve**.
- Signed, reproducible releases, so every new APK installs over the previous one and keeps user data.
- Cost-aware CI: path filters, concurrency cancellation and manual-only heavy workflows to stay within a free quota.

## AI-native development workflow

RotaCerta is built by **a team of AI coding agents that I coordinate**. Each agent has a defined role, model and
guardrails:

| Role | Responsibility |
|---|---|
| **Acceptance** | Writes real-usage tests *before* implementation, without reading the code |
| **Implementer** | Builds the feature or fix against those tests |
| **Specialist** | Root-causes hard bugs (OCR, reconciliation) and does final review |
| **Reviewer** | Independent review (never the author), answers APPROVED / RETURN with file:line |
| **Designer** | Reviews every new or changed screen from generated screenshots |
| **Release** | Runs the gate and only says RELEASED when review and design approved |

- **Cost-aware routing**: mechanical work goes to the cheapest model, hard problems to the strongest.
- **Domain knowledge as code**: 7 area-specific skill files (offers/OCR, trips, places, reports, UI, video, server)
  are the source of truth that every agent loads before touching that area.
- **Guardrails, not trust**: hooks enforce the release gate. Agents cannot push unreviewed code, force-push or skip
  tests.

This is the same skill set forward-deployed AI work needs: turning a fuzzy real-world problem into specs, tests and
guardrails that let AI systems deliver reliably.

## Outcomes

<!-- TODO: fill in with real numbers. Examples: -->
- In daily use by **[N] drivers** in São Paulo, **[N] versions** shipped (currently v1.59).
- Offer reading accuracy: **[X]%** on audited real offers.
- Daily totals match the platform's earnings within **R$ [X]** on **[X]%** of days.

## Tech stack

`Java` `Android` `Accessibility Services` `ML Kit OCR` `Tesseract` `SQLite` `GPS` ·
`Python` `systemd` `Caddy` `Linux VPS` ·
`JUnit` `Robolectric` `JaCoCo` `Fuzz testing` · `GitHub Actions` ·
`Claude Code` `multi-agent workflows` `hooks & skills`
