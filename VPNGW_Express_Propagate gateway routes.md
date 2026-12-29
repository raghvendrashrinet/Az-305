


<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/31b198bc-ec8b-48f5-9107-358f144002ba" />

 1. Left side (Propagation = Yes): The Virtual Network Gateway advertises on-premises prefixes into the subnet's effective routes. If a learned route is more specific than your default route (or no UDR overrides it), spoke-to-on-prem traffic takes the direct shortcut, skipping inspection.  


 2. Right side (Propagation = No): Gateway-learned routes are blocked from populating the subnet's effective routing table. Your explicit User-Defined Route (UDR) (such as 0.0.0.0/0 or 10.10.0.0/16 → Firewall private IP) governs the path, keeping outbound and return traffic symmetric through the firewall.

**Symmetric routing and asymmetric routing**
describe whether a network flow takes the same path in both directions (request and reply) or different paths.
- Symmetric routing: Outbound traffic (Spoke VM → Firewall → VPN Gateway → On-Prem) and return traffic (On-Prem → VPN Gateway → Firewall → Spoke VM) traverse the exact same

- - Asymmetric routing: Outbound traffic takes one path (for example, through a firewall), while return traffic takes a shortcut (for example, directly over a BGP/gateway route), bypassing the firewall.
