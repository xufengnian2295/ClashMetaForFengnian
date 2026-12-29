# Open-source reuse audit

Updated: 2026-12-29

## Upstream baseline

- Upstream: https://github.com/MetaCubeX/ClashMetaForAndroid
- Default branch: `main`
- License: GPL-3.0
- This project should track upstream rather than copy an old fork wholesale.

### Subscription usage and expiry: already implemented upstream

The current upstream source already carries subscription metadata from the Mihomo fetch layer into the Android profile model and profile card. We do **not** need to port the old C0dece parser/UI implementation.

Verified upstream files:
- `core/src/main/golang/native/config/fetch.go`
  - Reads `subscription-userinfo` and `profile-update-interval` from the same HTTP response used to fetch the profile.
  - Uses Mihomo's `provider.NewSubscriptionInfo` parser.
  - Reports `SubscriptionInfo` through the existing fetch-status channel.
  - Parses update interval with whitespace/error handling and a 15-minute minimum.
- `core/src/main/java/com/github/kr328/clash/core/model/FetchStatus.kt`
  - Carries nullable upload/download/total/expire/update-interval fields.
- `service/src/main/java/com/github/kr328/clash/service/ProfileProcessor.kt`
  - Persists subscription metadata on profile import and refresh.
- `service/src/main/java/com/github/kr328/clash/service/data/Imported.kt`
  - Stores upload/download/total/expire in the existing Room entity.
- `service/src/main/java/com/github/kr328/clash/service/model/Profile.kt`
  - Exposes upload/download/total/expire to the UI.
- `design/src/main/java/com/github/kr328/clash/design/adapter/ProfileAdapter.kt`
- `design/src/main/res/layout/adapter_profile.xml`
  - Displays used traffic / total, expiry date, and a usage progress bar on the profile card.

Important behavior:
- The metadata is obtained from the original profile fetch response; no extra subscription download is needed.
- Remaining quota should be displayed as `max(total - upload - download, 0)` if we add an explicit remaining-traffic label.
- Missing/zero values should remain unknown/hidden, not be formatted as a real expiry date or zero quota.
- The current UI already displays used traffic / total and expiry. The next practical improvement is to inspect the exact formatter semantics and decide whether an explicit remaining amount adds value, rather than duplicating existing information.

### C0dece fork: useful reference, not a code donor for this feature

- Repository: https://github.com/C0dece/ClashMetaForAndroid
- Its README advertises subscription-userinfo display, profile update interval, unchanged-config update suppression, and quick mode switching.
- Its current `ProfileProcessor.kt` makes a second HTTP request after fetching a profile, parses the header with unchecked `split("=")` indexing, and manually converts numeric values.
- Current upstream has since implemented a cleaner fetch-status path, so do not port the fork's old parser or its diverged ProfileProcessor.
- The fork remains useful as a source of ideas for unrelated UX changes, but compare each change against current upstream before reuse.

## DNS leak diagnostics

A DNS leak test is not equivalent to reading Android's configured DNS server. The test must issue controlled DNS queries through the active VPN path and compare observed resolvers with expected tunnel/provider behavior. It must disclose that public test services can observe the test query. The proposed network-path invariants, DNS test flow, provider/privacy policy, and acceptance tests are recorded in `docs/NETWORK_DIAGNOSTICS_DESIGN.md`. Android's `VpnService.protect(Socket)` explicitly sends protected sockets outside the VPN; such sockets must not be used for the primary tunnel egress/DNS result. Reference: https://developer.android.com/reference/android/net/VpnService

Candidate public test service to evaluate: https://www.dnsleaktest.com/ (website/service, not yet verified as an embeddable API). A Termux-oriented open-source tool exists at https://github.com/code3-dev/dnsleak-termux, but it is a command-line wrapper around another project and is not yet a suitable Android in-app component.

## Public egress IP and geolocation

Implement as a diagnostic request made through the active VPN network, not through an accidentally bypassing direct socket. Evaluate established IP lookup APIs and their terms, rate limits, privacy policy, and response stability before choosing a provider. Show IP, country/region, ASN/ISP, and lookup timestamp with source attribution.

## IP reputation

Optional. Do not label an IP simply "clean" or "dirty". If implemented, show provider-specific risk signals (abuse reports, proxy/VPN/datacenter classification, reputation score), source, timestamp, and uncertainty. Prefer a user-configurable provider/API key over silently sending user IPs to multiple third parties.

## Device count

A client cannot infer the number of devices using the same subscription from its own local connections. This requires a provider-side API or panel integration. Registered device slots and currently online devices are different metrics.

A public Xboard API reference lists user-authenticated endpoints including `/api/v1/user/stat/getOnline`, `/api/v1/user/getSubscribe`, and `/api/v1/user/getActiveSession`. This is a promising integration candidate, but the reference is a community-maintained document derived from an upstream issue, not a guarantee that a particular provider runs Xboard or exposes the same API/version. Before implementing, identify the user's panel and verify the exact response schema and auth flow. Do not treat login sessions as currently connected VPN devices without confirming semantics.

Reference: https://github.com/imrelax/Xboard-API-Documentation

## Build and delivery

The upstream README documents a Gradle build using Java, Android SDK, CMake, Go, initialized Git submodules, and a Gradle assemble task. The upstream CI currently uses Java 21, `gradle/actions/setup-gradle@v5`, and a pinned `actions/setup-go` revision configured to download MetaCubeX's Go 1.26 toolchain from `https://github.com/MetaCubeX/go/releases/download/build`. It initializes submodules, applies the upstream Go patches, updates the CA bundle, and builds the Alpha release variant. The project build script defines both `alpha` and `meta` flavors; this project targets `app:assembleMetaRelease`.

Our repository contains `.github/workflows/build-fengnian.yml`. It checks out this customization repository, clones the current upstream source and submodules, sets a separate application ID (`com.github.xufengnian2295.clash`), builds `app:assembleMetaRelease`, and uploads APK artifacts. This is an upstream-based build pipeline, not yet a source mirror or a customized app build. The workflow has been aligned more closely with upstream CI by adopting the pinned MetaCubeX Go distribution, Gradle setup action, and current Java setup action. The initial build runs (including `52503809253`) failed before creating a job record. Follow-up isolation tests established that the repository's Runner is available: a minimal workflow completed successfully, a 90-minute timeout configuration completed successfully, `actions/checkout@v4` completed successfully, and `actions/setup-java@v5` successfully installed Temurin Java 21. These successful tests show that runner allocation, the checkout action, and Java setup are not the cause. The original APK workflow and the rebuilt V2 workflow still fail with zero jobs, so the exact cause remains unresolved. The Gradle isolation test subsequently completed successfully: `gradle/actions/setup-gradle@v5` ran after checkout and Java setup. The next test exposed a problem with `android-actions/setup-android@v3`: its execution called `sdkmanager tools`, which failed with `Warning: Failed to find package 'tools'` and exit code 1. This is an Android SDK setup-action/package issue, not a runner-allocation failure. The corrected inspection completed successfully. The runner has `ANDROID_HOME=/usr/local/lib/android/sdk`, `cmdline-tools/latest/bin/sdkmanager`, `platform-tools/adb`, Build Tools, NDK, and Android platforms installed. The earlier `adb: command not found` was caused only by PATH not including `$ANDROID_HOME/platform-tools`; the binary itself is present. Both APK workflow definitions have had the failing `android-actions/setup-android@v3` step removed so they can use the preinstalled SDK. However, the actual APK workflows still terminate immediately with `failure` and zero jobs, even after that removal. An independent minimal build-scheduling probe workflow has been added; its run is currently queued. The zero-job cause is still unknown and must not be attributed to the Android SDK. Do not infer a Gradle failure or a GitHub Actions quota problem without that evidence. The default-branch copy of this workflow is older than the `fengnian-dev` copy; GitHub reports the workflow's canonical page on `main`, while the failing run records point to the development branch's workflow path. Keep the two files deliberately synchronized or document why they differ. Do not claim a successful APK until a later run produces an artifact and it is checked.

## Next engineering steps

1. Establish a reproducible upstream checkout/build path for this repository.
2. Confirm how the existing profile card formats traffic and expiry on the user's installed version.
3. Add a compact remaining-traffic display only if it improves on the existing used/total display.
4. Add GitHub Actions build workflow and verify an APK artifact.
5. Research DNS/IP diagnostics providers and panel APIs before selecting integrations.


## First customization patch: remaining subscription traffic

Added `patches/0001-show-remaining-subscription-traffic.patch` on `fengnian-dev`.

- Reuses the upstream `Profile` fields already populated from Mihomo's `subscription-userinfo` response: `upload`, `download`, and `total`.
- Adds a localized remaining-traffic line to the profile card: `max(0, total - upload - download)`.
- Hides the line when no valid subscription total is available.
- Does not add another network request, persist credentials, or infer subscription/device data.
- This is a source patch only. It has not yet been applied by a successful CI build or verified on a device.

The workflow now pins upstream revision `1ab81ff2d57b75358ce18c8eaa179afbbf6428fc` so future builds do not silently drift with upstream main.


## 2026-12-29 MetaCubeX Go 1.26 isolated test

- The isolated runner smoke workflow successfully executed `actions/setup-go` with the MetaCubeX custom download base URL.
- The downloaded toolchain was `go1.26.12 linux/amd64`; installation and caching both succeeded.
- The smoke job was marked failed only because its assertion compared the exact string `go1.26` against the patch release string `go1.26.12`. This was a test assertion defect, not a toolchain installation failure.
- Corrected the assertion to accept Go 1.26 patch releases in commit `2b24d1ca3fa83210e7511cd25b846bccdfb25492`. The corrected run has not yet completed.
- The formal APK workflows still fail before exposing any jobs in the Actions Jobs API. Their scheduling failure remains unresolved; the successful independent build-probe workflow shows runner allocation is available in the repository.

## 2026-12-29 default-branch workflow synchronization retest

- Synchronized `.github/workflows/build-fengnian.yml`, `build-fengnian-v2.yml`, and `runner-smoke.yml` from `fengnian-dev` to the default branch `main`, so the default branch no longer carries older divergent workflow definitions.
- Pushed a diagnostic comment-only change to `build-fengnian.yml` on `fengnian-dev` to retest scheduling after synchronization.
- The resulting formal build runs (including `52508740407` and `52508742257`) still completed with failure and returned zero jobs. Therefore, stale default-branch copies were a real maintenance defect but are not, by themselves, the explanation for the zero-job failure.
- Added `.github/workflows/build-scheduling-probe-v2.yml` with two minimal jobs and a 90-minute build-shaped job to isolate job-count/timeout behavior. Its run must be checked before drawing a conclusion.
- The corrected MetaCubeX Go 1.26 smoke run `52508231459` completed successfully.
- No APK artifact has been produced. Keep the remaining-traffic patch marked as unbuilt and unverified.

- Follow-up result: `build-scheduling-probe-v2` run `52508813726` completed successfully with both jobs (`runner-probe` and `build`) scheduled and passing. Its second job used the same `ubuntu-latest` runner and `timeout-minutes: 90`. Therefore, multiple jobs and the 90-minute timeout are not the cause. The unresolved difference is now narrowed to content/configuration unique to the formal workflow, not basic scheduling or job count.
