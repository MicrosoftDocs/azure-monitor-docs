---
ms.topic: include
ms.date: 12/02/2026
---

* DCEs and Azure Monitor Private Link aren't supported. Devices must reach the public Azure Monitor control and ingestion endpoints directly or through a proxy.

* A DCR associated with the monitored object applies to all eligible Windows client devices in the Microsoft Entra tenant. **Granular targeting isn't supported**; you can't target individual devices or device groups.

* The client installer is designed for desktops and workstations that are always connected. You can install the agent on laptops, but it isn't optimized for battery consumption, intermittent networks, or hibernation.

* Azure Monitor Metrics is not supported as a destination for Windows client devices.
