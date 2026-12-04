# Ansible Inventory and Commands – Unit V

## 1. Inventory basics

Inventory identifies the managed hosts and groups.

Example `inventory.ini` (documentation-only IP addresses; replace with your lab hosts):

```ini
[web]
web1 ansible_host=192.0.2.10
web2 ansible_host=192.0.2.11

[all:vars]
ansible_user=ubuntu
```

For real environments, avoid hardcoding secrets in inventory. Use SSH keys, an approved secret manager, or Ansible Vault.

## 2. Verify installation

```bash
ansible --version
ansible-playbook --version
```

## 3. Inspect inventory

```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
```

## 4. Test connectivity

```bash
ansible all -i inventory.ini -m ping
```

Ansible's ping module validates Ansible connectivity and target-side Python availability; it does not send ICMP echo requests.

## 5. Run ad-hoc tasks

```bash
ansible web -i inventory.ini -m command -a "hostname"
ansible web -i inventory.ini -m setup
```

Use `command` for simple commands. Prefer dedicated Ansible modules for package, file, user, and service management.

## 6. Help

```bash
ansible --help
ansible-doc -l
ansible-doc ping
```

## 7. Security

- Limit SSH access to authorized lab nodes.
- Use key-based authentication where appropriate.
- Protect private keys and inventory secrets.
- Use least-privilege privilege escalation.
- Do not commit passwords or tokens.
