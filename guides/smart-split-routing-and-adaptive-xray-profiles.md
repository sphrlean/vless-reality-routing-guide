# Smart Split Routing and Adaptive Xray Profiles

Routing every outbound socket through a remote exit node creates unnecessary operational friction during normal daily work. Domestic banking portals trigger anti-fraud checks when API calls arrive from an unfamiliar foreign ASN, local content delivery networks route media across extra round-trip hops, and automated marketplace logins demand repeated security challenges. As a result, users end up toggling their VPN tunnel on and off dozens of times a day, leaving devices exposed whenever someone forgets to reconnect.

Rule-based split routing inside Xray-core eliminates that constant manual switching. Instead of wrapping every packet blindly into one egress path, the client engine evaluates domain rules, IP prefixes, and protocol hints locally before deciding whether a flow exits through your native ISP connection or enters the encrypted outbound tunnel.

## Full-Tunnel Mode vs Rule-Based Split Routing

Full tunneling captures every TCP, UDP, and DNS packet at the virtual TUN interface and sends it through one remote gateway. That behavior makes complete sense on untrusted hotel, cafe, or airport Wi-Fi where shielding all traffic from the local access point matters more than domestic latency. On trusted residential fiber or daily cellular links, however, forcing domestic payments, regional cloud drives, and local SaaS apps across another country turns snappy connections sluggish.

Rule-based split routing separates traffic at the routing decision layer inside the client core:

- **Direct domestic outbound**: Banking systems, government portals, local streaming platforms, and LAN subnets bypass the proxy entirely and keep your native residential IP.
- **Proxied international outbound**: Blocked platforms, developer documentation, package registries, and international services travel through clean Reality or HTTP/2 paths.
- **Blocked telemetry rules**: Optional local blackhole rules drop known crash trackers or noisy background beacons before sockets leave the device.

Matching DNS logic to those outbound paths is equally important. If DNS queries for a domestic CDN resolve through a remote gateway while TCP connections go direct, authoritative nameservers return distant edge IPs and throughput drops sharply despite split rules. Conversely, resolving restricted domains through an unencrypted ISP nameserver leaks destination metadata and often returns poisoned answers before the proxy outbound even starts. Keeping local domains paired with direct DNS resolution while forwarding remote lookups down the encrypted outbound preserves low latency and clean edge selection, a mechanism explained step by step in the [smart split routing banking guide](https://tectylis.ru/blog/smart-split-routing-use-banking-apps-with-vpn-on).

## Designing Adaptive Profiles for Changing Networks

A single set of timeouts, dialers, and transport weights rarely performs evenly across both gigabit office Ethernet and congested mobile towers. Packaging distinct operational profiles inside one subscription lets users switch transport behavior in one tap rather than hand-editing routing JSON on a phone screen.

- **Auto profile**: Balances daily throughput by combining GeoIP and domain bypass rules with shortest-path European endpoints tuned for low idle overhead and steady 4K streaming.
- **LTE profile**: Tightens TCP keepalives, adjusts mux concurrency, and handles frequent radio handoffs between cell towers without leaving dead half-open sockets behind during commutes.
- **Global profile**: Suspends split exceptions temporarily so every non-LAN packet traverses the encrypted tunnel when working over hostile public Wi-Fi or shared coworking routers.
- **Reserve profile**: Shifts traffic away from raw TCP onto VLESS over gRPC inside HTTP/2 streams whenever mobile carriers inspect or reset long-lived TCP sockets.

## Preventing Routing Leaks Across Client Environments

Even well-structured Xray routing tables can behave inconsistently if operating system browsers override system DNS with built-in DNS-over-HTTPS endpoints or retain stale socket pools across network changes. Verifying browser DNS settings and confirming TUN interface priority ensures traffic follows your chosen profile cleanly after waking a laptop from sleep or switching from Wi-Fi to cellular.

Maintaining separate profile templates across Windows, macOS, Linux, iOS, and Android manually scales poorly. Pulling unified profile rules straight from a synchronized subscription keeps routing behavior identical on every machine, cuts down on manual troubleshooting when GeoIP lists evolve, and makes platform-specific verification steps straightforward across the [Tectylis setup documentation](https://tectylis.ru/guides) for fast deployment.