# Handwriters — iOS cloud build (GitHub Actions)

Builds the Capacitor iOS app on a GitHub-hosted Mac runner, produces a signed .ipa. No Mac required.

- Bundle ID: app.handwriters (confirmed by Kokely Dec 8, 2026 — "it's ok for apple")
- App name: Handwriters, version 1.0.0, build 1, iPhone + iPad
- Trigger: MANUAL ONLY (Actions tab -> "Build Handwriters iOS" -> Run workflow)
- TestFlight upload: OFF by default; tick upload_to_testflight when running if wanted

## GitHub Secrets needed (4)
- APPLE_TEAM_ID — 32Z87X4H36 (already known)
- ASC_API_KEY_ID — App Store Connect API key ID
- ASC_API_ISSUER_ID — 588abe31-5a91-402b-8b1a-960e3eb19584 (already known)
- ASC_API_KEY_P8_BASE64 — base64 of the .p8 file for that API key. The RealtyRenew Cloud Build key's .p8 was lost Dec 7 — create a FRESH API key in App Store Connect for Handwriters, download the .p8 immediately, base64 it, add as this secret. Do NOT reuse a lost .p8.

## Repo
- Suggested: https://github.com/marcjunior77/handwriters-ios (public, like realtyrenew-ios)
- Push all files in this folder, including .github/workflows/ios-build.yml (note: the fine-grained token used for RealtyRenew lacked Workflow scope, so the workflow file may need adding via GitHub web UI).

## After the build
- Download the .ipa artifact, upload to TestFlight (or tick upload_to_testflight), then App Store Connect listing: subtitle/keywords/promotional text not yet written, screenshots, privacy policy URL (published Handwriters policy), App Privacy (no data collected), age rating, free.
