# CORE X — Multi-Site Enterprise Network & Security Design

A four-site enterprise network designed, configured and tested in an EVE-NG virtual lab as an end-of-term networking course project.

One design is repeated at every site: a redundant switched LAN behind a FortiGate firewall, OSPF routing end to end, IPsec tunnels between HQ and each branch, and an SSL-VPN portal for staff working outside the office. Security is built in layers — segmentation, policy control, encryption, content filtering and high availability.

The full walkthrough, with screenshots of the configurations and the test results, is in **[CORE_X_Final.pdf](CORE_X_Final.pdf)** (36 slides).

## Key slides

The full deck is the PDF above. These are the highlights, for a quick look without opening it:

**Topology: one design repeated at every site**

![Network topology](slides-topology.jpg)

**Routing: OSPF area 0 end to end**

![OSPF routing](slides-ospf-routing.jpg)

**Site-to-site IPsec VPN design**

![IPsec VPN design](slides-ipsec-vpn-design.jpg)

**SSL-VPN: secure access from anywhere**

![SSL-VPN](slides-ssl-vpn.jpg)

**Testing and conclusion**

![Testing and conclusion](slides-testing-conclusion.jpg)

## Topology

| Layer | Components |
| --- | --- |
| Sites | HQ + Branch 1, Branch 2, Branch 3 |
| ISP core | Three routers (R1, R2, R3) in a triangle |
| Per site | Access switches, two multilayer switches, one FortiGate firewall, one edge router |
| Between sites | IPsec VPN from HQ to each branch |
| Remote access | SSL-VPN portal on the HQ firewall |

## Addressing and VLANs

| Site | VLANs | Subnets |
| --- | --- | --- |
| HQ | 16, 17, 18 | 192.168.20.0/24, 192.168.2.0/24, 192.168.10.0/24 |
| Branch 1 | 30, 40 | 192.168.3.0/24, 192.168.4.0/24 |
| Branch 2 | 50, 60 | 192.168.5.0/24, 192.168.6.0/24 |
| Branch 3 | 70, 80 | 192.168.7.0/24, 192.168.8.0/24 |

## Switching and high availability

- **VLANs** keep departments apart, so a breach in one segment stays small. Access ports use PortFast; each access switch carries one VLAN.
- **Trunks**: 802.1Q uplinks from the access switches to both multilayer switches, with only the VLANs each link needs allowed.
- **EtherChannel** bundles the two links between the multilayer switch pair into one logical link that survives a cable failure.
- **HSRP** gives each VLAN one virtual gateway IP shared by the two multilayer switches (priority 110 vs 90, preempt enabled), and each switch is active for a different set of VLANs so the load is shared.
- **Spanning tree** is aligned with HSRP: the active gateway for a VLAN is also the STP root for it, so traffic takes one clean path and fails over cleanly.

## Routing

- **OSPF area 0** runs on the multilayer switches, the FortiGates, the edge routers and the ISP routers.
- Interfaces toward end hosts are **passive**, so no hellos are sent to client devices.
- The FortiGate originates the **default route**, so every switch learns the way out.
- The edge routers perform **NAT** toward the ISP.

## Security

**Firewall policies** at each site:

- `LAN-to-WAN` — outbound access with NAT, logging on all traffic and the web-filter profile attached.
- `Block-ICMP-Win7` — denies ping from a nominated test host.
- VPN policies — allow traffic between HQ and the branches without NAT.
- Implicit deny — everything else is dropped.

**Zones**: the two internal interfaces at HQ are grouped in a `HQ-LAN` zone so one policy set controls both.

**Content filtering**: a FortiGate URL filter blocks `*facebook.com` and returns a custom block page that names the CORE X security policy. The block is visible in the forward traffic log.

## VPN

**Site-to-site IPsec** — three tunnels from the HQ firewall to the branch firewalls (IKEv2, pre-shared key), all bound to the HQ WAN interface. Phase 2 selectors are 0.0.0.0/0 and routing decides what enters the tunnel.

**SSL-VPN** — a portal named `full-access` on the HQ firewall with tunnel mode and web mode, split tunneling, and an address pool (`SSLVPN_TUNNEL_ADDR1`). Staff outside the office reach internal resources without opening the network to everyone.

## Testing

| Test | Expected | Result |
| --- | --- | --- |
| Ping HQ → Branch 1 (192.168.3.11) | Replies over the VPN | Replies received |
| Ping HQ → Branch 2 (192.168.6.11) | Replies over the VPN | Replies, 0% loss on later runs |
| Tracert to 192.168.6.11 | Path through the HQ firewall and the tunnel | 5 hops |
| Ping 8.8.8.8 from the blocked Win7 host | Denied by policy | Request timed out |
| Ping 8.8.8.8 from the HQ firewall console | Internet reachable | 5 of 5 replies |
| Browse to facebook.com | Blocked with the CORE X block page | Block page shown |

## Known limitations and next steps

- The IPsec Phase 1 proposals currently use DES/SHA-1 with Diffie-Hellman group 5. Moving to AES, SHA-256 and a stronger DH group is the first hardening step, subject to device compatibility.
- EtherChannel is configured statically; LACP would negotiate the bundle and detect misconfigurations.
- Antivirus and intrusion-prevention profiles would add inspection on top of the URL filter.
- Role-based administrator accounts instead of a shared admin login.

## Repository contents

- `CORE_X_Final.pdf` — the 36-slide project presentation: design, configuration walkthrough, verification screenshots, tests and future work.
- `slides-*.jpg` — the five key slides as images, for quick viewing on any device.
- `README.md` — this overview.

The configuration excerpts shown in the presentation are representative examples of the device configurations, not the complete running configuration.

