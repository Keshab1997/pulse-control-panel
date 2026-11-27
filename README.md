# AppPulse Control Panel

**Zero-cost, zero-backend Web Control Panel for managing `pulse.json` (`app_pulse_kit`) across all your Flutter apps from one screen — mobile & desktop friendly.**

## Features

- **Manage all Flutter apps from one sidebar**: pre-loaded with `Keshab1997` Flutter repos + add any custom `owner/repo`.
- **Visual Editors (no manual JSON typos)**:
  - **Soft & Force Updates**: `latestVersion`, `latestBuildNumber`, `minSupportedVersion`, `minSupportedBuildNumber`, Play Store / App Store URLs, What's New bullets.
  - **1-Switch Maintenance Mode**: emergency toggle, message, ETA, support link, retry button.
  - **Scheduled Notices**: add/edit/remove notices (`info`, `success`, `warning`, `critical`, action CTA).
  - **Feature Flags**: toggle booleans, edit numbers/strings, add new kill-switches.
  - **Broadcast Notice**: push one announcement to all apps in 1 click.
- **Direct GitHub Load & Push**: paste a Fine-Grained GitHub PAT (stored **only in your browser's `localStorage`**) to pull & commit `pulse.json` directly to `main` (UTF-8 / বাংলা safe).
- **Works Offline Too**: edit visually and Copy or Download `pulse.json` with zero login.

## How to Host for Free on GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch** → `main` / `(root)` → **Save**.
3. Open `https://keshab1997.github.io/pulse-control-panel/` from your phone or laptop!
