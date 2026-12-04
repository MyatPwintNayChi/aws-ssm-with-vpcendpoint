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

4. **Cost Optimization**
   - **The Challenge**: Always-on bastion/jump hosts incur continuous compute and maintenance overhead, while **NAT Gateways** add recurring hourly charges plus per-GB data processing costs just to route traffic out to AWS services.
   - **How This Solves It**: Removes bastion hosts and NAT Gateways from the private subnet access path—routing SSM traffic privately over **VPC Interface Endpoints** (and pulling the SSM Agent installer from S3 over a **Gateway Endpoint**, which carries no hourly or data-processing charge).

---

## Architecture Overview

![Architecture Diagram](/images/Architecture.png)

### How It Works

In a standard private subnet without a NAT Gateway or Internet Gateway route, EC2 instances cannot reach the public AWS Systems Manager endpoints over the internet. This architecture solves that by keeping all traffic strictly inside the AWS private network:

1. **Isolated VPC & Multi-AZ Subnets (`fe-vpc` - `10.0.0.0/16`)**:
   - **3 Public Subnets**: `frontend-public-subnet-01` (`10.0.1.0/24`), `frontend-public-subnet-02` (`10.0.2.0/24`), and `frontend-public-subnet-03` (`10.0.3.0/24`).
   - **3 Private Subnets**: `frontend-private-subnet-01` (`10.0.253.0/24`), `frontend-private-subnet-02` (`10.0.254.0/24`), and `frontend-private-subnet-03` (`10.0.255.0/24`), each hosting a private EC2 instance (`frontend_private_instance_01` to `03`) with private route tables (`private-rtb-01` to `03`) scoped to local VPC routing (`10.0.0.0/16 -> local`).
2. **VPC Endpoints (`ap-southeast-1`)**:
   - **Interface Endpoints (AWS PrivateLink)**: Deployed across the private subnets with Elastic Network Interfaces (ENIs) so the SSM Agent can communicate privately with AWS Systems Manager:
     - `com.amazonaws.ap-southeast-1.ssm`
     - `com.amazonaws.ap-southeast-1.ssmmessages`
     - `com.amazonaws.ap-southeast-1.ec2messages`
   - **S3 Gateway Endpoint**: Allows the `user_data` boot script to download the `amazon-ssm-agent.deb` installer directly from the regional `ap-southeast-1` S3 bucket without outbound internet access.
3. **IAM Permissions (`frontend-session-manager-profile`)**:
   - Attaches the IAM role `frontend_session_manager_role` (with an EC2 trust relationship and the AWS-managed `AmazonSSMManagedInstanceCore` policy) to all three private EC2 instances for keyless authentication.
4. **Least-Privilege Security Groups**:
   - **`frontend_session_manager_sg`** (attached to EC2 instances): Allows outbound HTTPS (`TCP 443`) exclusively to `frontend_vpc_endpoint_sg` with zero inbound rules required.
   - **`frontend_vpc_endpoint_sg`** (attached to VPC Endpoints): Allows inbound HTTPS (`TCP 443`) from the VPC CIDR (`10.0.0.0/16`).

---

## Key Features

- **Zero Public Exposure**: No public IPs, no SSH port `22` open, and no Bastion hosts to patch or maintain.
- **Automated Bootstrap**: Uses `user_data_base64` on Ubuntu/Debian instances to verify network isolation (`ping` check), download the SSM Agent from S3, and enable/start `amazon-ssm-agent` via `systemd` with full logging to `/var/log/user-data.log`.
- **High Availability Layout**: Distributed across three Availability Zones (`01`, `02`, `03`).
- **Reproducible Infrastructure**: Modular, declarative Terraform configuration for consistent deployments.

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







### Install SessionManager Plugin on your laptop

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

### Terraform Outputs


![Terraform_outputs](/images/outputs.png)


## To Connect to your private EC2 instances

### To connect to private instance 01

```

$ aws ssm start-session --target i-0dc8645c2ba4013ac

Starting session with SessionId: sai@hellocloud.io-7u95alc4od36lkd9hi7rk4xku4
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host noprefixroute
valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
link/ether 02:80:94:4d:b5:01 brd ff:ff:ff:ff:ff:ff
inet 10.0.253.25/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
valid_lft 2616sec preferred_lft 2616sec
inet6 fe80::80:94ff:fe4d:b501/64 scope link
valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-25

```

### To connect to private instance 02

```

$ aws ssm start-session --target i-039a8df4d71a26720

Starting session with SessionId: sai@hellocloud.io-6fenrzlcba4qvag3ecg9gnipxi
$
$
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host noprefixroute
valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
link/ether 06:09:dc:b6:8b:27 brd ff:ff:ff:ff:ff:ff
inet 10.0.254.248/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
valid_lft 2494sec preferred_lft 2494sec
inet6 fe80::409:dcff:feb6:8b27/64 scope link
valid_lft forever preferred_lft forever

```

```
