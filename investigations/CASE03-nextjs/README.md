# CASE03 | Next.js authorization investigation

V2.1 | 7–8 November 2026; V3 historical recovery

**Result:** Observed a controlled authorization bypass with synthetic records; validated three Wazuh signals; retested proxy mitigation and the historical framework patch with legitimate access preserved.

The protected test route normally denies unauthorized requests. The observed 200 returns synthetic data only. The later Ubuntu detection tests differ from the original Kali request; direct pre/post-patch and authorized requests verify distinct acceptance conditions.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../../evidence/evidence-index.csv)

## 01. 7 November | Baseline and observed impact

![N01](evidence/N01-baseline-403.png)

**N01.** The protected route returns HTTP 403 before the controlled authorization test.

![N02](evidence/N02-controlled-200.png)

**N02.** HTTP 200 returns synthetic lab records during the controlled bypass test.

![N07](evidence/N07-nginx-request-correlation.png)

**N07.** Matching request identifiers and response status link Nginx records to the original requests; authorized access returns 200.

![N08](evidence/N08-firewall-pass.png)

**N08.** pfSense logs an allowed test flow to the application port; the firewall record supplies network context.

## 02. 8 November | Separate live detection controls

![N09](evidence/N09-control-matrix.png)

**N09.** The separate control matrix records 403 for normal/unknown/attempt and 200 for bypass.

![N03](evidence/N03-application-alerts.png)

**N03.** Wazuh 100410, 100411 and 100412 match the three tiered controls with HTTP status 403, 403 and 200.

## 03. 8 November | Proxy mitigation and pre-patch direct check

![N04](evidence/N04-proxy-mitigation.png)

**N04.** The proxy mitigation returns 403 for the controlled request, establishing the scoped mitigation result.

![N10](evidence/N10-direct-prepatch.png)

**N10.** The direct pre-patch application request returns 200; this separates framework behavior from proxy protection.

## 04. 8 November | Patch and regression

![N11](evidence/N11-patched-version.png)

**N11.** The running Next.js version is verified as 15.2.4 after the historical patch.

![N05](evidence/N05-patch-and-recovery.png)

**N05.** The patched direct unauthorized request returns 403; the authorized request returns 200.

## 05. V3 | Historical evidence recovery

![N06](evidence/N06-historical-recovery.png)

**N06.** Three historical Manager alerts are recovered; this is an export of existing records, not a new live test.

## Limitations

Header presence and HTTP 2xx are not standalone exploit proof. The Ubuntu detection controls differ from the original Kali request; the later Manager export is historical. Synthetic data only.
