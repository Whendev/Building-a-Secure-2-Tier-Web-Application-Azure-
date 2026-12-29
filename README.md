# Lab 02: Building a Secure 2-Tier Web Application
[Video Walkthrough](https://www.loom.com/share/45af9b77d88b408199524a3e3a1e5d83)
## Table of Contents

- [1. Objective](#1-objective)
- [2. Architecture](#2-architecture)
- [3. Skills Demonstrated](#3-skills-demonstrated)
- [4. Prerequisites](#4-prerequisites)
- [5. Naming Convention](#5-naming-convention)
- [6. Step-by-Step Deployment](#6-step-by-step-deployment)
  - [Phase 1: Create the Network](#phase-1-create-the-network)
  - [Phase 2: Deploy the Web Server](#phase-2-deploy-the-web-server)
  - [Phase 3: Deploy the Database Server](#phase-3-deploy-the-database-server)
  - [Phase 4: Lock Down the Database](#phase-4-lock-down-the-database)
- [7. Validation](#7-validation)
- [8. Security Considerations](#8-security-considerations)
- [9. Troubleshooting](#9-troubleshooting)
- [10. Clean Up](#10-clean-up)

## 1. Objective

Build a classic two-tier architecture for a small business: a web server that the internet can reach, and a database server that only the web tier can reach.

This lab introduces:

- **IaaS (Infrastructure as a Service):** Azure provides the hardware, and you manage the VMs (Virtual Machines) and their operating systems.
- **Network segmentation:** separate public and private subnets inside a VNet (Virtual Network).
- **NSGs (Network Security Groups):** firewall rules that control which traffic is allowed.

## 2. Architecture

![Lab 02 Azure architecture](architecture.svg)

| Component | Role |
| --- | --- |
| `vnet_webapp_ww` | The private network that holds both servers. |
| `snet_web_ww` | Public-facing subnet for the web server. |
| `snet_db_ww` | Private subnet for the database server. |
| `vm-web-ww` | Web server, and your "jump" point to the database server. |
| `vm-db-ww` | Stands in for the database. No database software is installed. |

## 3. Skills Demonstrated

- Designing a VNet with multiple subnets
- Deploying Linux VMs
- Restricting traffic with NSG rules
- Connecting to a private VM through a jump host
- Cleaning up resources to control cost

## 4. Prerequisites

- An active Azure subscription
- A terminal (Terminal or PowerShell)

## 5. Naming Convention

| Resource | Value |
| --- | --- |
| Resource group | `rg_webapp_ww` |
| Region | East US |
| VNet | `vnet_webapp_ww` (`10.0.0.0/16`) |
| Public subnet | `snet_web_ww` (`10.0.1.0/24`) |
| Private subnet | `snet_db_ww` (`10.0.2.0/24`) |
| Web VM | `vm-web-ww` |
| Database VM | `vm-db-ww` |
| SSH key pair | `key_webapp_ww` |

## 6. Step-by-Step Deployment

### Phase 1: Create the Network

1. Search for **Virtual networks** and click **+ Create**.
2. On **Basics**, create the resource group `rg_webapp_ww`, name the network `vnet_webapp_ww` and select **East US**.
3. On **IP addresses**, set the address space to `10.0.0.0/16`.
4. Remove the `default` subnet, then add `snet_web_ww` (`10.0.1.0/24`) and `snet_db_ww` (`10.0.2.0/24`).
5. Click **Review + create**, then **Create**.

### Phase 2: Deploy the Web Server

1. Search for **Virtual machines** and create a new Azure virtual machine.
2. On **Basics**, enter:
   - Resource group: `rg_webapp_ww`
   - Name: `vm-web-ww`
   - Region: **East US**
   - Image: **Ubuntu Server 24.04 LTS**
   - Size: **Standard_B1s** (pick another small size if it is unavailable)
   - Username: `azureuser`
   - SSH public key source: **Generate new key pair**, named `key_webapp_ww`
   - Public inbound ports: **HTTP (80)** and **SSH (22)**
3. On **Networking**, select `vnet_webapp_ww`, subnet `snet_web_ww`, and a new **Standard** public IP.
4. Click **Review + create**, then **Create**.
5. Download the private key (`key_webapp_ww.pem`) when prompted.

### Phase 3: Deploy the Database Server

1. Create a second VM with the same resource group, region, image, size and username.
2. Name it `vm-db-ww`.
3. For the SSH key, choose **Use existing key stored in Azure** and select `key_webapp_ww`.
4. Allow **SSH (22)** as the only inbound port.
5. On **Networking**, set:
   - Virtual network: `vnet_webapp_ww`
   - Subnet: `snet_db_ww`
   - Public IP: **None**
6. Click **Review + create**, then **Create**.

### Phase 4: Lock Down the Database

By default, Azure allows **all** traffic between resources in the same VNet. An allow rule alone does not restrict anything, so you also need a deny rule.

1. Open `vm-db-ww`, go to **Networking** and open its NSG (for example `vm-db-ww-nsg`).
2. Delete the inbound **SSH** rule created with the VM.
3. Under **Inbound security rules**, add these two rules:

| Setting | Rule 1 | Rule 2 |
| --- | --- | --- |
| Name | `Allow-Web-Subnet` | `Deny-Other-VNet` |
| Source | IP Addresses: `10.0.1.0/24` | Service Tag: `VirtualNetwork` |
| Source port ranges | `*` | `*` |
| Destination | Any | Any |
| Destination port ranges | `*` | `*` |
| Protocol | Any | Any |
| Action | Allow | Deny |
| Priority | `100` | `200` |

Lower priority numbers are processed first, so web subnet traffic is allowed before the deny rule applies.

## 7. Validation

1. Note the public IP of `vm-web-ww` and the private IP of `vm-db-ww` (usually `10.0.2.4`).
2. On macOS or Linux, protect your key: `chmod 400 key_webapp_ww.pem`
3. Connect to the web server:

   ```bash
   ssh -i key_webapp_ww.pem azureuser@<web-public-ip>
   ```

4. From the web server, ping the database server, then press **Ctrl + C** to stop:

   ```bash
   ping 10.0.2.4
   ```

   Expected result: you receive replies.

5. **Optional:** to reach the database server by SSH, run these on your own computer. The private key never gets copied to the web server.

   ```bash
   ssh-add key_webapp_ww.pem
   ssh -J azureuser@<web-public-ip> azureuser@10.0.2.4
   ```

   On Windows, start the `ssh-agent` service first.

6. **Test the deny rule:** in **Network Watcher > IP flow verify**, select `vm-db-ww`, choose inbound TCP, use local port `22`, remote IP `10.0.3.4` and any remote port. Expected result: **Access denied** by `Deny-Other-VNet`.

## 8. Security Considerations

| Area | Recommendation |
| --- | --- |
| SSH on the web server | Change the source of the port 22 rule from **Any** to **My IP address**. |
| Database ports | In production, allow only the port the app needs, such as `3306` (MySQL) or `5432` (PostgreSQL). |
| Private key | Never commit `key_webapp_ww.pem` to GitHub. |
| Web traffic | Use HTTPS (port 443) in production. |
| Admin access | Consider Azure Bastion instead of exposing SSH. |

## 9. Troubleshooting

| Issue | Fix |
| --- | --- |
| Ping fails | Check that both VMs are running and in `vnet_webapp_ww`, and that `vm-db-ww` is in `snet_db_ww`. |
| Cannot SSH directly to `vm-db-ww` | Expected, because it has no public IP. Connect through `vm-web-ww`. |
| `Permissions are too open` | Run `chmod 400 key_webapp_ww.pem`. |
| Browser shows nothing at the web IP | No web server is installed yet. On `vm-web-ww`, run `sudo apt update && sudo apt install -y nginx`. |
| `vm-db-ww` cannot download updates | It has no outbound internet path. Production designs often add a NAT Gateway. |

## 10. Clean Up

1. Go to **Resource groups** and open `rg_webapp_ww`.
2. Click **Delete resource group**.
3. Type the name to confirm, then click **Delete**.
