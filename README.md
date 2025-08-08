Task 4 – Setup and Use a Firewall (Windows)
-------------------------------------------
Objective
---------
Configure and test basic firewall rules to allow or block traffic using **Windows Defender Firewall with Advanced Security.

Steps Performed
---------------
1. Before Adding Rule
- Opened Windows Defender Firewall with Advanced Security via:

- Navigated to Inbound Rules and took a screenshot of existing rules before adding any changes.
- before_rule.png

2. Adding Telnet Block Rule
- Clicked New Rule → Port → Next.
- Selected:
- TCP
- Specific local ports: 23
- port_23.png

3. Rule Added
- Selected "Block the connection", applied to "All profiles", and named the rule "Block Telnet".
- Rule appeared in Inbound Rules list.
- Screenshot 3: screenshots/3_rule_added.png

4. Testing the Block
- Enabled **Telnet Client** from **Windows Features**.
- Opened Command Prompt and ran:
- cmd
- telnet localhost 23
