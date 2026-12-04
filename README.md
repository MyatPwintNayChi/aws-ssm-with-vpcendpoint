# AWS SSM Session Manager with VPC Endpoints (Private EC2 Access)

Terraform Infrastructure-as-Code (IaC) project demonstrating how to securely manage and connect to Amazon EC2 instances in completely isolated private subnets using **AWS Systems Manager (SSM) Session Manager** and **VPC Endpoints**—without requiring Bastion hosts, SSH keys, public IP addresses, or NAT Gateways.

---

## Challenges Solved

Traditional remote access to EC2 instances—such as public SSH, bastion/jump hosts, or NAT Gateways—introduces operational friction, security risks, and unnecessary spend. This project addresses four core challenges:

1. **Eliminating SSH & Long-Lived Credential Keys**
   - **The Challenge**: Static `.pem` SSH key pairs and open inbound port `22` create a larger attack surface and require painful key distribution, rotation, and revocation when team members or keys change.
   - **How This Solves It**: Uses **AWS IAM** (`frontend_session_manager_role` and instance profile) for short-lived, identity-aware authentication and **VPC Interface Endpoints** so no public IP or inbound SSH port is ever exposed.

2. **On-Demand Access**
   - **The Challenge**: Engineers often need quick, temporary shell access to private instances for troubleshooting or maintenance without keeping permanent jump servers running or provisioning public network paths.
   - **How This Solves It**: **AWS Systems Manager Session Manager** lets authorized users start interactive sessions on demand through the AWS Console or CLI whenever needed, while keeping instances isolated in private subnets.

3. **Traceability & Governance**
   - **The Challenge**: Shared SSH keys or ad-hoc jump boxes make it difficult to answer _who_ connected, _when_ they accessed a machine, or _what_ actions were taken.
   - **How This Solves It**: Access is governed centrally through **IAM policies** and least-privilege **Security Groups**, with session initiation recorded via **AWS CloudTrail** and optional session command/output logging to **Amazon S3** or **CloudWatch Logs**.
  
![Cloud_Trail_Image](/images/event_histroy.png)

4. **Cost Optimization**
   - **The Challenge**: Always-on bastion/jump hosts incur continuous compute and maintenance overhead, while **NAT Gateways** add recurring hourly charges plus per-GB data processing costs just to route traffic out to AWS services.
   - **How This Solves It**: Removes bastion hosts and NAT Gateways from the private subnet access path—routing SSM traffic privately over **VPC Interface Endpoints**. This isolates the instances while allowing secure, keyless management without the high costs associated with NATing traffic.

---

## Architecture Overview

![Architecture Diagram](/images/Architecture.png)

## How It Works

In a standard private subnet without a NAT Gateway or Internet Gateway route, EC2 instances cannot reach the public AWS Systems Manager endpoints over the internet. This architecture solves that by keeping all traffic strictly inside the AWS private network:

1. **Isolated VPC & Multi-AZ Subnets (`fe-vpc` - `10.0.0.0/16`)**:
   - **3 Public Subnets**: `frontend-public-subnet-01` (`10.0.1.0/24`), `frontend-public-subnet-02` (`10.0.2.0/24`), and `frontend-public-subnet-03` (`10.0.3.0/24`).
   - **3 Private Subnets**: `frontend-private-subnet-01` (`10.0.253.0/24`), `frontend-private-subnet-02` (`10.0.254.0/24`), and `frontend-private-subnet-03` (`10.0.255.0/24`), each hosting a private EC2 instance (`frontend_private_instance_01` to `03`) with private route tables (`private-rtb-01` to `03`) scoped to local VPC routing (`10.0.0.0/16 -> local`).
  
![Instances_Image](/images/instances.png)
     
2. **VPC Endpoints (`ap-southeast-1`)**:
   - **Interface Endpoints (AWS PrivateLink)**: Deployed across the private subnets with Elastic Network Interfaces (ENIs) so the SSM Agent can communicate privately with AWS Systems Manager:
     - `com.amazonaws.ap-southeast-1.ssm`
     - `com.amazonaws.ap-southeast-1.ssmmessages`
     - `com.amazonaws.ap-southeast-1.ec2messages`

![Endpoints_Image](/images/endpoints.png)


  
3. **IAM Permissions (`frontend-session-manager-profile`)**:
   - Attaches the IAM role `frontend_session_manager_role` (with an EC2 trust relationship and the AWS-managed `AmazonSSMManagedInstanceCore` policy) to all three private EC2 instances for keyless authentication.
4. **Least-Privilege Security Groups**:
   - **`frontend_session_manager_sg`** (attached to EC2 instances): Allows outbound HTTPS (`TCP 443`) exclusively to `frontend_vpc_endpoint_sg` with zero inbound rules required.
   - **`frontend_vpc_endpoint_sg`** (attached to VPC Endpoints): Allows inbound HTTPS (`TCP 443`) from the VPC CIDR (`10.0.0.0/16`).

---

## Key Features

- **Zero Public Exposure**: No public IPs, no SSH port `22` open, and no Bastion hosts to patch or maintain.
- **Private Connectivity via PrivateLink**: Routes SSM control and session traffic over VPC Interface Endpoints (`ssm`, `ssmmessages`, and `ec2messages`) inside `ap-southeast-1` without needing a NAT Gateway.
- **High Availability Layout**: Distributed across three Availability Zones (`01`, `02`, `03`).
- **Reproducible Infrastructure**: Declarative Terraform configuration lets provision and tear down the environment consistently.

---

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) (`>= 1.x`)
- AWS CLI configured with appropriate IAM permissions (`ec2`, `iam`, `vpc`, `ssm`)
- Target AWS Region: `ap-southeast-1` (Singapore)

---

## Deployment & Verification

### 1. Clone & Deploy

```bash
git clone [https://github.com/MyatPwintNayChi/aws-ssm-with-vpcendpoint.git](https://github.com/MyatPwintNayChi/aws-ssm-with-vpcendpoint.git)
cd aws-ssm-with-vpcendpoint

terraform init
terraform plan
terraform apply

```



### 2. Install SessionManager Plugin on your laptop

```

https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html

```

```

curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"

```

```

sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin

```

```

rm -rf session-manager-plugin.pkg

```

### 3. Connect via Session Manager
Once the plugin installation finishes,
1. Open the **AWS Systems Manager Console** → **Explore nodes** and confirm your private instances appear under **Managed nodes** as online.
2. Start a session—no SSH key pair or public IP is needed.
3. Verify the SSM Agent status inside the session:
   
   ```bash
   systemctl status amazon-ssm-agent

![Manged_Nodes_Image](/images/managed_nodes.png)


### Terraform Outputs


![Terraform_outputs](/images/outputs.png)


## To Connect to your private EC2 instances

### To connect to private instance 01 and 02



![SSM_session_for_private_instance_01and02](/images/ssm-session01.png)



### To connect to private instance 03


![SSM_session_for_private_instance_03](/images/ssm-session02.png)

### When to choose VPC Endpoints instead:
If your private subnets must remain completely isolated from the public internet (no NAT Gateway or Internet Gateway), or if you run high-volume SSM traffic across many instances where NAT Gateway data transfer costs exceed interface endpoint hourly fees, provisioning SSM VPC interface endpoints becomes the better option.


