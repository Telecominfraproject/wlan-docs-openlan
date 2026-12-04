---
icon: wifi
---

# OpenWiFi 5.x

## 5.2 (release candidate)

_RC2, November 2026_

5.2 is in test. Features will be listed when it is released.

**New hardware in the release candidate:** Edgecore EAP115a, Netgear WAX610, SonicFi RAP7110W, RAP7220C and RAP736C.

## 5.1.1

_November 2026_

* Wi-Fi 7 Multi-PSK clients keep their VLAN when they roam between bands.
* Crash logs are kept on Edgecore EAP102 and EAP105.
* Wi-Fi driver fixes.

[Download and source (v5.1.1)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v5.1.1)

## 5.1

_August 2026_

**New hardware:** CIG WF-197, Emplus WAP7636M, Indio UM-325BE.

[Download and source (v5.1.0)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v5.1.0)

## 5.0

_May 2026_

**New hardware:** CIG WF-672B (Wi-Fi 7 with 5G), Edgecore EAP115.

**Removed:** Edgecore OAP101-6E and OAP101e-6E. They are still built on OpenWiFi 4.2.x.

[Download and source (v5.0.0)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v5.0.0)

## What's new in 5.0 and 5.1

5.0 and 5.1 were tested together.

* OpenWrt 25.12 with Linux kernel 6.6 and 6.12.
* Wi-Fi 7 (802.11be) on Qualcomm and MediaTek access points, with the newer Qualcomm Wi-Fi 7 driver.
* Wi-Fi HaLow on Edgecore EAP115 (USB-C) and EAP112 (client mode).
* Captive portal fixes, including the walled garden on VLANs.
* RADIUS accounting fixes and a configurable 802.1X re-authentication period.
* Certificates (PKI 2.0) are kept across upgrades, downgrades and factory resets.
* Anti-rollback and automatic recovery on SonicFi access points.
* Controller connection LEDs on Edgecore access points.

{% hint style="info" %}
Full release notes, test reports and lab results are for WBA members. [Become a member](https://wballiance.com/join-us/type-of-membership/).
{% endhint %}

{% include "../.gitbook/includes/join-wba.md" %}
