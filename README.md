# AWS Ansible Playbooks

A collection of Ansible playbooks for managing AWS infrastructure.

## Overview

This repository contains modular Ansible playbooks for creating and managing AWS resources. Each directory focuses on a specific AWS service and includes dedicated configuration files for easy customization.

## Requirements

- Ansible
- AWS CLI configured with appropriate credentials
- Ansible collections:
  - `amazon.aws`
  - `community.aws`

## Configuration

All playbooks use a consistent configuration pattern with `vars/config.yaml` files containing:
- AWS account settings (profile, region, owner)
- Service-specific settings
- Resource naming and tagging

This allows you to customize your entire environment by editing a single file per service.

### Best Practice

To avoid accidentally committing sensitive information:

1. Copy the config file for your personal use
   ```bash
   cp **/vars/config.yaml **/vars/my-config.yaml
   ```

2. Add it to .gitignore
   ```bash
   echo "**/vars/my-config.yaml" >> .gitignore
   ```

3. Update your playbooks to use your personal config
   ```yaml
   vars_files:
     - vars/my-config.yaml
   ```

This keeps your personal settings (email, custom names, etc.) out of version control while preserving the generic template for others.
