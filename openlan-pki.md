---
icon: certificate
---

# OpenLAN Compliant and the OpenLAN PKI

**OpenLAN Compliant means vendor portability.** An OpenLAN Compliant device works with any OpenLAN cloud, not only its vendor's. Operators can mix hardware from different vendors and change their cloud without replacing devices.

## What makes a device OpenLAN Compliant

1. **OpenLAN PKI:** the device carries a birth certificate that chains to the OpenLAN Root CA. It is added in the factory and proves who the device is for its whole life.
2. **uCentral:** the device is managed over uCentral, the open management interface used by OpenWiFi, OpenLAN Switching and OpenLAN Gateway.

With both, any OpenLAN cloud can find the device, trust it and manage it.

## How the OpenLAN PKI works

* **Root CA:** the OpenLAN community owns the Root CA. Its certificate policy is approved by the members. An accredited certificate authority runs it for OpenLAN.
* **Birth certificate:** added once in the factory. It is the device's identity.
* **Device certificates:** renewed automatically over EST (PKI 2.0). Supported since OpenWiFi 4.1 and OpenLAN Switching 4.1.1.
* **Cloud Discovery:** on first boot the device finds its operator's cloud through the OpenLAN Cloud Discovery Service, or through DHCP and DNS options.

## Who it is for

* **Operators and service providers:** choose hardware and cloud separately, and switch either one later.
* **Hardware makers (OEMs and ODMs):** build once and sell to every OpenLAN operator.
* **Cloud and software companies:** manage any OpenLAN Compliant device the same way.

## Get started

The OpenLAN PKI and Cloud Discovery are for WBA members. Manufacturers set up their certificate account, add birth certificates in the factory and register devices in Cloud Discovery. Email [openlan@wballiance.com](mailto:openlan@wballiance.com) to start.

{% include ".gitbook/includes/join-wba.md" %}
