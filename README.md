# Lab 02: Secure 2-Tier Web Application Network on Azure

Build an Infrastructure as a Service (IaaS) architecture with a public web tier and a private database tier, separated by subnets and controlled with Network Security Groups (NSGs).

**Skills demonstrated:** virtual network design, network segmentation, NSG rules, Linux VM deployment, SSH key authentication, jump-host access and connectivity testing.

> The database VM **represents** the data tier. No database or web application software is installed in the base lab.

## Architecture

```mermaid
flowchart LR
    Admin["Administrator / Internet"]

    subgraph RG["Resource group: rg-lab02-KimM (East US)"]
        subgraph VNet["vnet-lab02: 10.0.0.0/16"]
            subgraph Web["snet-web: 10.0.1.0/24 (public tier)"]
                W["vm-web-01<br/>Public + private IP"]
            end
            subgraph DB["snet-db: 10.0.2.0/24 (private tier)"]
                D["vm-db-01<br/>Private IP only: 10.0.2.4"]
            end
        end
    end

    Admin -- "SSH 22, HTTP 80" --> W
    W -- "Allowed by NSG" --> D
    Admin -. "No direct path (no public IP)" .-x D
```

## Prerequisites

- An active Azure subscription
- A terminal with an SSH client

## Lab variables

| Resource | Value |
|---|---|
| Resource group | `rg-lab02-KimM` |
| Region | East US |
| Virtual network | `vnet-lab02` (`10.0.0.0/16`) |
| Web subnet | `snet-web` (`10.0.1.0/24`) |
| Database subnet | `snet-db` (`10.0.2.0/24`) |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| VM size | `Standard_B1s` |
| Image | Ubuntu Server 24.04 LTS |

The original lab guide specifies Ubuntu 20.04 LTS, which is past standard support. Use a currently supported LTS release for new deployments.

## Deployment steps

### 1. Create the network

1. Search for **Virtual networks** and select **Create**.
2. Create the resource group `rg-lab02-KimM`, name the network `vnet-lab02`, and select **East US**.
3. Set the address space to `10.0.0.0/16`.
4. Add `snet-web` (`10.0.1.0/24`) and `snet-db` (`10.0.2.0/24`).
5. Select **Review + create**, then **Create**.

<img width="960" height="504" alt="vnet-lab2_pass" src="https://github.com/user-attachments/assets/708d09ac-7fc1-43e6-8a41-2c349027b042" />

<img width="960" height="504" alt="vnet-lab2_deployment" src="https://github.com/user-attachments/assets/88dae728-a1c2-4da4-9a5f-cecbe3ca6198" />


✅ **Check:** both subnets are listed in the virtual network.

### 2. Deploy the web server

1. Search for **Virtual machines** and create a VM.
2. Set the name to `vm-web-01`, with the resource group, region, image and size above.
3. Choose SSH public key authentication, username `azureuser`, and a new key pair named `key-lab02`.
4. Allow inbound **HTTP (80)** and **SSH (22)**.
5. On **Networking**, select `vnet-lab02` and `snet-web`, and create a Standard public IP.
6. Create the VM and download the private key.

<img width="960" height="504" alt="lab2_deploy_webserver" src="https://github.com/user-attachments/assets/c884f500-0220-44a0-9f20-f096d77666d4" />

<img width="960" height="504" alt="lab2_deploy_webserver_complete" src="https://github.com/user-attachments/assets/33859ba2-c415-433e-b62f-3a6dcddcfc07" />

✅ **Check:** the VM is running and has a public IP.

**Harden SSH:** in the web VM's NSG, change the SSH rule's source from **Any** to **My IP address**.

### 3. Deploy the database server

1. Create a second VM named `vm-db-01` with the same resource group, region, image and size.
2. Use the existing `key-lab02` key.
3. On **Networking**, select `vnet-lab02` and **`snet-db`**.
4. Set **Public IP** to **None**, then create the VM.

<img width="960" height="504" alt="lab2_deploy_database" src="https://github.com/user-attachments/assets/2a5bddac-a66f-4fc2-bc3e-01eab46f9035" />

<img width="960" height="504" alt="lab2_database complete" src="https://github.com/user-attachments/assets/214a7aa6-d4fb-4e26-ae0a-045b21f318ea" />

✅ **Check:** the VM has a private IP (expected `10.0.2.4`) and no public IP.

### 4. Test connectivity through the web server

Restrict the key's permissions first:

- Linux-WSL: `chmod 400 ~/.ssh/key-lab02.pem`

Then connect to the web server:

```bash
ssh -i ~/.ssh/key-lab02.pem azureuser@<web-vm-public-ip>
```

<img width="960" height="504" alt="Terminal showing an SSH session to the web server" src="https://github.com/user-attachments/assets/c0062769-8f2e-460d-823b-9bcce14d4e82" />

*SSH session to `vm-web-01` (public IP redacted).*

From inside `vm-web-01`:

```bash
ping -c 4 10.0.2.4
```

<img width="960" height="504" alt="Terminal showing four ping replies from the database VM" src="https://github.com/user-attachments/assets/df855627-c587-4de0-93bb-04506e19bbb8" />

*Ping replies from `vm-db-01` (`10.0.2.4`).*

✅ **Check:** four replies are received.

### 5. Connect to the database server through the jump host

`vm-db-01` has no public IP, so you reach it by hopping through `vm-web-01`. Your private key stays on your computer and is never copied to the web server.

1. Open (or create) `~/.ssh/config` and add:

   ```text
   Host vm-web-01
       HostName <web-vm-public-ip>
       User azureuser
       IdentityFile ~/.ssh/key-lab02.pem

   Host vm-db-01
       HostName 10.0.2.4
       User azureuser
       IdentityFile ~/.ssh/key-lab02.pem
       ProxyJump vm-web-01
   ```

2. Connect to the database server from your own computer:

   ```bash
   ssh vm-db-01
   ```
   Type `yes` at each host fingerprint prompt.
3. Confirm where you are:

   ```bash
   hostname
   hostname -I
   ```

✅ **Check:** the output shows `vm-db-01` and `10.0.2.4`, and you connected without a public IP on the database VM.
   
<img width="960" height="504" alt="Lab02_Linux_ssh_web" src="https://github.com/user-attachments/assets/ec6f9a71-907d-4c9a-8dcc-ac6c53543407" />

<img width="960" height="504" alt="Lab02_ping_db-snet" src="https://github.com/user-attachments/assets/c193f3ef-9c9e-4f66-9cd1-e44c38a55009" />

SSH session to `vm-db-01` through `vm-web-01` (public IP redacted).*

Type `exit` to return to your own computer.

### 6. Restrict access to the database tier

Open `vm-db-01` > **Networking**, select its NSG, and add these **inbound** rules:

| Priority | Name | Source | Destination port | Protocol | Action |
|---|---|---|---|---|---|
| 100 | `Allow-Web-Subnet` | `10.0.1.0/24` | `*` | Any | Allow |
| 4000 | `Deny-Other-VNet` | Service tag `VirtualNetwork` | `*` | Any | Deny |

<img width="887" height="408" alt="Inbound security rules on the database VM's network security group showing Allow-Web-Subnet and Deny-Other-VNet" src="https://github.com/user-attachments/assets/1aa48617-e0bd-4f7a-a759-9fa9af8712ba" />

*Inbound rules on the database VM's NSG.*

**Why both rules?** NSGs include a default rule, `AllowVnetInBound` (priority 65000), that permits traffic from anywhere in the virtual network. An allow rule alone does not limit access to the web subnet. The deny rule overrides that default.

Allowing all ports keeps the lab simple. In production, allow only what is needed, such as TCP 3306 or 5432 from the web tier and SSH from a management source.

### 7. Verify the NSG rules with IP flow verify

IP flow verify tells you whether the effective NSG rules would allow or deny a specific connection, and it names the rule that made the decision. It tests TCP and UDP only, so use TCP port 22 instead of ping.

1. In the Azure portal, search for **Network Watcher**.
2. Select **Network diagnostic tools** > **IP flow verify**.
3. Choose your subscription, the resource group `rg-lab02-KimM`, the VM `vm-db-01`, and its network interface.
4. Enter these settings:

   | Setting | Value |
   |---|---|
   | Protocol | TCP |
   | Direction | Inbound |
   | Local IP address | `10.0.2.4` |
   | Local port | `22` |
   | Remote port | `50000` |

5. For **Remote IP address**, run each test below and select **Check** each time.

| Test | Remote IP address | Expected result | Rule named in result |
|---|---|---|---|
| From the web server | `10.0.1.4` (confirm on the web VM's **Networking** page) | Access allowed | `Allow-Web-Subnet` |
| From elsewhere in the virtual network | `10.0.0.4` | Access denied | `Deny-Other-VNet` |

✅ **Check:** the first test is allowed and the second is denied, each by the rule shown above.

<img width="3325" height="640" alt="network-watcher-allow (2)" src="https://github.com/user-attachments/assets/dc7b9d28-1d8a-4c9b-b299-19ec81fc3f33" />
*Traffic from `10.0.1.4` (web subnet) is allowed.*

![IP flow verify showing access denied from outside the web subnet by Deny-Other-VNet](images/07-ipflow-denied.png)

<img width="3325" height="645" alt="07-ipflow-denied" src="https://github.com/user-attachments/assets/ba2cfbbb-89dd-4bed-b62d-0b2cd72f6246" />

*Traffic from `10.0.0.4` (outside the web subnet) is denied by `Deny-Other-VNet`.*

## Validation

| Test | Expected result |
|---|---|
| SSH to the web server's public IP | Connects |
| Ping `10.0.2.4` from the web server | Replies received |
| `ssh vm-db-01` from your computer (through the jump host) | Connects |
| Check `vm-db-01` for a public IP | None |
| IP flow verify, TCP 22 inbound from `10.0.1.4` | Allowed by `Allow-Web-Subnet` |
| IP flow verify, TCP 22 inbound from `10.0.0.4` | Denied by `Deny-Other-VNet` |


## Troubleshooting

| Problem | Check |
|---|---|
| Ping fails | Both VMs are in `vnet-lab02`, the database VM is in `snet-db`, and the allow rule covers protocol **Any**. |
| Cannot SSH directly to `vm-db-01` | Expected: it has no public IP. Use the jump host. |
| SSH to web server times out | Your public IP may have changed. Update the SSH rule's source. |
| `UNPROTECTED PRIVATE KEY FILE` | Run `chmod 400 key-lab02.pem`. |

## Security considerations

- Never commit `key-lab02.pem` to the repository.
- Restrict management access, or use Azure Bastion instead of exposing SSH.
- Port 80 is open, but nothing serves it until a web server is installed. Close unused ports.
- Separate subnets alone do not isolate tiers. NSG rules enforce the boundary.

## What I Learned

- **The default `AllowVnetInBound` rule surprised me.** Azure assumes that VMs in the same virtual network can talk to each other freely. Without an explicit deny rule, any VM in the virtual network could reach the database tier, so there was no protection against unauthorized access. Adding `Deny-Other-VNet` restricted the database VM to traffic from the web subnet only.
- **IP flow verify confirms that the NSG rules work as intended.** It shows whether a specific connection is allowed or denied and which rule made the decision. Ping and SSH only test whether a connection works.
- **Next, I would add a second virtual network in the same region** and use VNet peering to test how the NSG rules behave across connected networks.

## Cleanup

Delete the resource group `rg-lab02-KimM` to remove the VMs, disks, public IP and network and stop charges.

