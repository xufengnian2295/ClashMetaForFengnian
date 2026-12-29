# Network diagnostics design

Updated: 2026-12-29

## Goals

Provide an honest, privacy-conscious diagnostics page for the active Clash/Mihomo tunnel:

1. Public egress IPv4/IPv6.
2. Approximate country/region and ASN/ISP, with data-source and lookup time.
3. DNS resolver observations made by controlled test queries.
4. A clear distinction between tunnel health, observed resolver identity, and provider-side device counts.

No diagnostic request may include the subscription URL, subscription token, profile YAML, proxy credentials, or controller secret.

## Network-path invariant

A diagnostic is meaningful only if its network path is explicit.

- **Tunnel-path request:** the HTTP/DNS request must be routed by the active Mihomo proxy/VPN path. This is the default for public egress IP and DNS leak checks.
- **Direct-path request:** allowed only as an explicitly labelled comparison/control test. It must not silently become the primary result.
- If the app cannot prove which path was used, show "path unknown" and do not claim the result represents the VPN exit.

Android's `VpnService.protect(Socket)` deliberately exempts a socket from the VPN. It is intended for the VPN transport's own upstream connection, not for user-facing tunnel diagnostics. Do not use a protected/direct socket for the primary IP or DNS test. Android documents this behavior in the VpnService API: https://developer.android.com/reference/android/net/VpnService

## Public IP and ASN/ISP

### Request flow

1. Issue a small HTTPS request through the existing Mihomo proxy-aware networking path.
2. Use a minimal IP echo endpoint for the address, or a single metadata endpoint that returns address + ASN + coarse location.
3. Parse IPv4 and IPv6 independently where available.
4. Show the lookup provider, timestamp, and whether the request used the active proxy path.
5. Cache briefly (for example 5 minutes) to avoid repeated third-party requests; provide manual refresh.

### Provider policy

- Prefer a provider with a documented stable API, clear retention policy, and a free/basic tier suitable for personal use.
- IPinfo documents Lite as free with country-level location and ASN fields; richer ISP/geolocation and privacy flags are tier-dependent. Do not imply the free tier includes detailed city, carrier, or VPN reputation. Reference: https://ipinfo.io/developers/ipinfo-api
- Do not send the user's IP to several reputation providers by default.
- No API key should be embedded in a public repository. If a provider requires a key, make it an optional user-supplied setting and store it using Android secure storage.
- IP reputation is a separate opt-in feature. Display provider-specific flags and timestamp, never a binary "safe/unsafe" verdict.

## DNS leak test

A configured DNS address in Android settings is not proof of the resolver used by requests sent through the tunnel.

### Proposed test

1. Generate a random, single-use test label under a domain operated by a DNS test service, or use a documented resolver-observation API.
2. Resolve it using the same DNS path that normal proxied domain requests use.
3. Read the resolver observation returned by the test service.
4. Repeat with a small bounded number of labels to avoid noisy repeated traffic.
5. Compare observed resolver IP/ASN/country with the expected VPN/provider DNS behavior, if the user configured an expectation.
6. Present observations and caveats; never label a resolver as a leak merely because its operator differs from the VPN exit ASN.

### Important distinction

- A DNS query routed through a public recursive resolver can be intentional.
- A DNS request sent directly to the local ISP resolver when the tunnel is expected to carry DNS may indicate a leak.
- A DNS-over-HTTPS or DNS-over-TLS resolver may hide the ISP resolver from the test service; this is not automatically a leak.
- The app must not run a test by querying the system default resolver outside the proxy path and then report it as the tunnel's DNS behavior.

### Privacy

A public DNS test service can observe the random test hostname, resolver IP, and query time. Explain this before running the test. Do not send visited domains, subscription data, or user identifiers.

## Implementation boundary

Prefer reusing the app's existing proxy-aware HTTP client / Mihomo controller integration rather than creating a new Android VPN service. A second VpnService would conflict with the active VPN and is not an acceptable architecture.

Before coding, inspect the exact upstream networking abstractions and determine how to force a request through the active proxy without bypassing the tunnel. Keep diagnostic code isolated behind a small repository/service interface so providers can be swapped.

## Acceptance tests

- With VPN disconnected, the page clearly reports that tunnel-path testing is unavailable.
- With VPN connected, the reported egress IP matches a request made through the active proxy path.
- A direct control request, if present, is separately labelled and never substituted for the tunnel result.
- IPv4-only, IPv6-only, dual-stack, and IPv6-unavailable networks are handled.
- DNS test distinguishes observed recursive resolver from local interface DNS configuration.
- Failed endpoints, timeouts, malformed JSON, and rate limits produce an unavailable state, not a guessed result.
- Network calls never contain subscription tokens, profile contents, or credentials.
- Each result includes provider and timestamp.

## Implementation status (2026-12-30)

An initial app-native implementation has been added in customization patch
0002-network-diagnostics-and-expiry-reminders.patch:

- A separate "网络诊断" entry is appended to the bottom of the existing main-page list.
- The diagnostics activity requests https://ipinfo.io/json for public IP, country/region, ASN and network organization.
- DNS testing uses the documented dnsleak.dev API: request single-use names, resolve them through Android's resolver while the app's VpnService is active, then fetch the observed resolver report.
- The activity refuses to start unless Clash is running and the app is configured for VpnService mode.
- Subscription expiry reminders are checked on MainActivity startup for 7, 3 and 1 days remaining. The per-profile/per-threshold "今日不再提醒" choice is stored by local calendar date.

This is a first implementation, not yet accepted as release-ready. The patch must pass the APK build, then be installed and tested on a real Android device. In particular, verify that app-process DNS lookups are observed through the active VPN path on the user's Android version, and verify the ASN/ISP fields returned by the chosen IP metadata service. If either path cannot be confirmed, label it as unknown rather than silently reporting a direct-path result.

## Remaining work

- Add a result timestamp and explicit VPN-path indicator to the diagnostics page.
- Improve IPv4/IPv6 handling and retry behavior for DNS test rate limits / temporary 503 responses.
- Confirm that groups[].members parsing matches live API payloads.
- Validate reminder timing against real subscription expiry values and timezone changes.
- Device count remains blocked on a documented provider API. Do not infer online devices from local tunnel connections or subscription limits.
