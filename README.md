# Ionic Angular Repro: `ion-segment` A11y Announcement

Minimal reproduction app for an accessibility issue where `ion-segment` / `ion-segment-button` are not announced with the correct tab position by screen readers.

## What This Reproduces

When focus lands on segment buttons, some screen readers announce incorrect set position details, for example:

- Announcing `"1 of 1"` when there are multiple tabs.
- Announcing only `"tab"` without the expected position/count.

The expected experience is position-aware tab announcements, such as `"First tab, 1 of 3"`.

## Repro Scope

- Framework: Ionic Angular (standalone)
- View under test: `src/app/home/home.page.html`
- UI under test: single `ion-segment` containing three `ion-segment-button` options
- Default route: `/home`

## Prerequisites

- Node.js (LTS recommended)
- npm
- Ionic CLI

Install the Ionic CLI if needed:

```bash
npm install -g @ionic/cli
```

## Quick Start

```bash
npm install
ionic serve
```

Then open the app URL shown in terminal (typically `http://localhost:8100/home`).

## Reproduction Steps

1. Launch the app.
2. Enable a screen reader:
   - macOS/iOS: VoiceOver
   - Android: TalkBack
3. Move focus to the segment control on the Home page.
4. Navigate across the segment buttons (`First`, `Second`, `Third`).
5. Observe spoken feedback for tab role and position count.

## Expected vs Actual

### Expected

- Segment buttons are announced as tabs with accurate set position/count.
- Example: `"First tab, 1 of 3"`, `"Second tab, 2 of 3"`, etc.

### Actual

- Position/count can be incorrect or omitted.
- Common output patterns include `"1 of 1"` or plain `"tab"`.

## Useful Commands

```bash
# Start web dev server
npm start

# Build web assets
npm run build

# Run unit tests
npm test

# Lint
npm run lint

# Build and run on Android (Capacitor)
npm run run:android

# Build and run on iOS (Capacitor)
npm run run:ios
```

## Device Testing Notes

- For native testing, ensure platform projects are prepared (`android/`, `ios/`).
- If web code changes are not reflected in native runs, rebuild and sync before launching:

```bash
npx cap sync
```

## Versions

At the time of this repro setup:

- `@ionic/angular`: `^8.0.0`
- Angular packages: `20.3.25`
- `@capacitor/core`: `8.4.2`

See `package.json` for the authoritative and current versions.

## Project Purpose

This repository is intentionally minimal and focused on reproducing one accessibility behavior. It is not intended as a production template.
