# Cross-site Scripting 

## What is Cross-site scripting
1. XSS = a web security vulnerability that allows an attacker to circumvent the origin policy  
2. A policy designed to segregate different websites from each other
3.  Allows an attacker to pretend to be the victim to carry out actions the victim can perform

## How does XSS work?
1. Maipulating a vulnerable website so it returns malicious Javascript to users
2. When malicious code  runs in victim's browser, an attacker can compromise their interaction with the application

## XSS proof of concept
1. Inject payload that causes browser to execute arbitrary Javascript
2. Functions like alert() or more recently print() can be used to do XSS
3. Chrome - version 92 - and onward, cross-origin iframes are prevented from calling alert()

__3 main types of XSS attacks__

## Reflected XSS
1. An application receives data in an HTTP request and includes that data within the immediate response in an unsafe way
2. If an attacker can successfully add data to the HTTP request then a script could be added
3. The next time a vicitim visits the URL constructed by the attacker, the script can execute in the user's browser, in the user's session.
4. Script can carrry out any action and retrieve any data user has acces to

## Stored cross-site scripting
1. Persistent or second-order XSS
2. An application receives data from an untrusted source and includes that data within its later HTTP responses in an unsafe way
3. Can be submitted via HTTP requests
4. Data sources can include:
    * comments on blog post
    * contact details on customer order
    * webmail applicaiton displaying messages received via SMTP
    * network monitoring application displaying packet data
5. Using Javascript tags to POST data into fields
6. If successful, a script can be submitted to field with Javascript

## DOM-based cross-site scripting
1. An application contains some client-side JavaScript that processes data from an untrusted source in an unsafe way, usually by writing back to the DOM
2. If the attacker can control the value of the input field, they can contruct malicious value to input code
3. Input field would be populated from part of the HTTP request, such as URL query string, allowing attacker to deliver a malicious URL just as the reflected XSS

## What can XSS be used for?
1. Impersonate as the victim user
2. Carry out actions user is able to perform
3. Read any data that user is able to access
4. Capture the user's login credentials
5. Inject trojan functionality
6. Virtual defacement of the website

## Impact of XSS vulnerabilities
1. Dependent on nature of application, data and functionality, and status of compromised user
2. Application where data is public and everyone is anonymous, low impact
3. Appllication with sensitive data, such as banking records, serious impact
4. If user has elevated priviledges with in an application, critical impact

## How to find and test for XSS vulnerabilities
1. Burp suite 
2. Manual testing includes:
    * submitting simple unique input into every entry point in application
    * identify every location input is returned in HTTP responses
    * testing each location individually to determine if a crafted input is suitble for site
3. URL manual testing:
    * simple unique input in the parameter
    * using browser's developer tools to search the DOM for this input
    * testing each location to determine if its exploitable
4. Non URL based input (document.cookie) can be very time consuming to detect
 
 ## Content security policy
 1. CSP browser mechanism to mitigate impact of cross-site scripting
 2. Can hinder or prevent exploitation of the vulnerability
 3. Can often be by passed

 ## Dangling markup injection
 1. Capture data cross-domain where a full XSS exploit is not possible due to input filters and other defenses
 2. Can be used to get CSRF tokesn that can be used to perform unauthorized actions

 ## How to prevent XSS attacks
 1. Can be trivial to complex depending on application
 2. Filter input on arrival - filter for what is expected or valid only
 3. Encode data on output - HTTP responses must be encoded to prevent it from being interpreted as active content
 4. Use appropriate response headers - Content-Type and X-Content-Type-Options headers to ensure that browsers interpet the responses in the ways you intend
 5. Content security Policy - CSP reduce severity of any XSS vulnerabilities

 ## Q & A about XSS
 1. XSS vulnerability is very common and probably the most frequently occuring web security vulnerability
 2. Attacks are less frequent than other vulnerabilities
 3. CSRF involves induing a victim user to perfom actions they do not intend to do
 4. PHP XSS prevention - Filter outputs with a whitelist of allowed characters and use type hints or type casting. 
 5. XSS is client-side vulnerability that targets application users, whereas SQL injection is a server-side vulnerability that targets the applications database
 6. Java XSS prevention - filter your outputs with whitelist of allowed characters and use a library such as Google Guava to HTML-encode your output for HTML contexts
 
# Source: https://portswigger.net/web-security/cross-site-scripting