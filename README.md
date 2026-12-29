# Clash Meta for Fengnian

A personal Android client customization project based on [MetaCubeX/ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) and the Mihomo core.

## Goals

- Show subscription traffic usage, remaining quota, and expiry date.
- Show registered/connected device count when the provider exposes a supported API.
- Provide useful DNS leak diagnostics and public egress IP / geolocation.
- Optionally show IP reputation signals, with clear data-source attribution.
- Build reproducible Android APKs with GitHub Actions.

## Development approach

Reuse and adapt mature open-source implementations where possible. Do not reimplement existing functionality without first checking upstream code, forks, libraries, and provider APIs.

The upstream Android application is licensed under GPL-3.0. This project must preserve applicable copyright notices, license texts, and source-offer obligations for distributed binaries and modifications.

## Current baseline

- Upstream: MetaCubeX/ClashMetaForAndroid
- Upstream default branch: main
- Reference implementation: C0dece/ClashMetaForAndroid (subscription metadata UI/processing changes; audit before porting)
- This repository initially tracks project-specific work and integration notes.

## Status

Initial repository bootstrap. No custom APK has been built or released yet.
