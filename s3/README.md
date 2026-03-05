# AWS S3 Bucket Setup

## Overview

This directory contains Ansible playbooks for creating and managing S3 buckets.

## Playbooks

- **`create_s3_bucket.yaml`** - Creates an S3 bucket with encryption and private access
- **`set_lifecycle_policy.yaml`** - Sets up automatic file expiration policy

## 🚀 Usage Workflow

1. Update the variables in `vars/config.yaml` as needed
   ```bash
   # Edit vars/config.yaml with your settings
   vim vars/config.yaml
   ```

2. Create the S3 bucket
   ```bash
   ansible-playbook create_s3_bucket.yaml
   ```

3. (optional) Set lifecycle policy 
   ```bash
   ansible-playbook set_lifecycle_policy.yaml
   ```

## AWS Costs

### Paid Resources

The following resources **cost money** when running:

- **S3 Bucket**
