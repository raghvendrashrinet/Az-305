

```
On-Premises
               +------------------------+
               |  Site A       Site B   |
               | (ER circuit) (VPN only)|
               +-----+------------+-----+
                     |            |
         ExpressRoute|            | IPsec VPN
                     v            v
+--------------------------------------------------------+
| Azure VNet (e.g., 10.200.0.0/16)                       |
|                                                        |
|  +--------------------------------------------------+  |
|  | GatewaySubnet (/27 or larger, e.g., 10.200.255/24) |  |
|  |   +------------------+   +-------------------+   |  |
|  |   | ExpressRoute GW  |   | VPN GW (RouteBased|   |  |
|  |   | (Standard/HP/UP) |   |  ASN 65515, noBsc)|   |  |
|  |   +---------+--------+   +---------+---------+   |  |
|  +-------------|--------------------|-------------+  |
|                |                    |                  |
|                +---------+----------+                  |
|                          |                             |
|                          v                             |
|               +--------------------+                   |
|               | App Subnet         |                   |
|               | (10.200.1.0/24)    |                   |
|               +--------------------+                   |
+--------------------------------------------------------+
```

Key Rules to Coexist
- Subnet: Use one GatewaySubnet sized /27 or shorter (like /26 or /25); if an existing gateway is on /28 or smaller, you must delete and recreate the gateway (causing downtime)

- VPN Gateway: Must be RouteBased, not Basic SKU, and keep BGP ASN at 65515 (reset the gateway if changed)

- ExpressRoute Gateway: Use Standard, HighPerformance, or UltraPerformance

- Routing: Azure uses longest prefix match, prefers ExpressRoute on ties, and needs higher on-prem LOCAL_PREF on ExpressRoute to avoid asymmetric routing

- Transit: ExpressRoute-to-VPN transit requires Azure Route Server with VPN ASN 65515
