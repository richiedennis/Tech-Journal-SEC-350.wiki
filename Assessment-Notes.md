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
1. fw01 has 3 interfaces:  LAN, WAN and DMZ
2. fw-mgmt has two interfaces:  LAN and MGMT
3. Traffic from Zone A → B gets its own firewall definition, Traffic from Zone B → A also gets its own independent firewall definition
4. Try an operation you wish to work, and monitor the firewall logs (/var/log/messages) to find out exactly which firewall needs to be adjusted.
* Proxies
1. Def: A server (computer system / application) that acts as an intermediary for requests from clients seeking resources from other servers. A client connects to the proxy server, requesting some service, such as a file, connection, web page, or other resource available from a different server and the proxy server evaluates the request as a way to simplify and control its complexity.
2. They could be divided into two categories:Network based: Forward proxy, Reverse proxy. Application based: Anonymizer: TOR, i2P, BurpSuite, etc
3. Distribute traffic load: Round robin, Least Connections, Least Bandwidth, Connection Source. Reverse proxy could also provide that solution
4. A transparent proxy (aka in-line proxy) is a server that sits between your computer and the Internet and redirects your requests and responses without modifying them.Traffic is redirected into a proxy at the network layer, without any client configuration being required. Ideal for situations where you can’t change client behavior
5. A proxy server that does modify your requests and responses is defined as a non-transparent proxy.
6. Squid: https://docs.google.com/document/d/1vz7HkTa0OetnZjSq04U3YapweHjuOQAFrd5Sg-shL8A/edit
* Enterprise DNS
* Enterprise PKI
* Understanding the files: ca cert, private keys, csr's, client certs
* AppLocker
* VPN
* Zeek
* Snort