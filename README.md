
# Linux Server Administration & Security Hardening Lab

## Project Overview

Designed and configured a virtualized Ubuntu Server environment to develop practical experience in Linux systems administration, identity and access management, network security, and server hardening.

The lab simulates a small business with three departments: IT, Human Resources, and Finance.

## Technologies Used

- Ubuntu Server 24.04 LTS
- Oracle VirtualBox
- Linux Command Line
- OpenSSH
- UFW Firewall
- LVM Storage Management
- Windows PowerShell

## Lab Environment

| Component | Configuration |
|---|---|
| Hostname | linux01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| RAM | 4 GB |
| CPU | 2 vCPUs |
| Storage | 30 GB |
| Network | VirtualBox NAT |
| IPv4 Address | 10.0.2.15/24 |

## Implementation

### 1. Server Deployment and Patch Management

- Installed Ubuntu Server in VirtualBox.
- Verified hostname, network interfaces, kernel, and storage configuration.
- Updated system packages and applied available security patches.

### 2. User and Group Administration

Created six simulated employee accounts across three departmental security groups.

| Department | Group | Users |
|---|---|---|
| Information Technology | it | ituser1, ituser2 |
| Human Resources | hr | hruser1, hruser2 |
| Finance | finance | finuser1, finuser2 |

### 3. File Permissions and Access Control

- Created department-specific directories under `/srv/company/`.
- Configured group ownership and permissions using `chown` and `chmod`.
- Applied setgid permissions to inherit departmental group ownership.
- Verified authorized access and blocked unauthorized cross-department access.

### 4. SSH Remote Administration

- Installed and configured OpenSSH Server.
- Configured NAT port forwarding from Windows to Ubuntu using localhost port 2222.
- Established remote access using Windows PowerShell.
- Configured ED25519 SSH key-based authentication.

### 5. SSH Security Hardening

Implemented the following SSH security settings:

| Setting | Configuration |
|---|---|
| Root Login | Disabled |
| Password Authentication | Disabled |
| Keyboard-Interactive Authentication | Disabled |
| Public Key Authentication | Enabled |
| Authorized SSH User | ndavis |

### 6. Firewall Configuration

Configured UFW firewall rules to:

- Deny incoming traffic by default.
- Allow outgoing traffic.
- Permit SSH traffic on TCP port 22.
- Enable firewall protection at system startup.

### 7. System Monitoring

- Reviewed listening network ports using `ss`.
- Reviewed SSH service and authentication logs using `journalctl`.
- Validated effective SSH security settings.

## Security Validation

| Test | Result |
|---|---|
| Authorized departmental file access | Passed |
| Unauthorized cross-department access | Blocked |
| Remote SSH connection | Passed |
| SSH key authentication | Verify final login test |
| Password-based SSH authentication | Verify final rejection test |
| UFW firewall activation | Passed |

## Key Skills Demonstrated

- Linux Systems Administration
- Identity and Access Management
- Role-Based Access Control
- File and Directory Permissions
- SSH Security Hardening
- Network Security
- Firewall Administration
- Patch Management
- System Monitoring
- Technical Troubleshooting
  

## Implementation Screenshots

### System Configuration
![System Configuration](screenshots/01-system-configuration.png)

### System Updates
![System Updates](screenshots/02-system-updates.png)

### Departmental Security Groups
![Security Groups](screenshots/03-department-security-groups.png)

### User and Group Management
![User Management](screenshots/04-user-and-group-management.png)

### Directory Permissions
![Directory Permissions](screenshots/05-department-directory-permissions.png)

### Access Control Validation
![Access Control](screenshots/06-access-control-validation.png)

### OpenSSH Service
![OpenSSH Status](screenshots/07-openssh-service-status.png)

### SSH Key Authentication
![SSH Authentication](screenshots/10-ssh-key-authentication.png)

### SSH Security Hardening
![SSH Hardening](screenshots/11-ssh-security-hardening.png)

### Firewall Configuration
![Firewall Configuration](screenshots/12-firewall-configuration.png)

### Service and Security Monitoring
![Security Monitoring](screenshots/13-service-and-security-monitoring.png)

## Conclusion

This project strengthened my understanding of Linux administration and defensive security through hands-on implementation and validation of access controls, secure remote administration, and server security policies.

## Author

**Nicholas Davis**

Information Technology Student | Florida A&M University

[Portfolio](https://nicholas4916.github.io/) | [LinkedIn](https://www.linkedin.com/in/nicholas-davis3/)
