# What is Threat Hunting and Why Is It so Important?
> Active and Proactive activity 

1. Search for IOCs in the internal system
2. IOCs
    * Servers
    * Network
    * Devices
    *  IIoT
    * BYOD
    * Network Hardware

3. Output of a threat hunt = a compromise assessment
    * Is our system safe? How can we make improvements to mitigate what we have found?

## The Purpose of Threat Hunting
> Existing security tools are based in two categories: Protection and Response
1. Threat Hunting ties both of this domains together
2. On average: 191 days to ID a breach and 66 days to contain it
3. Threat hunting is needed to detect breaches before the Response phase arrives post-breach
4. Many breaches occur through 3rd parties which Log Analysis will not catch despite its popularity as a detection tool
5. Log Analysis leads to catching the breach 2.5% of the time in 2019


### AI HUNTER
1. Score based systems for 24 hours of data, 12 times a day
2. Score based on unexpected protocols, beacons, etc
3. CONCEPT - Generate alerts for detection tools
4. Set a threat threshold
5. The more data is accumulated, the higher the score. Benefits over traditional alarms which only go off once over threshold. 
6. AI Hunter will continue to accumulate data increasing the score, thereby moving the threshold for alert triggering.
6. Dashboards with Unique Identifiers
    * visualization
    * size analysis
        * social media analysis
    * session-side analysis
    * Ip address - deep dive tool
        * summary of communication with all devices in 24 hours
    * DNS - Most popular C2 channel
        * DNS always open
        * Subdomain counting to identify false C2 over DNS
        * Show how DNS info being used
        * Identify suspicious DNS traffic
        

Source(s): https://www.activecountermeasures.com/what-is-threat-hunting-and-why-is-it-so-important-video-blog/
            https://www.activecountermeasures.com/
