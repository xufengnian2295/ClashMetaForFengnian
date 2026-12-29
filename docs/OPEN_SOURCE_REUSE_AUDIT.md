# Open-source reuse audit

Updated: 2026-12-29

## 1. Subscription traffic and expiry

### Existing protocol
Clash-compatible subscription servers commonly return the HTTP response header:

`subscription-userinfo: upload=<bytes>; download=<bytes>; total=<bytes>; expire=<unix-seconds>`

Remaining quota is `max(total - upload - download, 0)`. Expiry is a Unix timestamp in seconds; zero/missing values must be treated as unknown/unlimited rather than a real date.

### Candidate implementation
- Repository: https://github.com/C0dece/ClashMetaForAndroid
- Relevant files:
  - `service/src/main/java/com/github/kr328/clash/service/ProfileProcessor.kt`
  - `service/src/main/java/com/github/kr328/clash/service/ProfileReceiver.kt`
  - `design/src/main/java/com/github/kr328/clash/design/MainDesign.kt`
  - `design/src/main/res/layout/design_main.xml`
- The fork parses subscription-userinfo and persists upload/download/total/expire metadata; it also uses `profile-update-interval`.
- It is GPL-3.0 like upstream, but it is substantially diverged (compare reported 16 commits ahead / 50 behind). Do not merge wholesale. Port the smallest coherent changes after comparing against the current upstream source.
- Parser hardening needed before reuse: trim keys, tolerate field order/whitespace/missing fields, avoid unchecked array indexing, handle malformed/overflow values, distinguish unknown from zero, and avoid a second unbounded subscription download solely to read headers.

## 2. DNS leak diagnostics

No mature, clearly reusable Android-native module has yet been verified. A DNS leak test is not equivalent to reading Android's configured DNS server. The test must issue controlled DNS queries through the active VPN path and compare observed resolvers with expected tunnel/provider behavior. It must disclose that public test services can observe the test query.

Candidate public test service to evaluate: https://www.dnsleaktest.com/ (website/service, not yet verified as an embeddable API).

## 3. Public egress IP and geolocation

Implement as a diagnostic request made through the active VPN network, not through an accidentally bypassing direct socket. Evaluate established IP lookup APIs and their terms, rate limits, privacy policy, and response stability before choosing a provider. Show IP, country/region, ASN/ISP, and lookup timestamp with source attribution.

## 4. IP reputation

Optional. Do not label an IP simply "clean" or "dirty". If implemented, show provider-specific risk signals (abuse reports, proxy/VPN/datacenter classification, reputation score), source, timestamp, and uncertainty. Prefer a user-configurable provider/API key over silently sending user IPs to multiple third parties.

## 5. Device count

A client cannot infer the number of devices using the same subscription from its own local connections. This requires a provider-side API or panel integration. Registered device slots and currently online devices are different metrics. Research provider panels (e.g. Xboard and other common panels) and only add adapters for documented APIs.

## Next engineering steps

1. Fetch current upstream source and establish a reproducible build.
2. Compare the C0dece changes against upstream and port subscription metadata parsing/display minimally.
3. Add parser unit tests and UI formatting tests.
4. Add GitHub Actions build workflow and verify an APK artifact.
5. Research DNS/IP diagnostics providers and panel APIs before selecting integrations.
