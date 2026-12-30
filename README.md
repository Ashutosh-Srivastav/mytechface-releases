# MyTechFace Releases

Official distribution hub for signed Windows installers and Over-the-Air (OTA) update metadata across MyTechFace desktop applications.

- **Downloads portal:** https://downloads.mytechface.com
- **Products hosted here:**
  - `radmin-v*` — **MyTechFace R-Admin** (Restaurant POS, KDS & GST Billing)
  - `billflow-v*` — **MyTechFace BillFlow** *(planned)*

> **Note:** This repository hosts **release binaries and update manifests only** (`.exe`, `.blockmap`, `latest.yml`, `beta.yml`). Application source code lives in private repositories. Automatic updates are delivered seamlessly inside each desktop app via `https://downloads.mytechface.com/<app>/`.

## Tag Naming Convention
- Stable release: `<app>-vX.Y.Z` (e.g., `radmin-v1.3.0`)
- Beta / pilot release: `<app>-vX.Y.Z-beta.N` (marked as prerelease)
