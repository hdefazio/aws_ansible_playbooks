# AWS EC2 Infrastructure Setup with SSM Management

## Overview
This directory contains Ansible playbooks for setting up AWS infrastructure with SSM management. The playbooks work together to create a complete environment with a custom VPC and an EC2 instance.

## Playbooks

- **`create_vpc.yaml`** - Creates a VPC, subnet, internet gateway, route table, and security group
- **`create_ssm_ec2_instance.yaml`** - Creates IAM roles and launches an EC2 instance configured for SSM access

## Infrastructure Diagram
```
┌────────────────────────────────────────────────────────────────────┐
│ AWS Region: us-east-1                                              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Custom VPC (10.0.0.0/16) - my_vpc                           │   │
│  │                                                             │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │ Public Subnet (10.0.1.0/24) - us-east-1a             │   │   │
│  │  │                                                      │   │   │
│  │  │  ┌────────────────────────────────────────┐          │   │   │
│  │  │  │ EC2 Instance: my-ssm-instance          │          │   │   │
│  │  │  │ - t3.micro                             │          │   │   │
│  │  │  │ - Amazon Linux 2023                    │          │   │   │
│  │  │  │ - Public IP: assigned                  │          │   │   │
│  │  │  │ - IAM Profile: EC2-SSM-Instance        │          │   │   │
│  │  │  │ - Security Group: ssm_security_group   │          │   │   │
│  │  │  └────────────────────────────────────────┘          │   │   │
│  │  │                │                                     │   │   │
│  │  └────────────────┼─────────────────────────────────────┘   │   │
│  │                   │                                         │   │
│  │  ┌────────────────┼──────────────┐                          │   │
│  │  │ Internet       │              │                          │   │
│  │  │ Gateway        │◄─────────────┼─────────┐                │   │
│  │  └────────────────┼──────────────┘         │                │   │
│  │                   │                        │                │   │
│  │  ┌────────────────┼────────────────────┐   │                │   │
│  │  │ Route Table    │                    │   │                │   │
│  │  │ 0.0.0.0/0 ─────┼────────────────────┼───┘                │   │
│  │  │   → IGW        │                    │                    │   │
│  │  └────────────────┼────────────────────┘                    │   │
│  │                   │                                         │   │
│  │  ┌──────────────────────────────────────┐                   │   │
│  │  │ Security Group: ssm_security_group   │                   │   │
│  │  │ - Inbound: None                      │                   │   │
│  │  │ - Outbound: HTTPS (443) only         │                   │   │
│  │  └──────────────────────────────────────┘                   │   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                      │                                             │
│  ┌──────────────────────────────────────────┐                      │
│  │ S3 Bucket                                │                      │
│  │ my-ssm-s3-bucket                         │                      │
│  │ - Encrypted (AES256)                     │                      │
│  │ - Private                                │                      │
│  │ - Auto-delete files after 7 days         │                      │
│  └──────────────────────────────────────────┘                      │
│                                                                    │
└──────────────────────┼─────────────────────────────────────────────┘
                       │
                       ▼
              ┌────────────────────┐
              │ Internet           │
              │                    │
              │ AWS SSM Endpoints: │
              │ - ssm.*.amazonaws  │
              │ - ec2messages.*    │
              │ - ssmmessages.*    │
              └────────────────────┘
```

## 🚀 Usage Workflow
1. Update the variables in `vars/config.yaml` as needed
    ```bash
   # Edit vars/config.yaml with your settings
   vim vars/config.yaml
   ```

2. Create the VPC
    ```bash
    ansible-playbook create_vpc.yaml
    ```
    This will output the Subnet ID (e.g., `subnet-xxxxx`)

3. Update `vars/config.yaml` with the subnet ID printed in step 2

4. Create an s3 bucket
    ```bash
    ansible-playbook ../../s3/create_s3_bucket.yaml
    ```

5. Create the EC2 Instance
    ```bash
    ansible-playbook create_ssm_ec2_instance.yaml
    ```

    The EC2 instance will be launched in your custom VPC and accessible via SSM Session Manager.


## AWS Costs

### Free Resources

The following resources have **no cost** and can be left running indefinitely:
- **VPC**
- **Subnet**
- **Internet Gateway**
- **Route Table**
- **IAM Roles and Instance Profiles**

You can safely leave these networking resources running without incurring any charges.

### Paid Resources

The following resources **cost money** when running:

- **EC2 Instance (t3.micro)**

It is recommended to delete these resources when you are finished. 
