# Filza External V1000

Updated iOS application project for managing and applying the supported patch catalog.

## Current release

- App version: **5.0.12**
- Build: **24**
- Minimum deployment target: **iOS 16.0**
- Bundle identifier: `com.apple.mobile.MobileHouseArrest`
- Xcode project: `TOMMY-EXTERNAL-20k7-master/ThreeOneOSFive.xcodeproj`
- Scheme: `FILZA EXTERNAL V1000`

## PatchHub endpoints

- API base: `https://ip4.proxysystem.org:8444/`
- Storage base: `https://ip4.proxysystem.org:8444/manus-storage/`

## Included updates

- Remote app color theme, delivered over Server-Sent Events (SSE), including animated patch-card outlines and particles.
- Patch catalog updates and ordering support, while preserving patch-name capitalization.
- Updated Skin tab icons with larger previews and improved interaction.
- Optimized animated UI while retaining the existing animations.
- Protected local patch caching and integrity checks for downloaded content.

Theme updates depend on network connectivity and an active connection to the configured service; delivery is near real time, not guaranteed to be instantaneous.

## Build and distribution

The repository includes the GitHub Actions workflow used to build the iOS app. The workflow produces an **unsigned IPA**; signing and provisioning must be completed separately before installation on a device.

The app's current interface language is Brazilian Portuguese. This repository documents the project in English for review and handoff.
