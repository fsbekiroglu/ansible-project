# Ansible Server Configuration Automation

## Project Overview

This is a hands-on Ansible project that automates Linux server configuration and Nginx management on Ubuntu and CentOS servers.

The main goal of this project is to learn Ansible and create reusable, modular, and idempotent automation.

## Technologies Used

- Ansible
- YAML
- Jinja2
- Linux (Ubuntu & CentOS)
- Nginx
- SSH
- Git & GitHub

## Features

- Inventory and host-specific variables
- Package cache management
- Automated directory creation
- Nginx installation and service management
- Dynamic configuration using Jinja2 templates
- Nginx configuration validation
- Service reload using handlers
- Ansible roles
- Conditional tasks and loops

## Project Structure

```text
ansible-project/
├── ansible.cfg
├── inventory.ini
├── host_vars/
│   ├── CentOS.yml
│   └── Ubuntu.yml
├── playbook/
│   └── site.yml
├── roles/
│   ├── common/
│   └── nginx/
├── site_before_roles.yml
└── README.md
```

## Ansible Roles

### Common Role

- Updates the package cache based on the operating system.
- Creates the required directories.
- Manages directory permissions.

### Nginx Role

- Installs Nginx.
- Starts and enables the Nginx service.
- Deploys dynamic configuration files using Jinja2.
- Validates the Nginx configuration.
- Uses a handler to reload Nginx when the configuration changes.

## Prerequisites

- Ansible installed on the control node
- Ubuntu and CentOS servers
- SSH connectivity
- Python installed on managed nodes
- Sudo permissions

## Usage

Check connectivity:

```bash
ansible webservers -m ping
```

Check playbook syntax:

```bash
ansible-playbook playbook/site.yml --syntax-check
```

Run the playbook:

```bash
ansible-playbook playbook/site.yml
```

## Verification

Check the Nginx configuration:

```bash
sudo nginx -t
```

Test the HTTP response on Ubuntu:

```bash
curl http://localhost:8081
```

Test the HTTP response on CentOS:

```bash
curl http://localhost:8082
```

## Learning Outcomes

During this project, I gained practical experience with Ansible inventory, playbooks, variables, facts, loops, conditions, Jinja2 templates, handlers, roles, and troubleshooting.

I also learned how to automate Linux server configuration and organize automation tasks using reusable Ansible roles..