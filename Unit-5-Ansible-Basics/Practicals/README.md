# Unit V – Ansible Basic Practicals

This page supports practical experiment 11 in the supplied syllabus: install Ansible, create inventory files, and use basic ad-hoc commands. The playbook exercise in experiment 12 is expanded in Unit VI.

## Practical 11 – Install and Configure Ansible

**Aim:** Set up Ansible, create inventory files, and use basic ad-hoc commands.

### Procedure

1. Prepare a supported Linux control node (Linux VM or WSL environment).
2. Install Ansible following the official documentation.
3. Verify `ansible --version`.
4. Prepare one or more authorized Linux managed nodes.
5. Configure SSH connectivity.
6. Create an INI inventory.
7. Inspect the inventory using `ansible-inventory`.
8. Test with the Ansible ping module.
9. Run a hostname command against the managed host.

### Example inventory

```ini
[web]
web1 ansible_host=192.0.2.10
```

Replace the example address with the actual address of your lab VM.

### Example commands

```bash
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ping
ansible web -i inventory.ini -m command -a "hostname"
```

## Ansible with Vagrant – guided extension

1. Install Vagrant and a supported virtualization provider.
2. Initialize and start a Linux VM.
3. Confirm SSH access.
4. Add the VM to an Ansible inventory.
5. Run the ping module and a basic command.

## Evidence

Record the Ansible version, inventory, connectivity output, ad-hoc command output, VM details, and any troubleshooting steps. Redact host secrets and private information.
