# <img src="./assets/mytechface-icon.svg" alt="MyTechFace" width="32" align="absmiddle" /> MyTechFace Releases

Official distribution hub for signed Windows installers and Over-the-Air (OTA) update metadata across MyTechFace desktop applications.

- **Downloads portal:** https://downloads.mytechface.com
- **Products hosted here:**
  - <img src="./assets/mytechface-dine-icon.svg" alt="MyTechFace Dine" width="18" align="absmiddle" /> `radmin-v*` — **MyTechFace Dine-Admin** (Restaurant POS, KDS & GST Billing; uses the MyTechFace Dine logo and retains the `radmin-v*` tag prefix for existing auto-updater compatibility)
  - <img src="./assets/mytechface-billing-icon.svg" alt="MyTechFace Billing" width="18" align="absmiddle" /> `billflow-v*` — **MyTechFace Billing** (GST Billing & Finance, *planned*)

> **Note:** This repository hosts **release binaries and update manifests only** (`.exe`, `.blockmap`, `latest.yml`, `beta.yml`) plus the small brand icons used above. Application source code lives in private repositories. Automatic updates are delivered seamlessly inside each desktop app via `https://downloads.mytechface.com/<app>/`.

## Tag Naming Convention
- Stable release: `<app>-vX.Y.Z` (e.g., `radmin-v1.3.0`)
- Beta / pilot release: `<app>-vX.Y.Z-beta.N` (marked as prerelease)
