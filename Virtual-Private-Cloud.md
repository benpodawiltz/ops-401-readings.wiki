# Virtual Private Cloud (VPC)

> A VPC is a public cloud offering that lets an enterprise establish its own private cloud-like computing environment on shared public cloud infrastructure
1. Logically isolated from all other public cloud tenants
2. Private, secure place on the public cloud
3. Virtual network functions and security features for granular control over ip addresses and applications

## Features:   
    * Agility - dynamically scale resources in real-time
    * Availability - redundant resources and fault-tolerant zone architectures
    * Security - logically isolated networks allow full control over access to resources
    * Affordability - save on hardware, labor, and other resources


## Benefits
    * Flexible - dynamic deployment allows for real-time adaptation
    * Good customer experience - 100% on uptime builds reliability in brand
    * Reduced risk - VPCs enjoy high level of security at instance/subnet level
    * More available resources - Reduced costs to IT team allows more achievement of business goals and core competencies


## Architecture
> Logical instance categories
1. Compute - Virtual server instances = preconfigured instance
2. Storage - vpc customers allocated block storage quota per account with ability to buy more
3. Networking - Many available networking functions can be built to restrict/allow access. Tools available include: public gateways, load balancers, routers.

## Three Tier architecture in a VPC
1. web or presentationion tier - takes requests from web browsers and presents information created by, stored in, the other layers to end users
2. application tier - houses the business logic and where most processing takes place
3. database tier - database servers that store data processed in the application tier

__Each tier is assigned its own subnet, with its own ip address range. Each layer automatically assigned its own unique ACL__


## Security
1. High level of security achieved by creating virtualized replicas of the security features used to control access
    * Access Control Lists (ACLs) - a list of rules that limit who can access a particular subnet within your VPC
    * Security Group - create group of resources and assign uniform access rules to them (think inline policy): they act like virtual firewalls controlling the flow of traffic to your virtual servers


## VPC
1. VPC versus virtual private network
    * you can deploy a VPN-as-a-Service on your VPC to establish a secure site-to-site communication channel between your VPC and your on-prem environment. Using a VPN you can also connect two subnets within your VPC to act like they function on a single network
2. VPC versus a private cloud
    * Virtual private cloud is actually _a public cloud offering._ A private cloud is a single-tenant cloud environment owned, operated, and managed by the enterprise, hosted mostly on-prem. VPC hosted on multi-tenant architecture but each tenant's resources logically seperated from other tenants
3. VPC versus public cloud
    * VPC creates private space in a public cloud. Not all public cloud features are supported in all VPC offerings but VPC has advantanges of high availability, flexible, cost-effective

Source: https://www.ibm.com/cloud/learn/vpc
