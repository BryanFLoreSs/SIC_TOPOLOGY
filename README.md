# SIC Enterprise Campus Network Topology

An interactive San Isidro College (SIC) enterprise campus network visualization and supporting project documentation for the Advanced Networking course.

**Author:** Bryan C. Flores  
**Instructor:** Ruben Alce, MAED ICT

## Overview

The project models a production-style three-tier campus network with 148 logical devices and 194 links. It includes VLAN and subnet allocation, routing and WAN connectivity, Layer 2 redundancy, HSRP, DHCP, wireless services, NAT/PAT, and ACL documentation.

Key features shown in the topology:

- 43 VLANs
- 148 logical devices
- 7 buildings plus WAN and ISP infrastructure
- OSPF Area 0 with 30 established neighbors
- Rapid-PVST+ spanning tree
- HSRP distribution pairs
- 17 DHCP pools
- NAT/PAT and WAN security ACLs
- Centralized DNS, AAA, ticketing, CCTV, and wireless services

## Files

- [`index.html`](./index.html) — interactive campus topology visualization
- [`sic_activity_instructions.html`](./sic_activity_instructions.html) — detailed project documentation and verification guide
- [`BryanTOPOLOGY.pka`](./BryanTOPOLOGY.pka) — Cisco Packet Tracer activity file
- [`BryanTOPOLOGY.bak`](./BryanTOPOLOGY.bak) — Packet Tracer backup file
- [`SIC_arialView.jpeg`](./SIC_arialView.jpeg) — aerial campus reference image

## Viewing the Topology

Open [`index.html`](./index.html) directly in a modern web browser.

You can also serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
