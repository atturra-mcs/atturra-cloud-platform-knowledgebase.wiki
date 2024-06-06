# Introduction

Atturra's Cloud Platform for Boomi is Atturra’s fully managed cloud iPaaS runtime platform powered by Boomi. The Boomi product can be broadly separated into two components, the design time component which is hosted on platform.boomi.com (Boomi Cloud) and the runtime component (execute) which will be hosted on Atturra's Cloud Platform for Boomi. Neither the design time nor the run time persist any client functional data i.e. no data at rest and all data in transit is fully encrypted.

Atturra’s fully managed cloud platform is intended to host clients iPaaS runtime engine and will be under Atturra’s tenancy (management group). Client hosting currently follows each client having their own subscriptions.

A background on Azure Structures: 
> The Azure structures around subscriptions, licensing, account, and tenants forms a hierarchy. Top of this hierarchy is the organisation (or the enterprise account). The organization represents a business entity that is using Microsoft cloud offerings, typically identified by one or more public Domain Name System (DNS) domain names, such as atturra.com. The organization is a container for subscriptions.
>
> Subscriptions are next in the hierarchy. It is an agreement with Microsoft to use one or more Microsoft cloud platforms or services, for which charges accrue based on either a per-user license fee or on cloud-based resource consumption.
>
>User account for all of Microsoft's cloud offerings are stored in a Microsoft Entra tenant, which contains user accounts and groups.
>
>Resource Group: A resource group is a container that holds related resources for an Azure solution. The resource group can include all the resources for the solution, or only those resources that you want to manage as a group.

 
**Atturra's Cloud Platform for Boomi is currently structured as below:**

Subscription Based: Subscription(s) shall be created for each client and all resource groups for that client shall be under those subscriptions. This ensures that from a compute, scalability, identity, security and processing perspective, no client has an impact on any other client. This is also particularly suitable for clients who run processing for themselves and are not providers for their clients. 

 
# Atturra's Cloud Platform for Boomi Overview and Architecture

[Atturra's Cloud Platform for Boomi Architecture](https://github.com/atturra-mcs/atturra-cloud-platform-knowledgebase/wiki/Architecture)

## Specifications

### What are the specifications of the hosted service?**

Atturra's Cloud Platform for Boomi Customers are typically provided with one (or more if required) non-production and one Production environment on separate subscription with all the necessary infrastructure for each, including network, load balancers, compute, storage.

### Is the Boomi runtime setup in an isolated tenancy?

This is an Atturra managed service therefore, the tenancy for the service is Atturra. As customers are subscribed to this service, they are provided their own subscription that segregates them from other customers for security and capacity purposes.

# Platform Operations

## Location

### Where does my Boomi instance live? or What DC is Boomi in?

Clients may choose from any Azure region in the following list:

- Australia - East
- United Kingdoms – South
- United Kingdoms – West
- United States – West
- United States – Central
- United States – East
- Southeast Asia
- East Asia

The default region is Atturra’s secure Azure Environment in the **Australia East** (Sydney) Data Centre.

## Environments

### How many environments will there be?

Atturra encourage customers at a minimum to establish a Non-Production and Production environment. However, we can assist with an environment structure to suit your organization. 

## Environment Sizing

### What is involved in right sizing the environment?

A checklist will be completed at the start of the engagement to ensure initial capacity is suitable. Any increases in capacity are accommodated because the solution is a containerized approach that scales horizontally to manage additional load.

## Time zone

### What time zone is configured on the Atturra's Cloud Platform for Boomi server clocks?

Server clocks by default are set to UTC as a standard. Users are encouraged to implement best practice design by converting time zones within their Boomi settings. 

Atturra's Cloud Platform for Boomi can change the time zone setting on a customer's Boomi instance upon request. 

## High Availability

### Are Atturra's Cloud Platform for Boomi deployments Highly Available (HA)?

High Availability refers to the service being distributed across multiple physical infrastructure components so that no single point of failure may cause an outage of the overall service.  
High Availability is therefore dependent on the underlying architecture of the service, which can differ within Atturra's Cloud Platform for Boomi depending on which platform, offering, etc. is being proposed.  

> Atom only environments cannot utilise High Availability at the execution level. 
>
> Molecule environments can utilise High Availability and will require a minimum of two (2) nodes. 

All other non-Boomi infrastructure is provided with high availability enabled where possible. 

## SLA (Service Level Agreement)

### What is the Availability SLA (Service Level Agreement) for Atturra's Cloud Platform for Boomi?

Notes:
Atturra's Cloud Platform for Boomi only provides an availability SLA for production deployments.  
For non-production (test) deployments, the Atturra's Cloud Platform for Boomi team works on a best-effort basis.

Mutually agreed maintenance windows are defined with the customer.  
These are also excluded from the service availability calculation.

> All SLAs (service level agreements) are provided in the Managed Services pack based on tier chosen. 

## Operating System 

### Which Operating System (OS) are used by Atturra's Cloud Platform for Boomi? 

The primary Operating System in use today across Atturra's Cloud Platform for Boomi virtual machines is Ubuntu. 

## Penetration Testing 

### Are Atturra's Cloud Platform for Boomi environments Penetration Tested? 

No, Atturra's Cloud Platform for Boomi does not perform any penetration testing on customer environments.  
[Microsoft Cloud Penetration Testing Rules of Engagement ](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement)

## Libraries 

### How do third party libraries get installed on the Managed Cloud? 

Installing custom libraries is now a self-service feature, which customers can do by following the guidance at these links: 

- [Custom Library components](http://help.boomi.com/atomsphere/GUID-5FCAB93C-22C7-48CF-AFE5-D6B00DA3FA70.html)
- [Creating a Custom Library component](http://help.boomi.com/atomsphere/GUID-6237FC19-89F1-4BF5-949C-CA9AA0FAB93D.html)
- [Custom library deployment considerations](http://help.boomi.com/atomsphere/GUID-BADDCD91-56DF-43C9-9D9A-92F800F3C12A.html)
- [Account library management](http://help.boomi.com/atomsphere/GUID-C9DE8DD5-7882-47AD-A85E-CE1605D27033.html)

# Platform Security 

## Denial of Service 

### How does the Atturra's Cloud Platform for Boomi team mitigate against DDoS attacks? 

Atturra's Cloud Platform for Boomi Clouds hosted in Microsoft Azure are protected by Azure DDoS Protection.  

### What are the options for throttling web service requests against the Atturra's Cloud Platform for Boomi? 

Customers are encouraged to use Boomi’s API Management features to enable request limiting. Atturra's Cloud Platform for Boomi does not have a limit to the number of incoming requests outside its DDoS protection. 

### Are allow-lists available to limit the incoming request sources? 

Yes, allow-lists are available and can be updated via the existing support process. Once enabled all IP addresses outside the provided scope will be dropped. 

## Data Encryption 

### Is data encrypted in transit? 

All communication between customer and Boomi, and between Boomi, is encrypted in transit using TLS (Transport Layer Security) 1.2 or greater. 

There are several scenarios at play, let us consider each one individually: 

> Metadata/data transfers from Atturra's Cloud Platform for Boomi to the AtomSphere platform

Yes, data is always encrypted using TLS 

> Data transfers between Atturra's Cloud Platform for Boomi and customer endpoints (SaaS, on-prem, etc.):  

The customer is responsible for ensuring all communications to customer endpoints include encryption.  
Boomi strongly suggest that all data flows are secured via either: 

- Payload encryption (e.g. GPG) 
- Communication protocol encryption (e.g. TLS, SSH, etc.) 
- Network level encryption (e.g. IPSec) 
- A combination of the above 

For example: although a plain FTP connection can be configured in Boomi, it should be secured via an IPSec VPN tunnel  

***Atturra's Cloud Platform for Boomi does not accept responsibility to ensure that the data flows to/from customer endpoints are secured.***

### Do Atturra's Cloud Platform for Boomi deployments encrypt data at rest? 

Yes, and it is configured by default with AES 256 encryption. 

### Web Access/Application Firewall (WAF) 

Atturra's Cloud Platform for Boomi utilizes Web Application Firewalls (WAF) on all inbound HTTPS connections from the public internet.  

Outbound internet traffic is filtered through an Azure Firewall. 

## Authentication and Authorisation 

### Authentication for APIs/Web Services 

Boomi provides various authentication capabilities including Basic Authentication, Client Certificates, Gateway/External Provider, JWT, OpenID Connect, and SAML 2.0. 

The choice of authentication depends on the specific requirements and may require an external IdP (Identity Provider) 

Atturra's Cloud Platform for Boomi does not provide any additional authentication measures beyond Boomi’s provided capabilities. 

### What security controls are in place around access to the environment? 

The Atturra Managed Services team is provided with a dashboard to monitor the infrastructure with only elevated access using just-in-time (JIT) principals. Access to customer data and runtimes is limited to an as-needed basis. 

# Disasters and Recovery 

## Disaster Recovery 

### Does the Managed Cloud have a Disaster Recovery (DR) site/process? 

Disaster Recovery refers to the ability to failover service operations from a primary geographic location (region) to a secondary geographic location (region) in the event of a catastrophic failure. Catastrophic events, such as an overall outage of all datacentres within a region, are extremely rare in our current era.  

As such, Atturra's Cloud Platform for Boomi can provide an active/passive DR capability as an optional add-on, solely for customers that consider DR as a must-have functionality. Atturra can work with clients to assist them reach a decision on DR. 

### What is the Recovery Point Objective (RPO) for Atturra's Cloud Platform for Boomi? 

The RPO varies depending on the service (e.g. Runtime vs API Gateway): 

- Production Integration Runtime: 4h (contractual commitment). Note: the solution leverages near-real time replication so actual RPO can usually be expected to be <5min. 
- Production API Gateway: 24h 

### What is the Recovery Time Objective (RTO) for Atturra's Cloud Platform for Boomi? 

If Disaster Recovery is in scope (optional add-on), the RTO is 6h for any given production deployment.  

### How often is the Managed Cloud backed up and what is backed up? 

As the environments are designed to be ephemeral there is no need to create constant backups of the data folders. Each environment can be rebuilt, and Boomi manages the transfer of processes to the new environments. 

If Process Reporting and execution history is required customers may request for backups to be created and will be priced accordingly. 

# Networking 

## Private Network 

### What is used to set up Peering or VPN? 

For setting up Peering, Atturra's Cloud Platform for Boomi will use Azure’s IPSec v2 VPN to establish connectivity to your account.  

The team will engage with you on configuration details and to coordinate the connection. 

Customers will be asked to provide CIDR ranges of on-premises resources (e.g. 192.168.1.0/24) for traffic to be routed over the VPN. 

### Are changes to VPN configuration included within the support agreement? 

Any VPN Configuration changes will be included in the Atturra's Cloud Platform for Boomi support service however, this may result in additional subscription charges if greater bandwidth and/or additional services are required. 

### Why does Atturra's Cloud Platform for Boomi provide you with a /23 CIDR block of IP addresses for the cloud nodes and optionally a second /23 CIDR block of addresses reserved for the secondary/DR nodes? 

Atturra's Cloud Platform for Boomi routing requires that each subscription has its own range of IP addresses. These ranges are provided to ensure that there are no conflicting resources between Atturra's Cloud Platform for Boomi and a customer's local infrastructure. 

### What controls are in place around the VPN connectivity and potential ingress to the customer network? 

Network traffic is only routed via the VPN connection when there is a request with the customer provided CIDR ranges. All other network traffic is routed to the public internet via Azure Firewall. 

Customers are responsible for ensuring access to local resources is controlled and monitored beyond the VPN connection. 

## Vanity URLS 

### Does the Managed Cloud offering include registered web domains? 

As a default, the Managed Cloud offering will include a single registered web domain per cloud. This will be for the web server.  

This URL will conform to the standard https://{company-name}.{environment}.{region}.atturra-api.com 

Where 

> {company-name} is the customers company name as a short code. 

> {environment} is the current Boomi environment as a short code. 

> {region} is the selected Azure Region as a short code 

e.g. https://yourcompany.prod.au01.atturra-api.com 

Due to Azure Front Doors implementation, using a custom domain requires a specific sub-domain on the customers domain. Atturra's Cloud Platform for Boomi will provide a TXT record which must be added to the customers domain registrar. Atturra's Cloud Platform for Boomi will then utilise LetsEncrypt to ensure this URL has SSL/TLS enabled. 

# Support 

### What level of support is included? 

Atturra's Cloud Platform for Boomi will be supported by Atturra’s support team with a target uptime of 99.9%.  

### Are there any requirements around outage windows for server restarts and patching?  

Yes, Atturra will provide the longest possible lead-time for any planned outages. Patching will be performed monthly during an agreed outage window. All efforts will be made to reduce downtime. 

### What is the policy around vulnerability patching? 

Vulnerability patching will be fully managed by Atturra in relation to all components of the Managed Service (cloud, system, OS etc.). 

# Monitoring 

### Is there any proactive monitoring of Atturra's Cloud Platform for Boomi platform in place where Boomi would take corrective action if they saw a performance degradation?  

Atturra's Cloud Platform for Boomi actively monitors the infrastructure along with a set of Alerts that will directly message the support team.  

Once alerted the support team will resolve without customer engagement.  

Where the workloads are the determining factor for performance or stability concerns this will require customer engagement regarding the solutions running on the platform. 

### Alerts (non-exhaustive list)  

| Monitor | Levels | Status |
| ------- | ------ | ------ |
| High Disk Usage on Local File System | Below 10% for 5 mins | Critical |
| Inode Usage on NFS File System | Below 10% for 5 mins | Critical |
| The NFS on the cloud is unavailable | For 5 mins | Critical |
| Atom Status not Running | For 15 mins | Critical |
| High Memory Usage | 90% for 15 mins | Critical |
| High CPU IO Wait | 95% for 15 mins | Critical |
| Compute instance failing status checks | For 2 mins | Critical |

### Can monitoring be setup so customers receive alerts (in addition to Atturra)? 

Atturra have established processes for monitoring and maintaining services with a commitment to 99.9% uptime. If an issue occurs customers will be notified.  

### What security monitoring is in place (e.g.: PAM (Privileged Access Management),EDR (Endpoint Detection and Response) (Endpoint Detection and Response))? 

Azure Defender provides security for EDR and Azure PIM (Privileged Identity Management) for privileged identity management 