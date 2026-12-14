# windows-domain-controller-testing

CyberCZ sandbox definition for **Windows-DomainController**.

The image is Windows Server 2025 Standard Evaluation with Active Directory Domain Services, DNS, and Group Policy Management. Evaluation media is for platform validation and is not a production license.

- Glance image: `Windows-DomainController`
- mgmt_user: `Administrator`
- mgmt protocol: SSH
- flavor: `mcte.domain-controller` (4 vCPU, 8 GB RAM, 120 GB disk)
- group: `mcte-windows`
- domain: `mcte.lab`

The playbook enrolls the Wazuh agent and writes the five MCTE labels. It also collects these Windows channels:

- `Security` (logon, account, and Kerberos events)
- `Directory Service`
- `DNS Server`
- `Microsoft-Windows-GroupPolicy/Operational`
