# SQL Server Patch Automation - Setup & Deployment Guide

## Quick Start

### 1. Prerequisites

Before running the playbook, ensure you have:

```bash
# Check Ansible version (requires 2.9+)
ansible --version

# Check Python version (requires 3.6+)
python --version

# Install Windows collection (if not already installed)
ansible-galaxy collection install ansible.windows
```

### 2. Configure Inventory

Edit `inventory.ini` with your SQL Server details:

```ini
[windows_sql_servers]
sqlserver01.example.com ansible_user=domain\username ansible_password=password
sqlserver02.example.com ansible_user=domain\username ansible_password=password

[windows_sql_servers:vars]
ansible_connection=winrm
ansible_port=5985
```

**OR use Ansible Vault for credentials:**

```bash
# Create vault file with credentials
ansible-vault create credentials.yml

# Add to credentials.yml:
# vault_username: domain\username
# vault_password: your_password
```

### 3. Configure Variables

Edit `playbooks/group_vars/windows_sql_servers.yml`:

```yaml
sql_server_instance: "SQLSERVER01"
latest_sql_build: "16.0.4159.5"
patch_installer: "SQLServer2022-KB1234567-x64.exe"
patch_source_path: "\\fileshare\sqlpatches\CU_LATEST"
backup_path: "C:\\SQL_Backup_PrePatch"
mail_host: "mailserver.example.com"
mail_to: "dba-team@example.com"
```

### 4. Test Connection

```bash
# Test WinRM connectivity
ansible all -i inventory.ini -m win_ping

# List inventory
ansible-inventory -i inventory.ini --list
```

### 5. Run Playbook

```bash
# Dry run (check mode)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml --check

# Full execution
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml

# Verbose output
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml -v

# Very verbose (for debugging)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml -vvv
```

---

## Advanced Usage

### Selective Execution (By Tag)

```bash
# Pre-deployment only (assessment & backup)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags pre_deployment

# Patch installation only
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags patch_install

# Post-deployment verification only
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags post_deployment

# Assessment and verification (skip backup & installation)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags "assessment,verification"

# Skip reboots (for testing)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --skip-tags reboot

# Only notifications and reporting
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags reporting
```

### Target Specific Hosts

```bash
# Run on single host
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  -l sqlserver01.example.com

# Run on multiple hosts
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  -l "sqlserver01.example.com,sqlserver02.example.com"

# Run on hosts matching pattern
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  -l "*prod*"
```

### With Vault Credentials

```bash
# Decrypt vault file (will prompt for password)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --ask-vault-pass

# Or use vault password file
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --vault-password-file ~/.ansible/vault_pass
```

---

## Troubleshooting

### WinRM Connection Issues

```bash
# Test WinRM connectivity
ansible all -i inventory.ini -m win_ping -vvv

# Check WinRM listeners
winrm enumerate winrm/config/Listener

# Enable WinRM (on target Windows servers)
Enable-PSRemoting -Force
Set-WSManInstance -ValueSet @{MaxEnvelopeSizekb = "8192"} -Path "WSMan:\localhost\Shell"
```

### Ansible Issues

```bash
# Check Ansible configuration
ansible --version
ansible-config list

# Validate playbook syntax
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml --syntax-check

# Validate inventory
ansible-inventory -i inventory.ini --host sqlserver01.example.com
```

### SQL Server Issues

```bash
# Check SQL Server service status on target
ansible windows_sql_servers -i inventory.ini -m win_service \
  -a "name=MSSQLSERVER state=started"

# Query SQL Server version
ansible windows_sql_servers -i inventory.ini -m win_shell \
  -a "sqlcmd -Q \"SELECT @@VERSION\""
```

---

## Configuration Files Reference

### ansible.cfg
- Global Ansible configuration
- WinRM settings
- Connection timeouts
- Logging configuration

### inventory.ini
- Host definitions
- Group variables
- Credentials (use vault!)
- Connection parameters

### playbooks/sql_patch_automation.yml
- Main playbook
- Role invocation
- Post-tasks (summary)

### playbooks/group_vars/windows_sql_servers.yml
- SQL Server variables
- Patch configuration
- Email settings
- Feature toggles

### roles/sql_patch_deployment/
- Main role directory
- Contains 5 task phases
- Meta, defaults, vars

---

## Best Practices

### Security
✅ Always use Ansible Vault for credentials
✅ Never commit inventory.ini with passwords
✅ Use .gitignore to protect sensitive files
✅ Limit playbook execution to specific hosts
✅ Review changes before running (use --check)

### Execution
✅ Always run --check first (dry run)
✅ Test with --tags before full execution
✅ Monitor execution with -v or -vv
✅ Check ansible.log for debugging
✅ Run during maintenance windows

### Maintenance
✅ Keep track of patch versions applied
✅ Review email notifications for status
✅ Archive backup files after successful patches
✅ Update documentation with lessons learned
✅ Test on dev/test servers first

---

## Example: Full Patch Cycle

```bash
# 1. Validate everything is ready
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml --syntax-check

# 2. Test connectivity
ansible all -i inventory.ini -m win_ping

# 3. Pre-deployment check (assessment only)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml \
  --tags assessment --check

# 4. Full deployment (check mode)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml --check

# 5. Full deployment (actual execution)
ansible-playbook -i inventory.ini playbooks/sql_patch_automation.yml -v

# 6. Verify results
ansible windows_sql_servers -i inventory.ini -m win_shell \
  -a "sqlcmd -Q \"SELECT SERVERPROPERTY('ProductVersion')\""
```

---

## Support

For issues or questions:
1. Check ansible.log for detailed errors
2. Review NAMING_CONVENTIONS.md for tag usage
3. See README.md for troubleshooting section
4. Run with -vvv for maximum verbosity

---

*Last Updated: December 12, 2025*
