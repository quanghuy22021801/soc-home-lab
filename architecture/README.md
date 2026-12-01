# Lab architecture and data flow

V2/V3 | Historical topology

**Result:** Established a routed TEST/SOC lab, with pfSense as the gateway and Wazuh as the central alerting layer.

Historical V2/V3 addresses: Wazuh .10, Ubuntu .20 and Windows .30 in 10.10.10.0/24; Kali 10.10.20.40 in TEST. Endpoint agents and pfSense log forwarding feed Wazuh. The Python collector reads Indexer alerts via SSH tunnel; analyst review remains separate from model output. A secondary NAT NIC can create an alternate path, so not every flow is assumed to traverse pfSense.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../evidence/evidence-index.csv)

![Logical V2/V3 data flow](data-flow.svg)

## 01. Verify the network interfaces

![G01](evidence/G01-pfsense-interfaces.png)

**G01.** pfSense assigns separate TEST and SOC interfaces; this establishes the routed lab topology.

![G02](evidence/G02-kali-route.png)

**G02.** The route to Ubuntu .20 uses the TEST gateway .20.1, confirming the intended path.

## Limitations

V1 used an earlier shared network. The V2/V3 route and interface captures do not establish every return path.
