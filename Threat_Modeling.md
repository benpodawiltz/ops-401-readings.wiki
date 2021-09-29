#  Threat Modeling
> "Threat modeling works to identify, communicate, and understand threats and mitigations within the context of protecting something of value."

1. A structured representation of information that affects the security of an application
    * software
    * applications
    * systems
    * networks
    * distributed systems
    * IoT devices
    * business processes

2. Threat model can include:
    * description of the subject to be modeled
    * assumptions that can be checked/challenged 
    * potential threats
    * mitagation actions
    * validate the model and threats and verification of success of mitigation

3. "Threat modeling manifesto" created to improve security and privacy during development of threat modeling

## Threat Modeling Across the Lifecycle
1. Best applied through the lifecycle of a product
2. High level threat model defined early in concept or planning phase
3. Mapped to new attack vectors as lifecylce is created
4. Its natural process
5. Update a threat model after:
    * a new feature is released
    * security incident occurs
    * architecture is changed

## Threat Modeling: Four Question Framework
1. What are we working on?
2. What can go wrong?
3. What are we foing to do about it?
4. Did we do a good job?

_No right way to evaluate and looking at all possible combinations can be a waste of time and effort_

1. Access Scope - Small or sprint or long-term?
2. Identify what can go wrong - brainstorming, STRIDE, Kill Chains, Attack Trees
3. Identify countermeasures/manage risk - Make a plan for mitigation
4. Assess - are your countermeasures good enough? Reassess

## Structured Threat Modeling Process
> Identify, Quantify and Address security risks
1. Decompose the application
2. Determine and Rank Threats
3. Determine Countermeasures and mitigation

## Benefits
1. Provides clear direction to assess security threats
2. Creates an assurance argument - defend a few high-level claims and justifies with subclaims or evidence

Source: 

# STRIDE
S -spoofing

T -tampering

R -repudiation

I -information disclosure

D -denial of service

E -elevation of privilege

## Spoofing
1. spoofing - when someone claims to be a person or system they are not
2. Connected devices are dependent upon trust of identity of other devices
3. Three comon authentication methods required to spoof a request:
 * single key - a single, static key used in API requests
 * access token - one access token for authorization request - usually limited windows of engagement
 * signatures - signature based authentication uses encryption, which requires private keys. To spoof a signature, an attacher would need access to sender's private key

 ## Tampering
 1. Prevent and discover tampering in networked systems
 2. Trust established between networks so you can trust data retrived outside of your own network
 3. Firewalls and partitioned storage can aide to ensure data is not overwritten
 4. Log files and notifications can be used to detect tampered data
 4. Data tampering can include:
    * altered data to spoof access
    * artificially elevated privileges
    * cover tracks of vulnerabilities
    * overwriting log files

## Repudiation
1. Implement auditing to catch and trace security threats
2. Repudiation threats focus on your auditing and tracing to sever connection to evidence of security threat
3. Non-repudiation mechanisms should be built in to ensure data source and data itself can be trusted
4. Spoof and data tampering can be used to deny wrong doing

## Information Disclosure
1. Data exposure can be done on accident or maliciously
2. Passwords, payment details, and PII have a high cost and added consequences
3. Attack vectors: buggy code, buffer overflows, servers, laptops, or external drives

## Denial of Service
1. DOS makes a system unreachable by exploiting resources so they can't be used for legitmate purposes
2. Storage and processing may also be areas of DOS attacks

## Elevation of Privilege
1. Authorization - a sophisticated EOP can be used to implement other elements of the STRIDE framework for an attacker
2. Potentially the most threatening as it can be used for non-repudiation and information disclosure
3. EOP can lead to the biggest consequences in this framework

Source: ockam.io/learn/blog/inBenTit