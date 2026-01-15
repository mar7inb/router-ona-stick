# Router on a stick
Router on a stick using Cisco Packet Tracer 


<img width="1037" height="434" alt="Screenshot 2026-01-15 at 9 48 50 AM" src="https://github.com/user-attachments/assets/87b916bb-49d5-4eba-9c79-f34635deac64" />


Designed and implemented a small enterprise network in Cisco Packet Tracer using VLAN segmentation and router-on-a-stick to enable controlled inter-VLAN communication. Configured department-based VLANs, 802.1Q trunking, router subinterfaces, centralized DHCP, NAT overload, and extended ACLs to enforce security policies between departments.

Troubleshot real-world networking issues including DHCP failures caused by incorrect VLAN port assignments, subinterface encapsulation errors, and NAT behavior in a single-router environment. Used IOS verification commands (show vlan brief, show interfaces trunk, show ip dhcp binding, show ip interface brief, show access-lists) to methodically isolate and resolve Layer 1–3 issues.

The project emphasizes practical network design, structured troubleshooting, and clear documentation aligned with CCNA-level enterprise networking tasks.

In real organizations, different departments must be logically separated for security and reliability, but they still need to communicate with shared services and the internet. VLANs provide isolation, but by themselves they prevent communication between departments.

This project solves that problem by implementing controlled inter-VLAN routing using router-on-a-stick. Each department is isolated at Layer 2 while still having secure, policy-based access to required resources through a centralized routing and security point. DHCP, NAT, and ACLs are handled in one place, reducing misconfiguration risk and improving manageability.

The result is a scalable, cost-effective network design commonly used in small offices and branch environments, and a clear demonstration of how to balance security, connectivity, and operational simplicity.



## Router 1 configs
<img width="689" height="598" alt="Screenshot 2026-01-15 at 9 43 39 AM" src="https://github.com/user-attachments/assets/7dae30a7-d593-4963-aa51-6a96dccbcdc5" />





## Switch Configs:
<img width="612" height="216" alt="Screenshot 2026-01-15 at 9 54 37 AM" src="https://github.com/user-attachments/assets/1f1c03ab-dae9-4fe5-a06d-9691f7697752" />
