# What is a Reverse Proxy?
> "A reverse proxy is a server that sits in front of web servers and forwards client (e.g. web browser) requests to those web servers. Reverse proxies are typically implemented to help increase security, performance, and reliability. In order to better understand how a reverse proxy works and the benefits it can provide, let’s first define what a proxy server is."

## What is a proxy server?
1. A forward proxy (also known as proxy, proxy server, web proxy)
2. A server that sits in front of a group of client machines
3. Proxy server incercepts requests from client machines and then communicates with web servers on behalf of those clients, like a middleman
4. Forward Proxy Flow   
    * client > foward proxy > internet > origin server
    * origin server > internet > forward proxy > client
5. Reasons for a forward proxy:
    * __To aviod state or institutional browsing restrictions__
        * forward proxy can be used to get around firewalls/restrictions set by org or government
    * __To block access to certain content__
        * A network may be configured to connect to the web through a proxy which enables filtering rules
    * __To protect thier identity online__ 
        * mask an ip address - will be harder to traceback

## How is a reverse proxy different?
1. A server that sits in front of one or more web servers, incepeting requests from clients.
2. Requests are intercepted at the network edge by the reverse proxy server
3. The reverse proxy server then sends requests to/from origin server
4. Forward proxy sits in front of client and ensures that no client server ever communicates directly with that origin server
5. A reverse proxy sits in front of an origin server and ensures that no client ever communicates directly with that origin server


### Benefits of a reverse proxy
1. Load balancing - website can be distributed among a pool of servers, all handling requests for the same site. Web proxy can provide balancing solution
2. Protection from attacks - with a reverse proxy, no web site or server need reveal the ip address of origin server
3. Global Server Load Balancing - a website can be distributed on several servers around the globe and reverse proxy will send clients to the server thats closest to them geographically
4. Caching - reverse proxy can cache content for faster performance
5. SSL encryption - reverse proxy can be enabled to decrypt all incoming requests and encrypt outgoing responses

## How to implement a reverse proxy?
1. Can build your own but it is resource heavy
2. CDN service, Cloudflare CDN

Source: https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/
https://gist.github.com/brookr/5977550
https://www.splunk.com/en_us/blog/industries/operationalize-ransomware-detections-quickly-and-easily-with-splunk.html