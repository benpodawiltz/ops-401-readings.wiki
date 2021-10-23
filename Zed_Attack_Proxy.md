# ZAP

## Security Testing Basics
> "Software security testing is the process of assessing and testing a system to discover security risks and vulnerabilities or the system and its data"
1. Assessments are the analysis and discovery of vulnerabilities without attempting to actually exploit those vulnerabilities
2. Types of security testing
    * Vulnerability Assessment - system is scanned and analyzed for security issues
    * Penetration Testing - system undergoes analysis and attack from simulated attack vectors
    * Runtime Testing - system undergoes analysis and security testing from an end-user
    * Code Review - system code undergoes a detailed review and analysis looking specifically for security vulnerabilities

    __Risk assessment is the analysis of perceived severity of different risks and any mitigation steps for those risks__

## More about Penetration Testing
1. Pen Testing is the act of 'being' the malicious actor with a goal of breaking into the system and carrying out an attack
2. Has benefit of fewer false positives but can be time consuming to run 
3. Used to test defence mechanisms, verify response plans, and confirm security policy adherence
4. Automated pentesting is important part of continuous intergration validation

## The Pentesting Process
1. Explore
    * Tester attempts to learn about the system being tested - software, endpoints, installed patches, and explore the site for hidden content, known vulnerabilities, and other weaknesses
2. Attack
    * Tester tries to exploit the known or suspected vulnerabilities to prove they exist
3. Report
    * Tester reports back the results of thier testing with vulnerabilities, how they exploited them, severity of the exploits

## ZAP
1. Zed Attack Proxy maintained under Open Web Application Security Project or OWASP
2. Testing web application
3. Man in the middle proxy
4. Intercept and inspect messages sent between browser and a web application, modify contents if needed, and forward packets to destination
5. Stand alone or a daemon process
6. For developers, security testers, security testing specialists
7. Versions for OS and Docker
8. Open source

## Steps for Running ZAP
1. Install Zap
    * Java 8+ required in order to run. Download and launch
2. Persisting Session
    * Files are deleted if you do not choose a persisting session
3. ZAP Desktop UI
    * Menu bar, Toolbar, Tree window, Workspace window, Information window, Footer
    * Must have permission to run ZAP on a network or system
    * Supports API and CLI
4. Run automated scan
    * URL to attack - ZAP crawl the web application with its spider and passively scan each page
    * Active scanner to attack all of the discovered pages, functionality, and parameters
    * 2 spiders for crawling web applications
        * ZAP spider - examines HTML in the responses from web application
        * AJAX spider - invokes browsers which then follow the links that have been generated. 
    * ZAP will passively scan all of the requests and responses proxied to it
    * Active scanning - attempts t find other vulnerabilities by using known attacks against selected targets
5. Interpret Results
    * Contructs a map of web applications pages and resources used to render those pages
    * Records the requests and responses sent to each page and creates alerts
6. Explorded Pages
    * Sites tab in tree window
7. Alerts and Details
    * High, medium, low, informational, false positive

## Exploring An Application Manually
1. Any pages protected by login are not discoverable during passive scan
2. Not a lot of control over the sequence of exploration in a passive scan or the types of attacks carried out in automated attack
3. Spiders should be combined with manual exploration
4. Example: spiders can only enter default data into forms in web application whereas manual entry may reveal more vulnerabilities
5. Obscurity is not security, hidden pages sometimes fo live without warning or notice so be thorough
6. Manually explore:
    * ZAP > Quick Start
    * URL to explore
    * Launch Browser
7. ZAP root certificate needed for browsers with additional add-ons

## The Heads up Display
1. HUD Zap functionality directly in the browser
2. Ideal for people new to web security
3. HUD overlayed on top of the target application in your browser when enabled in 'Manual Explore'

## ZAP Advanced Features
1. Right hand tabs green '+' icons
2. Pin any tabs you would like to always appear by right clicking them
3. Websockets tab will appear if proxying through ZAP start to use Websockets

## Marketplace
1. plugin architecture = add new functionality dynamically

## Automation
1. Docker packaged scans
2. Github Actions
3. Automation Frameworks
4. API and Daemon mode

Source: https://www.zaproxy.org/getting-started/

