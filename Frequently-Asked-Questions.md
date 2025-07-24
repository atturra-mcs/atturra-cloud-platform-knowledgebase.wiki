# Atturra's Cloud Platform for Boomi FAQ

## 🚀 Introduction

**Atturra's Cloud Platform for Boomi** is a fully managed cloud iPaaS runtime platform powered by Boomi. It is divided into two components:
- **Design Time**: Hosted on platform.boomi.com (Boomi Cloud).
- **Runtime**: Hosted on Atturra's Cloud Platform for Boomi.

**Atturra's Cloud Platform for Boomi is structured as:**
- **Subscription-Based**: Each client gets their own subscription and associated resources.

---

## 🏗️ Platform Overview and Architecture

- [Atturra's Cloud Platform for Boomi Architecture](https://github.com/atturra-mcs/acp-v2/wiki/Architecture)

### 📋 Specifications

#### What are the specifications of the hosted service?
Customers are typically provided with one (or more) non-production and one production environment with necessary infrastructure, including:
- Network, load balancers, compute, and storage.

#### Is the Boomi runtime setup in an isolated tenancy?
Yes, the service is managed by Atturra, and customers are given their own subscriptions for security and capacity purposes.

---

## ⚙️ Platform Operations

### 📍 Location

#### Where does my Boomi instance live?  
Clients can choose from various Azure regions, with the default being the **Australia East (Sydney)** Data Centre.

### 🌍 Environments

#### How many environments will there be?  
Atturra recommends at least one **Non-Production** and one **Production** environment.

### 🛠️ Environment Sizing

#### What is involved in right-sizing the environment?  
A checklist is used to ensure the initial capacity is suitable, and the solution scales horizontally as needed.

### ⏰ Time Zone

#### What time zone is configured on the Atturra's Cloud Platform for Boomi server clocks?  
Server clocks are set to UTC by default. Customers can request a change to their time zone setting.

### 🔄 High Availability

#### Are Atturra's Cloud Platform for Boomi deployments Highly Available (HA)?  
Yes, HA is supported for **Molecule environments** with a minimum of two nodes. **Atom-only environments** do not support HA.

#### SLA (Service Level Agreement)

- **Production**: Availability SLA provided.
- **Non-Production**: Best-effort basis.
- Maintenance windows are mutually agreed upon with the customer.

#### What is the Availability SLA for Atturra's Cloud Platform for Boomi?  
Atturra offers an availability SLA for production environments and non-production on a best-effort basis.

---

## 🔐 Platform Security

### 🛡️ Data in Transit

#### How is data in transit secured?

All incoming traffic to Atturra Cloud Platform (ACP) routes through **Cloudflare**, which serves as the exclusive ingress point. It enforces **TLS encryption**, **WAF protection**, **bot management**, and **DDoS mitigation** before traffic ever reaches ACP infrastructure.

- **TLS 1.2+** is enforced between client and Cloudflare.
- Between **Cloudflare and Kubernetes ingress controllers**, **mTLS** is enabled to authenticate connections.
- **Ingress Controllers** handle secure routing to application pods.
- Traffic **within the Kubernetes cluster** is unencrypted by default (HTTP), but **TLS encryption within the cluster** can be enabled upon customer request.

#### How does Atturra's Cloud Platform for Boomi mitigate against DDoS attacks?  
Protected by Cloudflare DDoS Protection.

#### What are the options for throttling web service requests?  
Customers can use Boomi’s API Management features for request limiting. 

#### Are allow-lists available to limit incoming request sources?  
Yes, allow-lists can be updated through the support process.

#### Is mTLS supported?

Yes. ACP supports **mutual TLS** (mTLS) between Cloudflare and the Kubernetes ingress layer, ensuring only validated traffic reaches the platform.

---

### 🧱 Perimeter Security

#### How is the perimeter protected?

ACP utilizes **Cloudflare** for edge protection, including:

- **WAF (Web Application Firewall)** to block common web attacks (SQLi, XSS, etc.)
- **DDoS mitigation** to absorb volumetric attacks
- **Rate limiting** and **bot protection** to handle abusive behavior
- **IP allowlisting** and **Geo-blocking** features

All rules and policies are managed centrally and can be tailored for customer-specific needs.

---

### 🌐 IPSEC Tunnel and VPN Connectivity

#### Does ACP support IPSEC VPN connectivity?

Yes. ACP supports **site-to-site VPN** via a **dedicated Azure VPN Gateway**, isolated per customer environment. This is ideal for hybrid connectivity or secure partner integration.

##### Default VPN Gateway Configuration:

**IKE Phase 1**
- Encryption: `GCMAES256`
- Integrity/PRF: `SHA384`
- DH Group: `ECP384`

**IKE Phase 2**
- IPSec Encryption: `GCMAES256`
- IPSec Integrity: `GCMAES256`
- PFS Group: `ECP384`

**IPSec SA Lifetime**
- Kilobytes: `0`
- Seconds: `28800`

**BGP**
- Disabled by default

#### Are changes to VPN configuration included within the support agreement?  
Yes, though additional charges may apply for greater bandwidth or extra services.

#### Why does Atturra provide a /23 CIDR block of IP addresses?  
To ensure no conflicts with local customer infrastructure.

#### What controls are in place around VPN connectivity?  
Network traffic is routed through VPN only for customer-provided CIDR ranges. Other traffic uses Public Internet via a NAT Gateway and dedicated Public IP.

---

### 🧊 Data at Rest

#### How is customer data protected at rest?

- All persistent volumes and storage accounts are encrypted at rest using **Azure-managed encryption keys**.
- No customer data is stored outside of the designated region.

---

### 🔑 Authentication and Authorization

#### Authentication for APIs/Web Services  
Supports Basic Authentication, Client Certificates, JWT, OpenID Connect, and SAML 2.0, depending on the specific requirements.

#### What security controls are in place around access to the environment?  
Elevated access is managed with just-in-time (JIT) principles, ensuring minimal access to customer data and runtimes.

---

### 🔑 Secret and Credential Management

#### How are secrets and credentials handled?

ACP uses:

- **Octopus Deploy** to securely inject secrets into runtime environments. Secrets are **never logged**, stored in plaintext, or exposed in deployment output.
- **Azure Key Vault** for centralized management of credentials, API tokens, and certificates.
- **System-Assigned Managed Identities** are used for resource access within Azure, eliminating the need for embedded credentials.

---

### 🔍 Audit Logging and Monitoring

#### Is logging in place?

Yes. ACP maintains **multi-layered logging**, including:

- **Cloudflare request logs**
- **Ingress controller logs**
- **Application and runtime logs**
- **Boomi logs** for integration flows

Logs are ingested into a central SIEM platform for monitoring and retention.

---

### ✅ Certifications and Compliance

#### What certifications does the platform meet?

- ACP is hosted on **Microsoft Azure**, which is compliant with:
  - ISO 27001
  - SOC 1, SOC 2, SOC 3
  - PCI-DSS
  - FedRAMP

- The ACP platform itself is operated under:
  - **ISO 27001** (Information Security)

- **Boomi**, which powers the integration layer, maintains:
  - **SOC 2 Type II**
  - GDPR-compliant practices

---

### 🔄 Disaster Recovery and Redundancy

#### How resilient is ACP?

- **All components** are deployed with **zonal redundancy** within the customer's selected Azure region.
- **Automated backups** are retained based on customer-defined policies (default 14 days).
- Infrastructure is **codified using Infrastructure-as-Code (IaC)** and can be restored into a clean region if required.
- RTO and RPO can be tailored based on workload type.

#### Does the Managed Cloud have a Disaster Recovery (DR) site/process?  
Yes, optional add-on for active/passive or active/active DR capabilities.

#### What is the Recovery Point Objective (RPO) for Atturra's Cloud Platform for Boomi?  
- **Production Integration Runtime**: 4 hours (actual <5min).
- **Production API Gateway**: 24 hours.

#### What is the Recovery Time Objective (RTO)?  
If DR is included, RTO is 6 hours.

#### How often is the Managed Cloud backed up and what is backed up?  
No constant backups as environments are ephemeral. Process reporting and execution history can be backed up upon request.

---

### ⚙️ Platform Management and Patch Compliance

#### How is the platform patched?

- Patching is handled through **automated pipelines** that deploy base images with the latest security fixes.
- Kubernetes nodes are upgraded on a rolling schedule, coordinated to limit downtime.
- Containers follow a **hardened base image** strategy, and outdated images are deprecated proactively.

---

## 🌐 Networking
### 🌐 Vanity URLs

#### Does the Managed Cloud offering include registered web domains?  
Yes, a default URL follows the format:
https://{company-name}.{environment}.atturra.cloud

---

## 🛠️ Support

### 🏷️ What level of support is included?  
Atturra’s support team provides a target uptime of at least 99.9%.

### 🔧 Are there any requirements around outage windows for server restarts and patching?  
Yes, planned outages will be communicated with the longest possible lead time, with patching occurring monthly during an agreed window.

---

