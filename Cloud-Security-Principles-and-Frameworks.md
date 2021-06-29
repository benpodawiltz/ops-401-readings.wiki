# Compute Abstractions on AWS: A Visual Story
> Different levels of compute abstraction from in ~ 20 years

## Seperation of Duties
1. Shared Responsibility Model between consumer and provider in the cloud space
2. Different levels of compute abstraction:
    * Physical server
    * Virtual Hypervisor
    * Container
    * Function
    **all these levels can be hosted by the cloud provider and add value for the customer (user)**

## The instance (or virtual machine) abstraction
1. 2006 AWS EC2 - service to allow customers to launch instances in the cloud
2. Customers retained responsibility for the guest OS and lifecycle
3. AWS had responsibility of managing the hardware and the hypervisor including thier lifecycle
4. Amazon Lightsail introduced at the same time for virtual private server solution


## The container abstraction
1. The rise of Docker democratized access to containers
2. Containers: self-contained environment with soft boundaries that includes both your own applications and the software dependencies to run it
3. Virtualizes an OS so you can run seperate applications with different and sometimes incompatible software dependencies
4. Implemented in 2 main logical pieces:
    * control plane - responsible for exposing the API and interfaces to define, deploy, and lifecycle containers also referred to as the container orchestration layer
    * data plane - responsible for providing capacity (CPU/memory/network/strorage) for the containers to run and connect to the network. [more often a linux host rather than windows host]

5. Production grade container - 2014 AWS Elastic Container Service - 'highly scaleable, high performance container management service that supports Docker...eliminates need to install, operate, and scale your own cluster management infrastructure."
6. 2017 - Elastic Container for Kubernetes (EKS) - open source containers control plane technology
7. These services frees up customers from managing the container control plane layer
8. In the past, consumers had to manage thier own Kubernete Masters (hosts to run the control plane)


## The Function Abstraction
1. An execution environment that allows AWS customers to run a single function
2. Instead of an OS instance, or having track all software dependencies in a user-built container to run code, Lambda allows you to upload your code and let AWS figure out how to run it at scale
3. Lambda - you don't have to manage the infrastructure underneath the function you are running
4. Eliminates the heavy lifting of status of physical hosts, capacity of fleet, patch the OS


## Bare-metal abstraction
1. Or no abstraction
2. EC2 bare metal instance in 2018
3. Customer direct access to hardware to take advantage of low-level features such as performance counters and Intel VT, applications run directly on bare metal
4. Bare metal for VMware Cloud on AWS - provision instances with VM hypervisor to do things you could not do with a traditional EC2 instance


## Full Container Abstraction
1. Two different fully managed containers control plane - ECS and EKS - no option for the data plane
2. Some customers want full control of said instances
3. Others want to shift burden of management
4. AWS Fargate - production-grade service that provides compute capacity to AWS containers control plane
5. Fargate is making the containers data plane fall into the provider space responsibility
6.  "This means the compute unit exposed to the user is the container abstraction, while AWS will manage transparently the data plane abstractions underneath."
7. 2 launch types:
    * EC2 - tasks deployed on customer managed fleet
    * Fargate - tasks deployed on AWS-managed fleet of EC2 instances

## Conclusions
1. Consumers with "lift & shift" mentality may use more of the consumer space and managed technology
2. Consumers with more mature cloud native may use more of the provider space and managed technology
3. Provider space - Fargate - ISO, PCI, SOC, and HIPAA compliant - time and money saver to point to AWS documentation during an audit

Source: https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/


# 13 Compliance Frameworks for Cloud Based Organizations
1. Credit Card payments: PCI DSS
> Payment Card Industry Data Security Standard
    * Credit/Debit transactions
    * Use of antivirus software
    * Installation of firewalls
    * Regular vulnerability testing

2. Healthcare: HIPPA
> Health Insurance Portability and Accountability Act
    * conduct risk anaylsis and risk management policies to manage threat of CIA of critical data
    * Cloud-based services (IaaS, SaaS, PaaS) services must be HIPPA compliant

3. Singapore: MAS-TRM
> Monetary Authority of Singapore Technology Risk Management
    * guidelines for agile development and devops
    * IoT and emerging tech
    * Cyber resilience and security monitoring

4. Malaysia: BNM-RMiT
> Bank Negara Malaysia Risk Management in Technology
    * Licensed Banks
    * "     investment banks
    * "     islamic banks
    * "     insurers
    * "     takaful operaters including professional retakaful operators
    * "     Prescribed financial institutions
    * issuers of electronic money
    * operators of designed payment system

5. Australia: APRA Prudential Practice Guide CPG 234
> Australian Prudential Regulation Authority
    * Zero-trust assumption
    *“The technology has matured to a state where there is a generally agreed set of industry-accepted controls to manage the security or technology; or compensating controls in place within the regulated entity are sufficient to reduce residual risk within the regulated entity's risk appetite”. 

6. EU: GDPR
> General Data Protection Regulation
    * one of the most stringent around the world
    * governs all orgs in EU or do services in EU
    * 8 Fundamental Rights:
    1. Right of access
    2. Right to be informed
    3. Right of rectification
    4. Right of restrict processing
    5. Right to be forgotten
    6. Right to data portability
    7. Right to object
    8. Right to be notified

    * Non-compliance has steep consequences

## Security Centric Frameworks
7. ISO 27001
> International Oraganization for Standardization
    * Gold standard for security and compliance

8. NIST CyberSecurity Framework
> National Institute of Standards and Technology
    * Cybersecurity practices for HIPPA and FISMA
    * Cloud NIST pub 800-53 Security and Privacy Controls for Federal Information Systems
    * Nist pub 800-144 Guidelines on Security and Privacy in Public Cloud Computing

9. CIS Controls
> Center for Internet Security Controls
    * open source, consensus-based guidelines
    * level 1 - help narrow down an org's attack surface
    * level 2 - in-depth controls for orgs that require more security measures

10. CSA STAR
> Cloud Security Alliance Security Trust and Risk Assurance 
    * Controls mapped to PCI DSS, ISO 27001, NIST, ISACA COBIT, CSA STAR

## CLoud Well-Architected Frameworks
11. AWS Well-Architected Framework
> guide for consistent benchmark for architects and evaluators
    * Operational Excellence
    * Security
    * Reliablitiy
    * Performance
    * Cost optimization

12. Google Cloud Architecture Framework
> Google Cloud Platform
    * Operational excellence
    * Security, privacy, compliance
    * Reliability
    * Performance Cost optimization

13. Azure Architexture Framework
> Microsoft Azure Cloud
    * Cost
    * DevOps
    * Resiliency
    * Scalability
    * Security


_No Compliance without Security_ 

Source: https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations