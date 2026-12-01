# Network security and response controls

V1–V3 | Scoped controls

**Result:** Verified a temporary Linux SSH block, preserved the tested management path, checked restricted sudo rights and observed pfSense inter-zone block decisions.

V1 host-side nftables exercises and V2 pfSense containment are separate tests on different historical topologies. The later OPT1 configuration is a snapshot, not proof of the earlier blocks. The CASE01 before/after connection check is documented in its case.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../evidence/evidence-index.csv)

## 01. V1 host-side response and retest

![M12](evidence/M12-nftables-block.png)

**M12.** nftables lists the timed blocked_v4 entry and SSH drop rule for the selected source.

![F02](evidence/F02-block-retest.png)

**F02.** Kali TCP/22 changes from reachable to timeout, while the tested Manager-to-Ubuntu management path remains reachable.

## 02. V1 least-privilege verification

![M11](evidence/M11-sudoers-recovery.png)

**M11.** visudo checks pass and sudo -l shows the specific permitted command for the lab account.

## 03. V2/V3 inter-zone policy and observed traffic

![S01](../investigations/CASE01-ssh/evidence/S01-firewall-ingestion.png)

**S01.** Wazuh 100210 records a blocked TEST-to-Manager flow; it verifies firewall ingestion, not the later SSH block.

![W06](../investigations/CASE02-windows/evidence/W06-rdp-block.png)

**W06.** pfSense OPT1 logs show the named RDP containment rule blocking the selected source and destination.

![W07](../investigations/CASE02-windows/evidence/W07-http-block.png)

**W07.** pfSense LAN logs show blocked outbound TCP SYNs to the selected HTTP receiver.

![F01](evidence/F01-interzone-policy.png)

**F01.** The pfSense RDP deny precedes the matching allow; W06 separately verifies a live block.

## Limitations

These are selected paths and account entitlements. No global isolation is claimed.
