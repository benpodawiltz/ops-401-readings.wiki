# The Pros & Cons fo Intrusion Detection Systems
> "A network intrusion detection system (NIDS) can be an integral part of an organization’s security, but they are just one aspect of many in a cohesive and safe system. They have many great applications, but there are also weaknesses that need to be considered. It is important to compare an NIDS against the alternatives, as well as to understand the best ways to implement them."

## What is an Intrusion Detection System?
1. Similar to fire alarms - identifies incidents and potential threats
2. When it detects something, it notifies system administrator
3. An IDS is a visibility tool that sits off to the side of the network and monitors traffic
4. Sensors can detect things that match up to a previously detected attack signature and report that activity to console
5. IDS can notify security personnel of:
    * infections
    * spyware
    * key loggers
    * accidental information leakage
    * security policy violations
    * unauthorizeded clients and servers
    * configuration errors

## Intrustion Detection Systems versus Intrusion Prevention Systems
1. IPS can also block potential threats
2. Monitor, log, and report activities
3. Capable of stopping threats without a system administrator
4. Can also block legitimate traffic if not correctly configured

## Network Intrusion Detection Systems versus Host Intrusion Detection Systems
1. NIDS and HIDS are complementary systems: network based (monitoring ethernet or wifi) and host based
2. Network-based sensors have quicker response and easier to implement
3. NIDS can exist on current infrastructure and monitor everything on a network segment
4. No software neede and manageed at the different hosts in the network and have lower cost of setup and ownership
5. NIDS can detect attacks and HIDS would miss because of real-time packet header reading
6. HIDS can pick up things NIDS will miss - unauthorized users making changes to the system files
7. HIDS monitors event and audit logs, comparing new entries to attack signatures
8. Resource heavy

## Pros of Network Intrustion Detection Systems
1. Tuned to specific content in network packets
    * Useful for exploitation attacks or compromised endpoint devices that are part of a botnet
2. Look at data in the contexr of the protocol
    * Protocol analysis - looks at tcp and udp payloads
3. Qualify and Quantify Attacks
    * Analyzes amount and types of attacks - can be used to change systems or implement new controls, identify bugs or network device config issues
4. Easier to keep up with Regulation
    * Greater visibility for auditing and IDS logs for requirements
5. Boost Efficiency
    * Detect network device/hosts, inspect data within packets and identify services or OS being run = save manual labor


## Cons of Network Intrusion Detection Systems
1. Not Prevent Incidents by Themselves
    * Does not block nor prevent merely detects
2. Experienced Engineer required for administration
    * Need right personnel and policy to administer new security protocols based on data collected
3. Do Not Process Encrypted Packets
    * IDS cannot see into encrypted packets, so they can be a vulnerability once passed into network!
4. IP Packets can still be faked
    * Network address can be spoofed making an attacker more difficult to detect and assess
5. False Positives are frequent
    * Can be more frequent than actual threats, can be configured to reduce number but engineers will staill have to spend time to respond
6. Susceptible to Protocol Based Attacks
    * NIDS analyzes protocols and can be crashed by analyzer bugs and invalid data
7. Signature Library needs  frequent updates
    * IDS only as good as signature library

Source: https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/