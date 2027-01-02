# Configuring Xray Routing for Local NAS, Home Assistant, and LAN Subnets

Turning on system-wide TUN mode should never break access to a Synology NAS, local Proxmox hypervisor, Home Assistant dashboard, or network printer sitting two meters away on the same Wi-Fi router. Yet misconfigured default tunnel tables routinely hijack private subnet lookups or send local IPv4 ranges into an encrypted exit node thousands of kilometers away, making SMB shares vanish the moment a workstation connects.

Explicitly isolating RFC 1918 subnets, multicast discovery traffic, and internal DNS suffixes inside client routing rules keeps homelab and office infrastructure instantaneous while external sessions stay protected.

## Why TUN Adapters Hijack Private LAN Traffic

Full-tunnel desktop and mobile clients install a virtual interface with a lower routing metric than Ethernet or Wi-Fi. Without explicit local exclusions placed at the top of the routing order, two failures occur immediately:

- **Private CIDR capture**: Traffic headed to 192.168.0.0/16, 10.0.0.0/8, or 172.16.0.0/12 enters the TUN device and reaches a remote exit server, which drops non-routable private addresses.
- **Internal hostname lookup loops**: Queries for .local, .lan, or .home.arpa devices get sent to encrypted public DNS resolvers instead of the router gateway, breaking AirPrint, Chromecast, and local web panels.

How client-side split rules separate local applications from external destinations is documented in the [smart split routing playbook](https://tectylis.ru/blog/smart-split-routing-use-banking-apps-with-vpn-on).

## Essential Direct-Route Rules for Homelab & Office Networks

Keep LAN services fast and reachable across Windows, macOS, Linux, and mobile clients by verifying that private CIDRs and local service domains always evaluate before catch-all proxy rules:

- **Bypass standard private ranges cleanly**: Include geoip:private plus explicit IPv4 and IPv6 link-local blocks (127.0.0.0/8, 169.254.0.0/16, fe80::/10, fc00::/7) mapped directly to the direct outbound.
- **Preserve mDNS and local suffixes**: Route .local, .internal, .lan, and Tailscale/WireGuard overlay domains (100.64.0.0/10) directly to the local router or local DNS daemon rather than remote DoH servers.
- **Exempt local broadcast and discovery ports**: Ensure SSDP (239.255.255.250), mDNS (224.0.0.251), and Wake-on-LAN magic packets bypass TUN encapsulation so smart speakers and NAS discovery continue working seamlessly.
- **Bind desktop apps intentionally**: When running backup daemons, media servers, or Docker registries locally, inspect adapter metrics following the [Windows setup guide](https://tectylis.ru/guides/windows) and [macOS setup guide](https://tectylis.ru/guides/macos).

## Avoiding Overlap Between Office VPNs and Personal Xray Clients

Remote engineers frequently maintain both a personal Xray Reality client and an office network using 10.x.x.x or 172.16.x.x internal subnets. When traveling on hotel Wi-Fi or tethered LTE, ensure your Xray client keeps private IP blocks direct rather than wrapping them inside a secondary proxy interface, and verify that remote peer DNS resolvers do not shadow your internal .corp domain.

If a specific client still stalls on LAN shares after adding private CIDR rules, compare how Happ VPN, Hiddify Next, and v2RayTun handle local bypass precedence in the [Xray client comparison](https://tectylis.ru/blog/hiddify-next-v2raytun-streisand-happ-xray-core-comparison), or review device troubleshooting notes inside the [Tectylis technical FAQ](https://tectylis.ru/faq). Pre-configured subscription profiles managed through [@tectylis_bot](https://t.me/tectylis_bot) keep private IPv4 and domestic direct exceptions active out of the box so homelab NAS mounts and smart-home controls stay responsive while external routes switch regions cleanly.