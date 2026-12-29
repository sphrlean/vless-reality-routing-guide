# Production Checklist for Hybrid MTProto and Xray Deployments

Not every machine or network scenario needs a kernel-level virtual interface running twenty-four hours a day. In practice, combining lightweight process-scoped Telegram MTProto Fake-TLS relays with full-device Xray subscriptions produces cleaner battery profiles, fewer OS permission conflicts, and faster fallback options across restrictive corporate, campus, and cellular networks.

Running through a repeatable production checklist ensures both layers complement each other cleanly instead of fighting over local sockets or confusing everyday users.

## Layer Separation: When MTProto Replaces Full Tunnels

- **Reserve MTProto for messaging-only constraints**: When local Wi-Fi or corporate guest routers throttle only Telegram media, channels, and voice calls while leaving browsers and work APIs open, enabling a Fake-TLS relay directly inside Telegram solves messaging drops in two clicks.
- **Skip virtual VPN drivers on restricted guest hardware**: Because MTProto operates entirely inside the messenger process, it requires zero admin privileges, zero OS VPN extension prompts, and leaves system DNS untouched.
- **Maintain native IP identity for domestic apps**: Banking tools, corporate intranet portals, and regional transit apps automatically keep your real local IP whenever MTProto carries only Telegram sockets.
- **Verify Fake-TLS decoy behavior before sharing**: Healthy MTProto endpoints pair a verified secret with a genuine public TLS domain so unauthenticated port probes receive authentic web certificates instead of exposed relay errors.

## Full Xray Subscription Hygiene Across Workstations

- **Deploy full TUN routing where browsers and CLI tools need coverage**: Once packet shaping extends to video CDNs, package registries, Git over SSH, or desktop software, step up to an Xray subscription with Smart Split Routing enabled.
- **Verify UTC time synchronization on every endpoint**: Both Fake-TLS MTProto secrets and VLESS Reality handshakes enforce strict timestamp bounds. Confirm automatic NTP synchronization on laptops and phones before chasing phantom network faults.
- **Pair primary Reality with Reserve HTTP/2 gRPC transport**: Keep one unified subscription containing both primary low-overhead Reality nodes and an HTTP/2-wrapped Reserve profile so travelers switch transports in one tap without touching raw configs.
- **Eliminate stacked proxy configurations**: Never leave browser VPN extensions, legacy OpenVPN profiles, or overlapping system HTTP proxy variables enabled alongside an active Xray TUN adapter.

## Onboarding, Slot Accounting, and Rapid Verification

- **Keep single-slot accounting clean**: Assign dedicated HWID slots strictly to machines needing full-device tunnels or home gateway routing, while letting casual messaging-only phones use standalone MTProto links without consuming subscription slots.
- **Schedule regular subscription refreshes**: Configure six-to-twelve-hour auto-update intervals inside your desktop and mobile clients so clean SNI targets and edge node updates roll out automatically without manual intervention.
- **Audit local DNS overrides alongside routing rules**: Browser Secure DNS settings or stale mobile private DNS profiles can bypass client split routing quietly; keep OS defaults aligned so local services stay fast and remote domains stay protected.
- **Keep fresh test relays bookmarked**: Having updated MTProto links ready from the [MTProto Fake-TLS relay directory](https://tectylis.ru/blog/mtproto-proxy-telegram-free-fast-connection-list) or fetching working access directly through [@tectylis_bot](https://t.me/tectylis_bot) gives teams an instant backup whenever an unfamiliar travel network locks down standard ports.
- **Document recovery edge cases clearly**: Common questions covering HWID slot resets after OS reinstalls, router gateway sharing rules, and subscription sync limits are consolidated in the [Tectylis technical FAQ](https://tectylis.ru/faq), keeping onboarding self-service and predictable across cross-platform setups.

## Fast Rollback When Field Networks Change

When a remote user hits unexpected filtering on hotel Wi-Fi or an unfamiliar cellular tower, troubleshooting takes under sixty seconds when the hybrid stack is staged properly: confirm MTProto messaging health first so communication stays open, toggle the Xray client from Auto onto Reserve HTTP/2 gRPC transport, and trigger one manual subscription refresh if the workstation has been offline for weeks. Keeping both layers clean, non-overlapping, regularly refreshed, and documented removes guesswork under real travel constraints and prevents prolonged support downtime.