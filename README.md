# Lineup - Live Sports TV Guide

**What sports are on right now, and where can I watch them?**

Lineup is a TV-first app that shows live and upcoming games across the streaming services you already pay for. Pick
your services once, and Lineup shows what's on, with live scores, and opens the right streaming app with one press of
the remote.

**Get it on the [App Store](https://apps.apple.com/us/app/lineup-live-sports-tv-guide/id6762933531) (iPhone, iPad and Apple TV), [Google Play](https://play.google.com/store/apps/details?id=com.sandyberg.lineup) (Android phones and TVs) and Roku.**

![Lineup on a TV: every sport, live games first, with the services that carry each one](screenshots/hero.png)

> This repo is a showcase. The source code is private; I'm happy to walk through it or share access on request.

## Where it runs

| Store | Devices | Built with |
|---|---|---|
| [App Store](https://apps.apple.com/us/app/lineup-live-sports-tv-guide/id6762933531) | iPhone, iPad, Apple TV | React Native (Expo) |
| [Google Play](https://play.google.com/store/apps/details?id=com.sandyberg.lineup) | Android phones and tablets, Android TV | React Native (Expo) |
| Roku | Roku TVs and streaming players | BrightScript / SceneGraph |

## What it does

- **Live and upcoming games** for today and tomorrow, across 11 sports: NFL, NBA, MLB, NHL, soccer, college football,
  college basketball, MMA, golf, tennis and racing.
- **Only what you can watch.** Choose your services (YouTube TV, Hulu + Live TV, ESPN+, Peacock, Paramount+, Prime
  Video, Apple TV+, plus league packages like MLB.TV, NBA League Pass, NFL+ and NFL Sunday Ticket), and each game shows
  which of them carry it.
- **One press to watch.** Deep links open the right streaming app on the TV.
- **Built for the couch.** A 10-foot dark UI, full D-pad and remote navigation with clear focus states, and "Press OK
  to watch on [service]" hints.
- **No account.** Preferences stay on the device; times show in your own time zone. Lineup collects no personal data.

![First launch, pick your services, watch](screenshots/how-it-works.png)

## How it's built

```
[Sports data sources] ──→ [Lineup API] ──→ /api/events ──┬── iPhone, iPad, Apple TV
                            │                            ├── Android phones, Android TV
            normalize, dedupe, map broadcast              └── Roku
            channels to streaming services,
            add league packages (MLB.TV, League Pass…)
```

- **One API for every screen.** A TypeScript / Express service pulls schedules and TV listings from several sports data
  sources, merges and de-duplicates events, maps each broadcast channel to the streaming services that carry it, and
  adds league packages. Every app reads the same endpoint, with caching and rate limiting in front.
- **One React Native (Expo) codebase** for iPhone, iPad, Apple TV, Android phones and Android TV; Roku is a native
  BrightScript / SceneGraph channel.
- **Tested before it ships.** 400+ automated tests: app unit tests, server unit and integration tests (rate limiting,
  auth, cache, error handling) and Playwright end-to-end tests of onboarding, the guide and settings. Coverage thresholds
  are enforced (99%+ of app lines).
- **Deployed by CI.** Every push to `main` runs the whole suite in GitHub Actions; only a green run deploys the API.

## Contact

Questions, or want a walkthrough of the code? Open an issue here, or see the
[privacy policy and contact details](https://livesportstvguide.com/privacy).

---

© 2026 Mitch Sandberg. All rights reserved. Screenshots show the TV app.
