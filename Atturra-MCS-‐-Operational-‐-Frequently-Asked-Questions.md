## Timezone Configuration
- The timezone configured on the Atturra MCS server clocks is **UTC** by default.
- Users are encouraged to convert timezones within their processes in the platform for best practice design. If needed, Atturra MCS can change the timezone setting on a customer's instances upon request.

## High Availability (HA)
- High Availability in Atturra MCS deployments depends on the underlying architecture of the service, which varies depending on the platform and offering.
- Additional details can be found in the individual technical details of the Service Catalogue pages for each service.

## Availability SLA
- Atturra MCS follows the Boomi platform SLAs and aims to achieve **99.99% availability** for production integration clouds and/or API gateways.
- Availability SLA is provided only for production deployments. Non-production (test) deployments are supported on a best-effort basis.
- Mutually agreed maintenance windows defined with the customer (outside the default Boomi maintenance windows) are excluded from the service availability calculation.

## Operating System (OS)
- The primary Operating System used in Atturra MCS virtual machines is **Ubuntu**.

## Penetration Testing
- Atturra MCS does not perform penetration testing on customer environments.
- Customers can execute penetration tests on their own environments with certain conditions and coordination with the MCS team.

## Third Party Libraries
- Third-party libraries can be installed on the Managed Cloud using self-service features. Customers can follow the guidance provided at the provided links for custom library components, creating custom library components, custom library deployment considerations, and account library management.

## Security
- **Data Encryption:**
  - Communication between the customer and Boomi and between Boomi is encrypted in transit using **TLS 1.2**.
  - Data transfers between MCS and customer endpoints depend on how the solution is implemented and the underlying technologies used, with options like payload encryption, communication protocol encryption, and network-level encryption recommended.
- **Data Encryption at Rest:**
  - Data in MCS deployments is encrypted at rest by default.
- **Web Access/Application Firewall (WAF):**
  - Atturra MCS utilizes Web Application Firewalls (WAF) on all inbound HTTPS connections from the public internet. Outbound internet traffic is filtered through an Azure Firewall.
- **Authentication for APIs/Web Services:**
  - Various authentication capabilities are available with MCS, including Basic Authentication, Client Certificates, Gateway/External Provider, JWT, OpenID Connect, and SAML 2.0.
  - The choice of authentication depends on the specific requirements and may require an external IdP.

## Disaster Recovery (DR)
- Atturra MCS provides an active/passive Disaster Recovery (DR) capability as an optional add-on for customers that consider DR a necessity.
- **Recovery Point Objective (RPO):**
  - The RPO for MCS varies depending on the service, with the Production Integration Cloud aiming for a contractual commitment of **4 hours** and the Production API Gateway having an RPO of **24 hours**.
- **Recovery Time Objective (RTO):**
  - If Disaster Recovery is in scope, the RTO for any given production deployment is **6 hours**.
- **Backup Frequency and Retention:**
  - The MCS fileshare hosting the cloud installation folder is backed up every **4 hours on AWS** and every **24 hours on Azure**.

## Connectivity
- **Peering and VPN:**
  - Peering is set up using AWS' VPC Peering and/or Azure's VNet Peering to establish connectivity to customer AWS or Azure accounts.
  - VPN configuration requires specific information, including the VPN gateway address and secret/token, CIDR block for primary and secondary nodes, and keep-alive configuration.

## Environment Management
- **MCS Environment Sizing:**
  - Right-sizing the environment involves a checklist to ensure initial capacity is suitable. Increases in capacity are accommodated as the solution scales horizontally to manage additional load.
- **Monitoring and Alerts:**
  - MCS actively monitors the infrastructure with various alerts and commits to a target uptime of **99.9%**.
  - Alerts are in place for various system metrics, and MCS handles first-line support for monitoring issues.
- **Resource Utilization and Scaling:**
  - Resource utilization is monitored, and scaling up can be requested as needed for the "Reserved Capacity" hosting type.
- **Ancillary Services:**
  - Other ancillary services can be installed along with the Managed Cloud, either on separate instances in the same customer VPC or via VPN or Peering.
- **Atom Cloud Properties:**
  - Various properties and quotas are set for Atom Clouds, including maximum execution times, history retention, worker settings, heap sizes, and more.

## Support
- **Support Process:**
  - Priority is given to Production Issues, and a support case should be opened for each Production issue.
  - Response times and escalation processes vary depending on the severity of the issue.

## Atturra Solution Details
- **Atturra Solution:**
  - The Boomi runtime is deployed in Atturra's secure Azure Environment in the Azure Data Centre in Sydney, Australia.
  - Customers are encouraged to establish Dev, Test, and Prod environments.
  - Separate NFS is provided for Prod and Non-Prod environments.

## Additional Information
- The document includes additional information regarding the Atturra solution, specifications, support, security controls, and more.
