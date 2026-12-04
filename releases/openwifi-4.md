---
icon: wifi
---

# OpenWiFi 4.x

OpenWiFi 4.2.x is the maintenance line. 4.2.1 to 4.2.9 add fixes only, no new hardware.

## 4.2.9

_November 2026_

* Edgecore EAP112 moves to Linux kernel 6.6.
* Images for Edgecore OAP101-6E and OAP101e-6E are built again.

[Download and source (v4.2.9)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.9)

## 4.2.8

_October 2026_

* Wi-Fi HaLow mesh works again.
* LED fixes on Edgecore EAP111 and Emplus WAP588M.
* Wi-Fi 6 and Wi-Fi 7 driver stability fixes.

[Download and source (v4.2.8)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.8)

## 4.2.7

_August 2026_

* Multi-PSK clients keep their VLAN when they roam between bands.
* Fewer client disconnects after roaming on dual-radio access points.
* Certificates are kept after a firmware bank switch on Udaya A6-ID2.

[Download and source (v4.2.7)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.7)

## 4.2.6

_July 2026_

* Linux kernel 6.6 on CyberTAN RAP63xC-211G and RAP630W-211G.
* Per-radio health check with self-healing.
* Multi-PSK clients get the correct VLAN.

[Download and source (v4.2.6)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.6)

## 4.2.5

_June 2026_

* Wi-Fi HaLow radio display fixes.
* Transmit power fixes on Edgecore EAP102 and EAP105.
* More reliable channel switching.

[Download and source (v4.2.5)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.5)

## 4.2.4

_April 2026_

* WPA3 mixed-mode connection fix.
* The access point keeps its last working cloud settings if discovery data is invalid.

[Download and source (v4.2.4)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.4)

## 4.2.3

_March 2026_

* Security fix: insecure controller mode is no longer on by default.
* Controller hostname check fixed.
* Client isolation improvements.

[Download and source (v4.2.3)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.3)

## 4.2.2

_March 2026_

* Client statistics now include the BSSID and SSID.
* Fix for clients using dynamic VLAN with Multi-PSK.
* Better 2.4 GHz transmit power on Edgecore EAP104.

[Download and source (v4.2.2)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.2)

## 4.2.1

_February 2026_

* Wi-Fi 7 settings apply without a full radio restart.
* 6 GHz fixes.
* Birth certificates are kept safe across both boot banks.

[Download and source (v4.2.1)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.1)

## 4.2

_December 2025_

* Cloud discovery through DNS.
* MediaTek access points move to Linux kernel 6.6.
* Stronger Wi-Fi HaLow transmit power.
* RADIUS-assigned bandwidth limits are applied correctly.

**New hardware:** Asterfusion AP7330, Indio UM-310AX v1 and UM-345AX, Zyxel NWA210BE.

[Download and source (v4.2.0)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.2.0)

## 4.1.1

_October 2025_

* Cloud discovery through DHCP options 138 and 224.
* VLAN fixes during fast roaming.
* Crash logs are saved on more models.

**New hardware:** Indio UM-325AX v2, UM-335AX, UM-525AXM and UM-525AXP, Zyxel NWA50BE.

[Download and source (v4.1.1)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.1.1)

## 4.1

_September 2025_

* PKI 2.0: automatic certificate enrollment and renewal with cloud discovery.
* Radio resource management picks channels by channel use, with self-healing.
* Wi-Fi HaLow mesh on Edgecore EAP112.
* WPA3 with GCMP-256 on 6 GHz.
* Crash logs are kept across reboots.

**New hardware:** CIG WF-672, Emplus WAP380C, WAP385C, WAP386 v2, WAP581, WAP588M and WAP7635, SonicFi RAP630E, RAP750E-H and RAP750E-S, Zyxel NWA130BE.

[Download and source (v4.1.0)](https://github.com/Telecominfraproject/wlan-ap/releases/tag/v4.1.0)

{% hint style="info" %}
Full release notes, test reports and lab results are for WBA members. [Become a member](https://wballiance.com/join-us/type-of-membership/).
{% endhint %}

{% include "../.gitbook/includes/join-wba.md" %}
