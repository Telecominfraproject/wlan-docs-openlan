---
icon: hand-wave
cover: .gitbook/assets/wba-openlan-cover.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: hero
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
---

# Welcome to OpenLAN

Open-source Wi-Fi, switching and gateway software that runs on any vendor's hardware.

{% hint style="info" %}
**OpenLAN is now part of the Wireless Broadband Alliance (WBA).** From January 1, 2027 OpenLAN runs as a WBA Working Group. [Read the announcement](news/openlan-joins-wba.md) · [What changes](news/moving-to-wba.md) · [Apply by December 11](https://wballiance.com/online-application/)
{% endhint %}

## OpenLAN Certified: vendor portability

Anyone using OpenLAN **must** support two things:

* The **OpenLAN PKI Root CA**: every device carries a birth certificate from it, added in the factory.
* **uCentral**: the open management interface used by every OpenLAN project.

A device that supports both is OpenLAN Certified. It works with any OpenLAN cloud, so operators mix vendors and change their cloud without replacing devices. [How it works](openlan-pki.md)

## OpenLAN in numbers

| 500k+ | 50+ | 100+ | 2-3x |
| --- | --- | --- | --- |
| OpenWiFi access points deployed worldwide | Companies building on OpenLAN | Interoperable hardware SKUs | Annual growth in deployments |

## Three projects, one open network

Enterprise networks have long tied hardware, software and cloud to one vendor. OpenLAN separates them. Operators pick each part, and every part speaks the same open interfaces.

<figure><img src=".gitbook/assets/openlan-diagram.png" alt="OpenLAN: OpenWiFi, OpenLAN Switching and OpenLAN Gateway"><figcaption></figcaption></figure>

{% content-ref url="getting-started/openwifi-owf.md" %}
[openwifi-owf.md](getting-started/openwifi-owf.md)
{% endcontent-ref %}

{% content-ref url="getting-started/open-lan-switching-ols.md" %}
[open-lan-switching-ols.md](getting-started/open-lan-switching-ols.md)
{% endcontent-ref %}

{% content-ref url="getting-started/openlan-gateway-olg.md" %}
[openlan-gateway-olg.md](getting-started/openlan-gateway-olg.md)
{% endcontent-ref %}

## Latest releases

OpenWiFi 5.1.1, OpenWiFi 4.2.9 and OpenLAN Switching 5.0. See [Releases](releases/README.md).

{% include ".gitbook/includes/join-wba.md" %}
