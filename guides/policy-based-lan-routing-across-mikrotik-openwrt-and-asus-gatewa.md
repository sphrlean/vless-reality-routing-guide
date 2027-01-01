# Policy-Based LAN Routing Across MikroTik, OpenWrt, and Asus Gateways

Running Xray-core directly on a home gateway solves access for closed devices such as Smart TVs, Apple TV boxes, and gaming consoles that cannot install modern proxy apps natively. While Keenetic setups using Xkeen and Entware cover one popular ecosystem, many technical households run OpenWrt, Asus Merlin, MikroTik RouterOS, or ISP-supplied TP-Link routers where native flash budgets and packet pipelines require different architectural choices.

Evaluating how policy-based LAN routing scales across these gateway platforms prevents double-NAT headaches, flash wear, and sluggish household Wi-Fi.

## Comparing Native Router Execution vs Dedicated LAN Sidecars

Installing Xray-core or sing-box directly on a router works smoothly only when the gateway has adequate ARMv7 or ARM64 CPU headroom, clean Entware or opkg package support, and external USB storage for GeoIP databases. On OpenWrt and Asus routers running Merlin firmware, transparent TPROXY or TUN forwarding captures LAN sockets efficiently once local DNS and firewall zones are separated.

By contrast, locked stock firmware on many consumer TP-Link units or compact MikroTik routers without container capacity cannot execute VLESS Reality with XTLS-RPRX-Vision natively at high throughput. Trying to force legacy protocol bridges onto slow router CPUs caps streaming speeds well below ISP fiber limits.

In those topologies, keeping the primary router purely for WAN NAT and Wi-Fi while placing a compact OpenWrt gateway or single-board Linux sidecar on the LAN as a selective default gateway for specific devices yields higher throughput and far cleaner maintenance:

- **Asus Merlin with USB Entware**: Strong option when an existing dual-core or quad-core Asus router already serves the apartment and supports external flash storage for rule lists.
- **OpenWrt x86 or ARM64 main gateway**: Ideal for fiber connections above three hundred megabits per second where hardware crypto and clean nftables TPROXY rules keep latency flat.
- **MikroTik RouterOS policy routing to a LAN gateway**: Keeps rock-solid MikroTik firewalling and queueing intact while steering selected VLANs or static DHCP leases toward a dedicated Xray LAN appliance.
- **Stock TP-Link paired with client apps**: When replacing hardware is unnecessary, running native apps on Smart TV sticks or laptops avoids router flash limits completely.

Hardware sizing nuances and Smart TV client setups are compared directly in the [Smart TV and router setup guide](https://tectylis.ru/blog/vpn-for-smart-tv-android-tv-keenetic-routers).

## Preventing Double NAT and Asymmetric Routing on Home Subnets

The most common mistake when deploying a MikroTik policy route or secondary Linux gateway is asymmetric routing across the same LAN broadcast domain. If a Smart TV sends outbound SYN packets through the Xray sidecar yet receives local ISP return traffic or sends replies straight back through the main router without consistent masquerading or policy tables, TCP connections stall mysteriously right after initial handshakes.

Keeping routing deterministic on multi-router LANs requires three safeguards:

- **Isolate guest and media devices by DHCP tag or subnet**: Route television boxes and streaming sticks via explicit policy rules while leaving NAS appliances, local printers, and smart home hubs on direct switching paths.
- **Align LAN DNS resolution with the gateway path**: Point devices behind the policy route to the gateway DNS resolver so domestic banking domains, local streaming catalogs, and home servers never take unnecessary detours through remote European relays.
- **Select nearby low-jitter exit hubs**: High-bitrate 4K streams on large screens expose transit jitter immediately; benchmarking round-trip stability across nearby European edges in the [Tectylis edge locations directory](https://tectylis.ru/nodes) ensures smooth playback during evening hours.

## Keeping Domestic Services Fast Across Every Household Screen

Putting a gateway in front of shared living-room devices only succeeds long-term if everyday domestic apps keep working without manual intervention. Splitting regional banks, Gosuslugi, local marketplaces, and domestic video portals straight onto the WAN interface ensures smartphones, laptops, and televisions connected to the same Wi-Fi never hit anti-fraud verification prompts.

The exact domain and GeoIP bypass principles used on desktop clients carry over identically to gateway rule tables, as detailed in the [smart split routing banking guide](https://tectylis.ru/blog/smart-split-routing-use-banking-apps-with-vpn-on). Whether deploying directly on Asus or OpenWrt hardware or pairing a MikroTik policy table with a compact LAN appliance, one clean gateway setup covers multiple household screens reliably under a single unified subscription described on [Tectylis](https://tectylis.ru).