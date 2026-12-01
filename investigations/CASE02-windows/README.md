# CASE02 | Windows incident investigation

V2.1 | 3–6 November 2026

**Result:** Observed synthetic archive receipt, live-validated Wazuh 100313 and 100311, verified scoped RDP/HTTP blocks and specific registry/account/file cleanup.

A controlled RDP session used a standard lab account and a benign diagnostic script. The original activity, the later live detector controls and the response are distinct windows. Sysmon Event 1 and Event 3 support process/network analysis; the receiver archive supports scoped receipt. TimeCreated and UtcTime must be read from each record rather than forcing the Windows/Kali displays into an identical clock.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../../evidence/evidence-index.csv)

## 01. 3 November | File ingress and execution

![W02](evidence/W02-network-connection.png)

**W02.** Sysmon Event 3 identifies the earlier curl connection to Kali; it predates the later archive upload.

![W11](evidence/W11-script-hash-and-marker.png)

**W11.** The terminal confirms a 405-byte script download, recorded SHA-256 and benign execution marker.

![W01](evidence/W01-process-chain.png)

**W01.** Sysmon Event 1 links PowerShell to diagnostic.cmd under the lab user with Medium integrity.

## 02. 3–4 November | Repeated execution and data staging

![W12](evidence/W12-execution-markers.png)

**W12.** Two execution.log timestamps establish repeated script execution; W08 separately verifies the Run value.

![W13](evidence/W13-archive-process.png)

**W13.** Sysmon records heartbeat and archive creation at 03:31:23 and 03:45:41 UTC, respectively.

![W14](evidence/W14-upload-process.png)

**W14.** The curl process command at 03:47:28 UTC identifies the attempted archive upload; W03 is receiver-side evidence.

![W03](evidence/W03-receiver-artifact.png)

**W03.** The receiver stores a ZIP with two synthetic documents and prints its SHA-256.

## 03. 5 November | Upload detector validation

![W04](evidence/W04-rule-100313.png)

**W04.** Rule 100313 level 8 matches the 5 November controlled upload command to loopback, not a successful transfer.

## 04. 6 November | Discovery detector validation

![W10](evidence/W10-raw-parent-field.png)

**W10.** The archived Event 1 exposes parentCommandLine, the decoded field required for rule 100311.

![W05](evidence/W05-rule-100311.png)

**W05.** Three live rule 100311 level 7 alerts match discovery processes with the AppData script parent.

## 05. 6 November | Network containment

![W06](evidence/W06-rdp-block.png)

**W06.** pfSense OPT1 logs show the named RDP containment rule blocking the selected source and destination.

![W07](evidence/W07-http-block.png)

**W07.** pfSense LAN logs show blocked outbound TCP SYNs to the selected HTTP receiver.

## 06. 6 November | Registry, evidence and account cleanup

![W08](evidence/W08-registry-removal.png)

**W08.** The named Run value is exported, removed and absent on the repeat query.

![W15](evidence/W15-preserve-before-cleanup.png)

**W15.** Endpoint files and the prior registry export are copied before removal of the original lab directory.

![W09](evidence/W09-account-disabled.png)

**W09.** Enabled=False and True/True/False path checks verify scoped account disablement and cleanup.

## Limitations

The loopback detector is not successful upload; receiver checksum alone does not establish end-to-end identity. No matching Event 13 or proof of Run-key-triggered repeat execution. No full isolation, session termination or post-cleanup logon regression.
