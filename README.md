# RotaCerta

An Android app that helps rideshare drivers decide fast if a ride offer is worth it. The code is private, so this page is only a write-up of what it does and what I learned building it.

![Offer cards](images/cards.png)

## Why I built it

In Brazil, when an offer from Uber, 99 or inDrive shows up, the driver has about 10 seconds to accept or decline. The screen shows a price, a distance and a time. It doesn't show what the driver really wants to know: how much per km, how much per hour, what is left after fuel and car costs, and if the ride takes you closer to home or farther away. Doing this math while driving is not safe, so people end up taking bad rides and skipping good ones.

## What it does

RotaCerta reads the offer from the screen and puts a small card on top of the rideshare app in less than a second. Green is good, yellow is average, red is bad, based on goals the driver sets. After the driver accepts, it follows the ride (pickup, trip, finished or cancelled), compares its totals with the earnings counter in the platform's own app, and builds daily and monthly reports with an Excel export.

It only reads and shows information. It never taps, accepts or declines anything inside the other apps.

## How it works

Everything runs on the phone. I read the screen text with an Android accessibility service. Some apps hide their text from it, so in that case I capture the screen and run OCR (ML Kit, with Tesseract as backup). A parser turns the text into price, distance and time, then checks the result against the R$/km value that the platform already shows. If they don't match, the card says "checking" and the screen is read again.

There is also a small Python backend on a Linux VPS (systemd and Caddy) that collects public information about events and venues in the city. The only network traffic from the app is to this backend, over HTTPS.

## The hard parts

**Screens I don't control.** The apps change their layout without warning. My test set also has screens that look like offers but are not, because showing a card on the wrong screen is worse than showing nothing.

**The money has to add up.** Drivers only trust the app if the daily total matches what the platform pays. The trip tracking has to handle stops, cancellations, queued rides and the app restarting in the middle of a ride. I have tests that check that the same day shows the same numbers on every screen and in the Excel file.

**Privacy.** Nothing leaves the phone except what goes to my own backend. OCR analytics are off, and the release script fails if a build has cleartext traffic or permissions I didn't expect. Test data uses made-up names and addresses.

## Testing

Every bug found in real use becomes a failing test first. A real screen goes into the folder of offers, or a real day goes into the folder of full days, and only then I fix it.

Right now: 2,000+ Java tests, 260+ Python tests, 160+ real offer screens as fixtures (including screens that are not offers), and 85+ full days replayed from start to end. It is tested on Android 8 to 16. The app has about 33k lines of Java, plus the backend. I'm at version 1.59.

CI runs on GitHub Actions. A release script runs all the checks (forbidden files, tests, fuzzing with four seeds, backend tests, APK check), and a git hook refuses to push any commit that didn't pass it.

## How I build it

I build it with AI coding agents, and I'm the one coordinating them. One writes tests from real usage before the code exists, one implements, one reviews (never the same one that wrote the code), one looks at screenshots of every UI change, and one runs the release checks. Hooks enforce the rules, so an agent can't push unreviewed code or skip the tests. I keep short notes for each area (offers and OCR, trips, places, reports, UI, server) and the agents read them before touching that area.

## Stack

Java, Android, Accessibility Services, ML Kit, Tesseract, SQLite, Python, systemd, Caddy, JUnit, Robolectric, GitHub Actions, Claude Code.
