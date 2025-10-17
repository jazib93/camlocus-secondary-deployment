# Camlocus Secondary Server Deployment

Ansible playbook for deploying and configuring the Camlocus secondary server on Ubuntu.

## Features

- **Web Server**: Apache with PHP 8.3
- **Database**: MySQL/MariaDB with remote access
- **SSL**: Automated Let's Encrypt certificates via Certbot
- **Media Processing**: FFmpeg with optional NVIDIA hardware acceleration
- **Streaming**: NGINX RTMP server for live streaming
- **FTP**: vsftpd with SSL/TLS support
- **Queue Workers**: Supervisor for Laravel queue workers
- **Application**: Automated deployment of Camlocus Laravel app and WebSocket server

## Prerequisites

- Ubuntu 20.04 or 22.04 target server
- Ansible 2.9+ installed on control machine
- SSH access to target server
- Domain names configured for SSL certificates

## Configuration

### Inventory

Edit `inventory/hosts.yml` to specify your target servers.

### Variables

- **group_vars/all.yml**: Global variables
- **group_vars/common-packages-configs.yml**: Common package configurations
- **host_vars/camlocus-secondary-server.yml**: Host-specific variables (encrypted with Ansible Vault)

### Sensitive Data

Sensitive data is encrypted with Ansible Vault. To edit:

```bash
ansible-vault edit host_vars/camlocus-secondary-server.yml
```

To decrypt for viewing:
```bash
ansible-vault decrypt host_vars/camlocus-secondary-server.yml
```

To encrypt again:
```bash
ansible-vault encrypt host_vars/camlocus-secondary-server.yml
```

## Usage

### Run Full Deployment

```bash
cd /Users/macbook/Sites/cam-secondary-deploy-ubuntu
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --ask-vault-pass
```

### Run Specific Roles

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --tags "php,mysql" --ask-vault-pass
```

### Check Mode (Dry Run)

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --check --ask-vault-pass
```

## Roles

| Role | Description |
|------|-------------|
| common | Base system setup and common packages |
| php | PHP 8.3 installation and configuration |
| apache | Apache web server with virtual hosts |
| certbot | Let's Encrypt SSL certificates |
| mysql | MySQL/MariaDB database server |
| phpmyadmin | phpMyAdmin installation |
| nvidia | NVIDIA drivers and CUDA toolkit (optional) |
| ffmpeg | FFmpeg with optional NVENC support |
| imagick | ImageMagick and PHP Imagick extension |
| vsftpd | FTP server with SSL support |
| nginx_rtmp | NGINX RTMP server for streaming |
| camlocus_app | Laravel application deployment |
| websocket_app | WebSocket server deployment |
| cron | Scheduled tasks configuration |
| supervisor | Queue worker management |

## Execution Order

Roles are executed in the following order:
1. common
2. php
3. apache
4. certbot
5. mysql
6. phpmyadmin
7. nvidia
8. ffmpeg
9. imagick
10. vsftpd
11. nginx_rtmp
12. camlocus_app
13. websocket_app
14. cron
15. supervisor

## Customization

### MySQL Connections

To change max connections:
```yaml
# In host_vars or group_vars
mysql_max_connections: 1500
```

### Web Server Group

To override detected web server group:
```yaml
web_server_group: "apache"  # or www-data, httpd
```

### PHP Version

PHP version is set in `roles/php/tasks/main.yml`:
```yaml
php_version: "8.3"
```

## Security

- All sensitive data is encrypted with Ansible Vault
- UFW firewall rules are configured
- SSL certificates are automatically managed
- FTP uses SSL/TLS encryption
- MySQL root password is secured

## Troubleshooting

### View Vault-Encrypted Files
```bash
ansible-vault view host_vars/camlocus-secondary-server.yml
```

### Test Connection
```bash
ansible -i inventory/hosts.yml all -m ping
```

### Verbose Output
```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml -vvv --ask-vault-pass
```

## License

Proprietary - Camlocus

## Author

Jazib Javed (jazibjaved93@gmail.com)

