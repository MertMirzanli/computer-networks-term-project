# Computer Networks Term Project

DHCP networks in **Cisco Packet Tracer** and **GNS3**, plus a **Smart Home/Office (IoT)** network.

| Part | Tool | File |
|---|---|---|
| DHCP + VLAN + two routers (static routes) | Packet Tracer 9.0 | `PacketTracer_DHCP_VLAN_IoT.pkt` |
| Smart Home IoT (Home Gateway, IoT Server, 4 smart devices, 4 rules) | Packet Tracer 9.0 | same `.pkt` file |
| DHCP with a Cisco c3725 router and VPCS hosts | GNS3 2.2 | `GNS3_DHCP/GNS3_DHCP.gns3` |
| Report | Word | `Rapor.docx` |

## Topology (Packet Tracer)

![Packet Tracer topology](ekran-goruntuleri/1-topoloji.jpg)

| Network | Subnet | Gateway | Addressing |
|---|---|---|---|
| VLAN 10 – STAFF | 192.168.10.0/24 | 192.168.10.1 (R1 G0/0.10) | DHCP – R1 |
| VLAN 20 – GUEST | 192.168.20.0/24 | 192.168.20.1 (R1 G0/0.20) | DHCP – R1 |
| R1 – R2 link | 10.0.0.0/30 | – | static |
| Office B + IoT server | 192.168.30.0/24 | 192.168.30.1 (R2 G0/0) | DHCP – R2, server 192.168.30.2 |
| Smart-home WAN | 192.168.40.0/24 | 192.168.40.1 (R2 G0/2) | DHCP – R2 |
| Smart-home Wi-Fi | 192.168.25.0/24 | Home Gateway | DHCP + NAT |
| GNS3 LAN 1 / LAN 2 | 192.168.50.0/24, 192.168.60.0/24 | GNS-R1 f0/0, f0/1 | DHCP – GNS-R1 |

IoT rules (on the IoT server, `http://192.168.30.2`): motion → light on / off, door open → webcam on / off.

## GNS3

![GNS3 topology](ekran-goruntuleri/5-gns3-topoloji.jpg)

The Cisco IOS image (`c3725-adventerprisek9-mz.124-15.T14.image`) is **not included**. It is licensed Cisco software, so you need your own copy. Import `cisco-3725.gns3a` from the GNS3 marketplace, then open the project.

## Repository layout

- `configs/` – IOS configurations for every device (copy-paste into the CLI)
- `ekran-goruntuleri/` – screenshots used in the report
- `KURULUM-REHBERI.md` – step-by-step build and presentation guide (Turkish)
