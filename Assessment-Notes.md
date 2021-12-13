* Logging
1. If done correctly, logging can enable the security principle of accountability.  Compliance, Investigations, Operations & Maintenance
2. Important to collect only those logs you have a need for as opposed to debug logging for everything (*.* in a syslog sense).
3. Some logging vendors charge by volume
4. Log Management Tasks: Log reduction scheme, Log Normalization
5. Quiz 2: https://champlain.instructure.com/courses/1706786/quizzes/5934521?module_item_id=83127211
* Network segmentation
1. Flat network - Easy to maintain (CYBER Network is an example)Pros: All hosts and services can talk to one another, Workstation to Workstation, Server to Server, SSH anywhere. Cons: Difficult to monitor and secure, Attacks can easily traverse network, Attacks aren’t visible if they don’t traverse a network appliance (router, firewall, IDS), Rate and speed of infection and compromise is high
2. Isolate Management from LAN/Production - Traffic that violates this policy becomes very visible & becomes an exception, rather than noise in non-segmented network
3. Methods: Physical separate management network, Option 1: Dual homing managed hosts, Option 2: Route management traffic from MGMT->PROD through a firewall. VLANS, Proprietary, Windows Server and Network Isolation (IPSec based)
* Network Firewalls

* VYOS specifics on zones, firewalls, and rules
* VYOS logging/troubleshooting
* Proxies
* including general squid configuration
* Enterprise DNS
* Enterprise PKI
* Understanding the files: ca cert, private keys, csr's, client certs
* AppLocker
* VPN
* Zeek
* Snort