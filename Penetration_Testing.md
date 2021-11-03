# What is Penetration testing?
> A simulated cyber attack against your computer system to check for exploit of vulnerabilities
1. Web application security - pen testing is commonly used to augment web application firewall (WAF)
2. Can include any number of breach
    * APIs
    * frontend/backend servers
3. Can fine tune your WAF security policies and patch detected vulnerabilities

## Stages of Pentesting
1. Planning and Resonnaissance
    * Define scope and goals fo the test including systems and methods
    * Host/Network discovery or intelligence gathering
2. Scanning
    * static analysis - inspect application code
    * dynamic analysis - inspect application code in running state
3. Gaining Access
    * web application attacks to target vulnerabilities
        * XSS, SQL injection, backdoors
    * exploit vulnerabilites to understand scale of impact
4. Maintain access
    * goal to achieve persistent state for in-depth access
    * APT opportunities
5. Analysis
    * Compiled into a report
        * specific vulnerabilities
        * Sensitive data
        * amount of time pen tester went undetected

__DATA is analyzed by security professionals to help configure WAF settings and application security solutions__

## Pentesting Methods
1. External Testing - tests target assests of a company(web app, company website, email and domain names servers) - gain access and extract data
2. Internal Testing - simulate an attack from malicious insider (rogue employee or phishing attack)
3. Blind Testing - pentester only given the name of enterprise for a real-time application assault
4. Double-blind testing - security personnel have no prior knowledge of the simulated attack, mimics real world scenario
5. Targeted Testing - pentester and security personnel work together as hacker give real-time feedback to events

## Penetration Testing and web application firewalls
1. Exclusive but mutually beneficial security measures
2. WAF data such as logs used in an attack
3. WAF admins can benefit from pen testing data to configure more secure policies and firewalls
4. Pentesting satisfies some compliance requirements
    * PCI DDS
    * SOC 2


Source: https://wwww.impreva.com/learn/application-security/penetration-testing/


# Video: Watching hackers break into the US power grid
1. Electric company hired red hat team to test security grid for 50,000 customers
2. Social engineering, application pentesting, military background, network pentesting
3. Pentesting steps
    * Reconnaissance
    * Social engineering - dressed as electrician to collect information as a visitor
    * Break in attempt after social engineering attempt failed
    * Used a plug bot - physical device for persistent connection to office servers
    * deployed a drone with sensor for power substation reconnaissance
    * exploited limited camera angles and covered thier infrared body heat
    * set up device to gain access to internal network
    * RFID reader to clone access cards during social engineered student tour
    * setup listeners using usb devices for remote access and command and control

__Red Team was hired to find vulnerabilities for the power company__

**darknet diaries has several far better, and more professional, examples of security penetration testing including physical security**
