# SQL Server Patch Automation

## Table of Contents
1. [Overview](#overview)
2. [Pre-Deployment Checklist](#pre-deployment-checklist)
3. [Deployment Steps](#deployment-steps)
4. [Troubleshooting](#troubleshooting)

---

## Overview

This repository automates **SQL Server Cumulative Update (CU) patching** on Windows SQL Server instances with end-to-end validation and notifications.

### Features
- **Pre-Deployment Assessment** - Version checking and compatibility validation
- **Automated Backup** - System database backup before patching
- **Patch Installation** - Automated patch installation with rollback capability
- **Post-Deployment Verification** - Version verification after installation
- **Notification & Reporting** - Automated status reporting to DBA teams
- **Reboot Management** - Coordinated server reboots with configurable timeouts

### Architecture
- **Single Role** (`sql_patch_deployment`) - Handles all patching operations
- **Windows Module Support** - Full Ansible Windows module integration
- **Idempotent Design** - Safe to run multiple times without side effects

### Playbook
- **`playbooks/sql_patch_automation.yml`** - Main deployment playbook

---

## Pre-Deployment Checklist

### 1. Target Server Requirements

**Operating System:**
- Windows Server 2016 or later
- SQL Server 2016 or newer

**Prerequisites:**
- PowerShell 5.1 or higher
- Ansible 2.9+ (on control node)
- Network access to SQL Server instance
- Credentials with local admin rights on target host

### 2. Obtain Patch Files

Download the SQL Server Cumulative Update:
- Visit: https://support.microsoft.com/en-us/topic/sql-server-releases-and-updates-5dd8ab4d-d485-0200-68c4-78b893b53331
- Example: `SQLServer2022-KB1234567-x64.exe`

### 3. Prepare Patch Repository

Place patches on a network share accessible from target hosts:
```
\\fileshare\sqlpatches\CU_LATEST\SQLServer2022-KB1234567-x64.exe
```

---

## Deployment Steps

### 1. Configure Variables

Edit `playbooks/group_vars/windows_sql_servers.yml`:
```yaml
sql_server_instance: "SQLSERVER01"
latest_sql_build: "16.0.4159.5"
patch_installer: "SQLServer2022-KB1234567-x64.exe"
```

### 2. Run Playbook

```bash
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml
```

### 3. Monitor Execution

Watch for:
- Pre-deployment version validation
- Database backup completion
- Server reboots
- Post-deployment version verification
- Email notification delivery

---

## Troubleshooting

### Patch Installation Fails

**Issue:** Patch installer exits with error code

**Solution:**
1. Verify patch file integrity and compatibility
2. Check SQL Server version requirements
3. Review Windows Update history for pending updates
4. Ensure sufficient disk space (min 10GB recommended)

### Backup Fails

**Issue:** Database backup cannot complete

**Solution:**
1. Verify backup path exists and has write permissions
2. Check SQL Server service is running
3. Ensure sufficient disk space on backup destination
4. Verify no exclusive locks on system databases

### Email Notifications Not Sent

**Issue:** Patch status email fails to send

**Solution:**
1. Verify SMTP server is reachable from target host
2. Check SMTP port configuration (default: 25)
3. Verify sender/recipient email addresses
4. Enable network relay settings on SMTP server

---

## Tags

Available tags for selective execution:

### Primary Tags (Phases)
- `pre_deployment` - Pre-deployment assessment & preparation
- `patch_install` - Patch installation phase
- `post_deployment` - Post-deployment verification
- `reporting` - Notification & reporting phase

### Secondary Tags (Activities)
- `assessment` - Version assessment
- `preparation` - Backup and reboot
- `installation` - Patch installation
- `verification` - Version verification
- `notification` - Email notifications

**Examples:**
```bash
# Run only pre-deployment phase
ansible-playbook playbooks/sql_patch_automation.yml --tags pre_deployment

# Run assessment and verification
ansible-playbook playbooks/sql_patch_automation.yml --tags "assessment,verification"

# Run patch installation with all dependencies
ansible-playbook playbooks/sql_patch_automation.yml --tags "pre_deployment,patch_install,post_deployment"

# Skip reboot operations
ansible-playbook playbooks/sql_patch_automation.yml --skip-tags reboot
```

---

## Support

For issues or questions, contact the DBA automation team.
