# AWS Core Infrastructure — EC2 to S3 Secure Access via IAM Role inside a Custom VPC

**RESIL Technology Solutions**
Built by: Teng Lee | contact@resiltechnologysolutions.com
Date: May 12, 2026
Environment: Ubuntu 24 (WSL2) | AWS CLI v2 | Region: us-east-1

---

## Project Overview

This project demonstrates a foundational AWS infrastructure build using the AWS CLI. The goal was to provision a secure environment where an EC2 instance can access a private S3 bucket through an IAM Role — with no hardcoded credentials anywhere in the system.

This is the core pattern that underlies virtually every AWS deployment regardless of scale or industry.

---

## What Was Built

```
[Local Machine - Ubuntu WSL2]
        ↓ ssh -i resil-key.pem
[EC2 Instance - resil-ec2 - Amazon Linux 2]
        ↓ running inside
[resil-vpc - 10.0.0.0/16]
        ↓ sitting in
[resil-public-subnet - 10.0.1.0/24]
        ↓ protected by
[resil-sg - Security Group]
        ↓ wearing
[resil-ec2-profile - IAM Instance Profile]
        ↓ securely accessed
[resil-tech-storage-2026 - S3 Bucket]
        ↓ confirmed by
[resil-test.txt - uploaded successfully from EC2]
```

---

## Architecture Diagram

```
INTERNET
    |
    | (HTTPS / SSH traffic)
    ↓
[Internet Gateway - resil-igw]
    |
    ↓
[resil-vpc - 10.0.0.0/16]
    |
    ├── [resil-public-subnet - 10.0.1.0/24]
    │       └── [EC2 - resil-ec2]
    │             ├── Security Group: resil-sg
    │             │     ├── Inbound: Port 22 → your IP only
    │             │     └── Inbound: Port 80 → anywhere
    │             └── IAM Role: resil-ec2-s3-role
    │                   └── Policy: AmazonS3FullAccess
    │
    └── [Route Table - resil-public-rt]
          └── Route: 0.0.0.0/0 → resil-igw

[S3 Bucket - resil-tech-storage-2026]
    ├── Block Public Access: ON
    ├── Versioning: Enabled
    └── Encryption: AES256
```

---

## Services Used

| Service | Resource Name | Purpose |
|---|---|---|
| VPC | resil-vpc | Private isolated network |
| Subnet | resil-public-subnet | Network subdivision for EC2 |
| Internet Gateway | resil-igw | Front door to the internet |
| Route Table | resil-public-rt | Traffic directions for subnet |
| Security Group | resil-sg | Virtual firewall for EC2 |
| IAM Role | resil-ec2-s3-role | Secure EC2 to S3 access |
| IAM Instance Profile | resil-ec2-profile | Wrapper that attaches role to EC2 |
| EC2 | resil-ec2 | Virtual server (Amazon Linux 2) |
| S3 | resil-tech-storage-2026 | Private encrypted object storage |

---

## Step-by-Step Build Process

### Phase 1 — Environment Setup

**Step 1 — Verify AWS CLI is installed**
```bash
aws --version
```
Why: The CLI is how we communicate with AWS from the terminal. No CLI means no commands.

**Step 2 — Verify CLI is connected to AWS account**
```bash
aws configure list
```
Why: Confirms credentials are in place and the account is reachable.

**Step 3 — Set default region**
```bash
aws configure set region us-east-1
```
Why: Every AWS resource lives in a specific region. Without a default, AWS does not know where to build anything.

**Step 4 — Verify connection is live**
```bash
aws sts get-caller-identity
```
Why: Confirms the CLI can talk to AWS and shows which identity is active.

**Step 5 — Switch from root to IAM user**
```bash
aws configure
# Enter resil-admin credentials
aws sts get-caller-identity
# Verify Arn shows resil-admin not root
```
Why: Never use the root account for day-to-day work. Root has unlimited access with no restrictions. Best practice is always a named IAM user.

---

### Phase 2 — VPC (Network Foundation)

**Step 6 — Create the VPC**
```bash
aws ec2 create-vpc \
--cidr-block 10.0.0.0/16 \
--tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=resil-vpc}]'
```
Why: The VPC is the private isolated network that all resources live inside. Nothing can be built without it.

Save: `VpcId`

**Step 7 — Create a public subnet**
```bash
aws ec2 create-subnet \
--vpc-id YOUR_VPC_ID \
--cidr-block 10.0.1.0/24 \
--availability-zone us-east-1a \
--tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=resil-public-subnet}]'
```
Why: The subnet is the specific section of the VPC where EC2 will live. /24 gives 256 addresses — AWS reserves 5, leaving 251 usable.

Save: `SubnetId`

**Step 8 — Create the Internet Gateway**
```bash
aws ec2 create-internet-gateway \
--tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=resil-igw}]'
```
Why: The VPC is completely isolated by default. The Internet Gateway is the front door that allows the public subnet to communicate with the internet.

Save: `InternetGatewayId`

**Step 9 — Attach Internet Gateway to VPC**
```bash
aws ec2 attach-internet-gateway \
--internet-gateway-id YOUR_IGW_ID \
--vpc-id YOUR_VPC_ID
```
Why: Creating the gateway and attaching it are two separate steps. Without attaching it, the gateway does nothing.

**Step 10 — Create the Route Table**
```bash
aws ec2 create-route-table \
--vpc-id YOUR_VPC_ID \
--tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=resil-public-rt}]'
```
Why: The route table is the set of directions that tells traffic where to go inside the VPC.

Save: `RouteTableId`

**Step 11 — Add internet route**
```bash
aws ec2 create-route \
--route-table-id YOUR_ROUTE_TABLE_ID \
--destination-cidr-block 0.0.0.0/0 \
--gateway-id YOUR_IGW_ID
```
Why: 0.0.0.0/0 means all internet traffic. This rule says send all internet-bound traffic through the Internet Gateway.

**Step 12 — Associate Route Table with subnet**
```bash
aws ec2 associate-route-table \
--route-table-id YOUR_ROUTE_TABLE_ID \
--subnet-id YOUR_SUBNET_ID
```
Why: The route table must be explicitly linked to the subnet. Without this the subnet has no directions and traffic goes nowhere.

**Step 13 — Create Security Group**
```bash
aws ec2 create-security-group \
--group-name resil-sg \
--description "Security group for RESIL EC2 instance" \
--vpc-id YOUR_VPC_ID \
--tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=resil-sg}]'
```
Why: The security group is the virtual firewall that controls what traffic is allowed in and out of the EC2 instance.

Save: `GroupId`

**Step 14 — Add SSH inbound rule**
```bash
aws ec2 authorize-security-group-ingress \
--group-id YOUR_SG_ID \
--protocol tcp \
--port 22 \
--cidr YOUR_IP/32
```
Why: /32 means exactly one IP address — only you can SSH in. Never open port 22 to 0.0.0.0/0.

**Step 15 — Add HTTP inbound rule**
```bash
aws ec2 authorize-security-group-ingress \
--group-id YOUR_SG_ID \
--protocol tcp \
--port 80 \
--cidr 0.0.0.0/0
```
Why: Port 80 is for web traffic which is meant to be publicly accessible.

---

### Phase 3 — IAM (Permission Layer)

**Step 16 — Create trust policy document**
```bash
cat > resil-trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
```
Why: The trust policy defines who can assume this role. We are restricting it to EC2 only — no other service, user, or account can wear this role.

**Step 17 — Create the IAM Role**
```bash
aws iam create-role \
--role-name resil-ec2-s3-role \
--assume-role-policy-document file://resil-trust-policy.json
```
Why: The role is the badge that gives EC2 its permissions. Without it EC2 has no identity and cannot access any other AWS service.

Save: Role `Arn`

**Step 18 — Attach S3 access policy**
```bash
aws iam attach-role-policy \
--role-name resil-ec2-s3-role \
--policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
```
Why: The role exists but has no permissions until a policy is attached. This policy grants full S3 access.

**Step 19 — Create Instance Profile**
```bash
aws iam create-instance-profile \
--instance-profile-name resil-ec2-profile
```
Why: You cannot directly attach an IAM Role to an EC2 instance. It must be wrapped inside an Instance Profile first.

**Step 20 — Add Role to Instance Profile**
```bash
aws iam add-role-to-instance-profile \
--instance-profile-name resil-ec2-profile \
--role-name resil-ec2-s3-role
```
Why: Links the role to the profile so EC2 can wear both together.

---

### Phase 4 — S3 (Storage Layer)

**Step 21 — Create S3 bucket**
```bash
aws s3api create-bucket \
--bucket resil-tech-storage-2026 \
--region us-east-1
```
Why: This is the private storage layer that EC2 will read from and write to.

Note: S3 bucket names must be globally unique across all of AWS.

**Step 22 — Block all public access**
```bash
aws s3api put-public-access-block \
--bucket resil-tech-storage-2026 \
--public-access-block-configuration \
"BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```
Why: Ensures the bucket is never accidentally exposed to the internet. Only the IAM role can access it.

**Step 23 — Enable versioning**
```bash
aws s3api put-bucket-versioning \
--bucket resil-tech-storage-2026 \
--versioning-configuration Status=Enabled
```
Why: Keeps every version of every file. Allows rollback if data is overwritten or deleted. Required in government environments.

**Step 24 — Enable encryption**
```bash
aws s3api put-bucket-encryption \
--bucket resil-tech-storage-2026 \
--server-side-encryption-configuration '{
  "Rules": [
    {
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }
  ]
}'
```
Why: Every file stored is automatically encrypted at rest using AES256. Required by NIST 800-53 and FedRAMP.

---

### Phase 5 — EC2 (Compute Layer)

**Step 25 — Get latest Amazon Linux 2 AMI**
```bash
aws ec2 describe-images \
--owners amazon \
--filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
"Name=state,Values=available" \
--query 'sort_by(Images, &CreationDate)[-1].ImageId' \
--output text
```
Why: The AMI is the operating system image the EC2 instance boots from. Amazon Linux 2 is optimized for AWS.

Save: `AMI ID`

**Step 26 — Create key pair**
```bash
aws ec2 create-key-pair \
--key-name resil-key \
--query 'KeyMaterial' \
--output text > resil-key.pem

chmod 400 resil-key.pem
```
Why: The key pair is how we SSH into the EC2 instance. chmod 400 restricts the file to read-only by the owner — SSH refuses to use an unprotected key file.

**Step 27 — Launch EC2 instance**
```bash
aws ec2 run-instances \
--image-id YOUR_AMI_ID \
--instance-type t2.micro \
--key-name resil-key \
--security-group-ids YOUR_SG_ID \
--subnet-id YOUR_SUBNET_ID \
--associate-public-ip-address \
--iam-instance-profile Name=resil-ec2-profile \
--tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=resil-ec2}]'
```
Why: Launches the virtual server inside our VPC with the security group as firewall and the IAM profile attached for S3 access.

Save: `InstanceId`

**Step 28 — Get public IP address**
```bash
aws ec2 describe-instances \
--filters "Name=tag:Name,Values=resil-ec2" \
--query 'Reservations[0].Instances[0].PublicIpAddress' \
--output text
```
Why: We need the public IP to SSH into the instance. Note: this changes every time the instance is stopped and started.

**Step 29 — SSH into EC2**
```bash
ssh -i resil-key.pem ec2-user@YOUR_PUBLIC_IP
```
Why: Secure Shell gives us direct terminal access to the running EC2 instance.

---

### Phase 6 — Verification

**Step 30 — Verify IAM Role is active on EC2**
```bash
aws sts get-caller-identity
```
Expected output: Arn shows `assumed-role/resil-ec2-s3-role`

Why: Confirms EC2 is operating under the IAM role and not as any user.

**Step 31 — Verify EC2 can list S3 bucket**
```bash
aws s3 ls
```
Expected output: `resil-tech-storage-2026`

Why: Proves EC2 can communicate with S3 through the IAM role with zero hardcoded credentials.

**Step 32 — Upload a file from EC2 to S3**
```bash
echo "RESIL Technology Solutions - AWS Core Infrastructure Test" > resil-test.txt
aws s3 cp resil-test.txt s3://resil-tech-storage-2026/
aws s3 ls s3://resil-tech-storage-2026/
```
Expected output: `resil-test.txt` listed in the bucket.

Why: End-to-end proof that the entire system works as designed.

---

### Phase 7 — Shutdown

**Stop the instance (preserves configuration)**
```bash
exit  # Exit SSH session first
aws ec2 stop-instances --instance-ids YOUR_INSTANCE_ID
```

**To restart and SSH back in:**
```bash
aws ec2 start-instances --instance-ids YOUR_INSTANCE_ID
# Wait for running state
aws ec2 describe-instances \
--filters "Name=tag:Name,Values=resil-ec2" \
--query 'Reservations[0].Instances[0].[InstanceId,State.Name]' \
--output text
# Get new public IP (changes every restart)
aws ec2 describe-instances \
--filters "Name=tag:Name,Values=resil-ec2" \
--query 'Reservations[0].Instances[0].PublicIpAddress' \
--output text
# SSH in
ssh -i resil-key.pem ec2-user@YOUR_NEW_PUBLIC_IP
```

---

## Key Concepts Demonstrated

| Concept | What it means |
|---|---|
| Systems Thinking | Understanding how VPC, IAM, EC2, and S3 connect as one system |
| Least Privilege | IAM role only has the permissions it needs |
| No Hardcoded Credentials | EC2 uses IAM role — no access keys in code |
| Network Isolation | Custom VPC separates resources from other AWS accounts |
| Defense in Depth | Multiple security layers: VPC, Security Group, IAM, S3 bucket policy |
| Encryption at Rest | AES256 on all S3 data |
| Versioning | Full file history maintained in S3 |

---

## What Would Be Different in Production

| What We Did | Production Setting |
|---|---|
| Direct SSH from local IP | Bastion Host (Jump Server) |
| Single public subnet | Public + Private subnets |
| Single availability zone | Multiple AZs for high availability |
| Manual CLI commands | Terraform or CloudFormation (IaC) |
| AmazonS3FullAccess policy | Custom least privilege policy |
| No logging | CloudTrail + CloudWatch + AWS Config |

---

## AWS Instance State Codes

| Code | State |
|---|---|
| 0 | pending |
| 16 | running |
| 32 | shutting-down |
| 48 | terminated |
| 64 | stopping |
| 80 | stopped |

---

## Resources

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc)
- [AWS IAM Documentation](https://docs.aws.amazon.com/iam)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli)

---

*RESIL Technology Solutions — Milwaukee, WI*
*NAICS: 541512, 541519, 541511, 541513, 518210, 611420*
*SDVOSB Pending | SAM.gov Registration Pending*
