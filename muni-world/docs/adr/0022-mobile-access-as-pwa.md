# ADR-0022: Mobile access as an installable PWA over the existing pages

- **Status:** Proposed
- **Date:** 2026-09-18
- **Deciders:** Oleg
- **Tags:** ui, mobile, muni-world

## Context

The owner increasingly works from a phone (the AWS bring-up was designed phone-only) and asked for a
mobile version of muni-world. The UI today is three server-served static HTML pages polling REST
(ADR-0028 posture inherited from jethro: no Node toolchain, no build step), already partially
responsive (the browse grid collapses at 900px). The workflows are glanceable — readiness, newest
OAS results, coverage plan, a bond's detail — not data entry; the one heavy interaction (uploading
OS PDFs) stays a desktop task. Whatever we choose must ride the existing deployment (one jar serving
static resources, reached through the IP-locked security group / basic-auth edge) and must not
introduce a second codebase to keep truthful.

## Decision

We will make the existing pages an **installable PWA**: a responsive pass on the three pages
(stacked detail panel, touch-sized targets, no horizontal scroll at 390px), a `manifest.json` +
icon so *Add to Home Screen* yields a fullscreen app-like muni-world, and one new phone-first
**watch view** — readiness count, newest OAS results across the σ band, coverage-plan top entries —
as the mobile landing. No service-worker offline caching in v1 (stale analytics presented as
current is worse than a spinner — the ADR-0011 quarantine instinct applied to the UI); revisit only
with a concrete offline need. If alerting is ever wanted (e.g. refunding efficiency crossing
Kalotay's ~90%), installed PWAs support web push on current iOS/Android — no native app required.

## Alternatives considered

- **Native app (Swift/Kotlin or React Native/Flutter).** Rejected: a second codebase and toolchain,
  app-store distribution for a single user, and nothing in the workflow needs OS integration.
  Every screen is a rendering of REST data the pages already show.
- **Capacitor/Tauri wrapper around the pages.** Rejected for now: buys only store presence and
  push-before-iOS-16.4 — neither needed; costs the Node toolchain ADR-0028 deliberately excludes.
  Deferred trigger: a required OS capability (files, biometrics) that web APIs cannot reach.
- **Separate mobile site (`m.` pages).** Rejected: two HTML sources for one truth drift apart —
  exactly the stale-doc failure mode this repo treats as worse than absence.

## Consequences

- Positive: one codebase stays truthful; works today over the existing AWS/Pi deployment and auth;
  install-to-home-screen with zero distribution overhead; web push remains reachable later.
- Negative: iOS PWAs remain second-class — no store presence, storage evictable under pressure,
  push only after explicit install + permission; the "app" is only as available as the node and
  the IP-locked edge (a phone hopping networks must update the allowed CIDR to reach it).
- The watch view adds a fourth page to keep in step with the API (StaticPageTest extends to it).

## Related

ADR-0001 (independent jar serves the UI), muni ADR-0021 on the `claude/muni-world-aws-deploy`
branch (the edge this must be reachable through), jethro ADR-0028/0017 (static-pages posture).
