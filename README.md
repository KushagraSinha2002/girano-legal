# girano-legal

Public GitHub Pages site for **Girano** App Store Connect:

- Privacy Policy → `privacy.html`
- Support → `support.html`

The main app repo ([KushagraSinha2002/Girano](https://github.com/KushagraSinha2002/Girano)) is **private**, so GitHub Pages cannot be enabled there without GitHub Pro. This small **public** repo hosts only the legal/support HTML.

## Enable Pages

1. Ensure this repo is **Public**.
2. GitHub → **Settings** → **Pages**.
3. **Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **`main`**
   - Folder: **`/` (root)**
4. Save and wait ~1 minute.

## ASC URLs

| ASC field | URL |
| --- | --- |
| Privacy Policy URL | https://kushagrasinha2002.github.io/girano-legal/privacy.html |
| Support URL | https://kushagrasinha2002.github.io/girano-legal/support.html |

## Contact placeholder

Both HTML files use `support@girano.app` with a `TODO: Kushagra` comment. Replace with a real inbox before App Store submit (edit `privacy.html` and `support.html`).

## Product facts (keep ASC aligned)

- App: Girano · bundle `app.girano.Girano`
- v1 store cut: iPhone only (no CarPlay)
- Precise Location + Motion only during user-started recording
- Always location = continue a user-started drive when locked (not always-on tracking)
- On-device SwiftData; no account / IAP / analytics SDKs in the audited cut
- No sale of personal data; no advertising tracking
