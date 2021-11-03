# What is a Sniffing Attack and How can you defend it?
> Covert invesitgation in order to find confidential information
1. Tapping or routing the traffic to a target to be captured, analyzed and monitored.
2. Used to analyze network usage, troubleshooting network issues, monitoring the session for development and testing.

## Define a Sniffing Attack
1. Akin to a wiretap
2. Applications, hardware devices at both the network and host level can be used for sniffing.
3. Any network packet having plain text can be intercepted by an attacker
4. Data can include:
    * passwords
    * secret codes
    * banking details
    * any valuable data
5. Motives
    * username and passwords
    * stealing bank data/transaction
    * spying on email and chat messages
    * identity theft

## Types of Sniffing
1. Passive - occurs at the hub (snort and port mirroring)
    * old school
    * Hubs replaced by switches and where sniffing takes place
2. Active - uses a CAM table that has MAC addresses of destinations
    * table tells switch where network packets go
    * active sniffing floods the switch with bogus requests to fill CAM tables
    * Once full, traffic goes to all ports
    * attacker can then sniff traffic from switch
3. Forms of Attack:
    * MAC flooding - CAM table is overflowed and sniffing can occur
    * DNS cache poisoning - altering the DNS cache records to redirect requests to malicious websites where attacker can capture the traffic
    * Evil Twin attack - malicious software to change the DNS of the victim. An (evil twin) second DNS will respond tot he requests then used to sniff and reroute traffic
    * MAC Spoofing - attacker gathers MAC addresses that are connected to the switch. SNiffing device is set with same MAC address to so that it captures original machine traffic
    
## How to identify a Sniffer
1. Anti-sniffer software
2. Sniffers can be software, hardware device plug-ins, at a DNS level, or other network Nodes
3. Difficult to detect sniffers
4. Protocols vulnerable to sniffing attacks:
    * HTTP - layer 7 - transmits data in plain text and can easily use MiTM attack to capture traffic
    * TELNET - client-server protocol for virtual terminal. Does not encrypt traffic by default (ssh used as alternative)
    * FTP - FTP uses plain text for authentication and can be sniffed for password and username data
    * POP - used by mail clients to download emails from mail server and is plain text
    * SNMP - simple network management protocol - used for communication on a network using messages and community strings for performing client authentication.  Transmitted in clear text

## Top Sniffing Tools
1. Wireshark - open source packet capturer and analyzer
    * windows, linux, and GUI
2. dSniff - network analysis and password sniffing for a variety of protocols
3. Microsoft network monitor - capturing and analyzing data on a network and used for troubleshooting
4. Debookee - paid tool - intercept and analyze the traffic from devices in that subnet
    * network analysis
    * WiFi monitoring module
    * SSL/TLS decryption module

## Defense against Sniffing Attacks
1. Use trusted Networks
    * airport, coffee shop, etc are vulnerable to sniffing and MiTM attacks
2. Encrpt
    * All traffic that leaves your system
    * Data can still be collected but encryption ensures an additional measure against data disclosure 
3. Network scanning and monitoring
    * scans for intrustion attempts or rogue devices
    * device hygiene
    * Bandwidth monitoring

Source: https://greycampus.com/blog/information-security/what-is-a-sniffing-attack-and-how-can-you-defend-it