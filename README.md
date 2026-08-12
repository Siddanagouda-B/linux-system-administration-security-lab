# Linux System Administration & Security Lab

## Overview
A hands-on Linux administration and security lab focused on basic system administration, permissions, networking, and troubleshooting.

## Objectives
- Practice Linux command-line operations
- Manage users and groups
- Work with file and directory permissions
- Verify network configuration and connectivity
- Troubleshoot basic system and network issues

## Topics Practiced

### 1. User Management
Examples of tasks practiced:
```bash
whoami
id
sudo adduser testuser
sudo passwd testuser
```

### 2. File Permissions
```bash
ls -l
chmod 640 example.txt
chown user:user example.txt
```

### 3. Linux Networking
```bash
ip addr
ip route
ping 8.8.8.8
ss -tuln
```

### 4. Troubleshooting
Basic troubleshooting workflow:
1. Check the current user and permissions.
2. Check IP configuration.
3. Check routing.
4. Test connectivity.
5. Check listening services.
6. Document the issue and resolution.

## Skills Demonstrated
- Linux command line
- User and permission management
- Basic network troubleshooting
- System administration
- Security fundamentals

> Note: Commands are documented as lab examples. Results should be reproduced in your own Linux/VM environment.
