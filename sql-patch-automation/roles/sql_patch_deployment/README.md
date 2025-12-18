# sql_patch_deployment.

## Role Description

This role automates SQL Server Cumulative Update (CU) patching with comprehensive pre-deployment assessment, backup, installation, and post-deployment validation.

## Role Tasks

### Phase 1: Pre-Deployment Assessment
- Query current SQL Server build version
- Evaluate if patch installation is required
- Display version comparison results

### Phase 2: Pre-Deployment Preparation
- Create database backup destination directory
- Execute system database backup procedure
- Initiate pre-deployment system reboot

### Phase 3: Patch Installation
- Create patch installation staging directory
- Copy patch media from central repository
- Execute SQL Server cumulative update installation
- Initiate post-installation system reboot

### Phase 4: Post-Deployment Verification
- Query SQL Server version post-installation
- Validate patch installation success status
- Display post-deployment verification results

### Phase 5: Notification & Reporting
- Send patch deployment status email notification

## Required Variables

```yaml
sql_server_instance: "SQLSERVER01"          # SQL instance name
latest_sql_build: "16.0.4159.5"             # Target patch version
patch_installer: "SQLServer2022-KB1234567-x64.exe"  # Patch filename
patch_source_path: "\\fileshare\sqlpatches\CU_LATEST"  # Patch repo
patch_dest_path: "C:\\SQL_Patch"            # Local patch destination
backup_path: "C:\\SQL_Backup_PrePatch"      # Backup directory
```

## Optional Variables

```yaml
mail_host: "localhost"                      # SMTP server
mail_port: 25                               # SMTP port
mail_from: "ansible@company.com"            # Sender email
mail_to: "dba-team@company.com"             # Recipient email
reboot_timeout: 1800                        # Reboot timeout (seconds)
```

## Tags

### Primary Phase Tags
- `pre_deployment` - Pre-deployment assessment & preparation phases
- `patch_install` - Patch installation phase
- `post_deployment` - Post-deployment verification phase
- `reporting` - Notification & reporting phase

### Secondary Activity Tags
- `assessment` - Version assessment tasks
- `preparation` - Backup and reboot tasks
- `installation` - Patch installation tasks
- `verification` - Version verification tasks
- `notification` - Email notification tasks

### Tertiary Specific Tags
- `validate` - Input validation
- `version_check` - Version query operations
- `backup` - Database backup operations
- `staging` - Directory preparation
- `transfer` - File transfer operations
- `execute` - Script execution
- `reboot` - System restart operations
- `email` - Email operations
- `always` - Always execute
- `always` - Always execute

## Example Usage

```yaml
- name: SQL Server Patch Automation
  hosts: windows_sql_servers
  roles:
    - role: sql_patch_deployment
      tags: [always]
```

## Task Files

This role uses modular task files for better organization:

| File | Phase | Purpose |
|------|-------|---------|
| `pre_deployment_assessment.yml` | 1 | Pre-deployment version assessment and evaluation |
| `pre_deployment_preparation.yml` | 2 | Database backup and reboot preparation |
| `patch_installation.yml` | 3 | Patch staging, transfer, and installation |
| `post_deployment_verification.yml` | 4 | Version verification and validation |
| `notification_reporting.yml` | 5 | Email notification and status reporting |

## Windows Requirements

- Windows Server 2016 or later
- PowerShell 5.1+
- Ansible Windows collection 1.14+
- SQL Server 2016 or newer
