# Unit V – Introduction to Ansible

This unit follows the INT333 syllabus: Ansible and configuration management, how Ansible works, modern infrastructure management, Ansible and Red Hat, architecture, moving from shell scripts to Ansible, installation, inventory files, and Ansible with Vagrant.

## 1. Introduction to Ansible

Ansible is an automation tool used for configuration management, application deployment, orchestration, and repetitive system-administration tasks. It commonly connects to Linux hosts over SSH and does not require a continuously running agent on each managed host.

Ansible automation is usually written in YAML playbooks.

## 2. Configuration Management with Ansible

Ansible can automate tasks such as:

- Installing and updating packages.
- Creating users and directories.
- Managing configuration files.
- Starting, stopping, and enabling services.
- Deploying application files.
- Applying repeatable configuration across multiple hosts.

## 3. How Ansible Works

1. The administrator runs Ansible from a control node.
2. Ansible reads inventory to identify target hosts.
3. It loads variables, modules, and (for playbooks) tasks.
4. It connects to managed nodes, commonly through SSH for Linux.
5. It executes the required modules/tasks.
6. It reports the results to the control node.

Ansible is often described as agentless because managed Linux nodes generally do not need a persistent Ansible agent. They do need suitable connectivity, credentials, and runtime prerequisites for the modules being used.

## 4. Modern Infrastructure Management

Modern infrastructure may contain physical servers, virtual machines, cloud instances, containers, and services distributed across multiple environments.

Automation helps teams:

- Standardize configuration.
- Reduce manual work.
- Apply changes consistently.
- Rebuild environments.
- Coordinate deployments.
- Document operational procedures as code.

## 5. Ansible and Red Hat

Red Hat acquired Ansible and supports Ansible-related automation products and services. Ansible Core is the open-source automation engine; enterprise automation offerings add platform capabilities for organizations.

For learning, distinguish the open-source command-line tools from enterprise platform features.

## 6. Ansible Architecture

| Component | Role |
|---|---|
| Control node | Machine where Ansible commands are run |
| Managed node | Target machine being automated |
| Inventory | Defines managed hosts and groups |
| Modules | Units of work executed on managed nodes |
| Tasks | Individual automation actions |
| Playbook | YAML file defining plays and tasks |
| Plugins | Extend Ansible behavior |
| Roles | Reusable structure for organizing automation content |
| Collections | Distributable packages of modules, plugins, and roles |

Architecture:

```text
Administrator
     |
     v
Control Node (Ansible)
     |
     +---- Inventory
     +---- Playbooks / Tasks
     +---- Modules / Plugins
     |
     | SSH (typical Linux connection)
     v
Managed Nodes
  +---------+  +---------+
  | Host A  |  | Host B  |
  +---------+  +---------+
```

## 7. From Shell Scripts to Ansible

A shell script often describes a sequence of commands. Ansible playbooks describe desired tasks using modules.

| Shell script | Ansible |
|---|---|
| Imperative sequence of commands | Task-based automation |
| Often needs custom checks for repeat runs | Many modules are designed to be idempotent |
| Logic and error handling written manually | Modules provide structured results |
| Host targeting often scripted | Inventory provides host/group targeting |
| Reuse may rely on shell functions | Roles and collections support reuse |

Ansible modules are generally preferred over raw shell commands when a suitable module exists.

## 8. Installing Ansible

Ansible is commonly installed on a supported Linux control node or through a supported Python environment. Exact steps depend on OS, Python version, and Ansible release.

Use the official installation guide: https://docs.ansible.com/ansible/latest/installation_guide/

Verify:

```bash
ansible --version
ansible-playbook --version
```

On Windows, Ansible is generally run from a Linux environment such as WSL or a Linux VM rather than as a native Windows control node. Windows can be managed as a target using supported connection methods and prerequisites.

## 9. Inventory File

Inventory defines the hosts and groups Ansible manages.

INI example:

```ini
[web]
web1 ansible_host=192.0.2.10
web2 ansible_host=192.0.2.11

[db]
db1 ansible_host=192.0.2.20
```

The addresses above are documentation-only examples from the TEST-NET range; replace them with addresses of your own lab machines.

YAML inventory example:

```yaml
all:
  children:
    web:
      hosts:
        web1:
          ansible_host: 192.0.2.10
```

Check inventory:

```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
```

## 10. Ad-hoc Commands

Ad-hoc commands run a single task without creating a playbook.

Examples (replace inventory and target group with your lab values):

```bash
ansible all -i inventory.ini -m ping
ansible web -i inventory.ini -m command -a "hostname"
ansible all -i inventory.ini -m setup
```

The Ansible `ping` module checks Ansible connectivity and Python availability; it is not the same as the ICMP ping utility.

## 11. Ansible with Vagrant

Vagrant can create and manage reproducible development virtual machines. It can be used with a virtualization provider such as VirtualBox.

A common learning workflow:

1. Install Vagrant and a supported virtualization provider.
2. Create a Vagrant project.
3. Initialize a suitable base box.
4. Start the VM.
5. Identify the VM's network/SSH details.
6. Add it to an Ansible inventory or use the Vagrant-generated inventory integration.
7. Run a basic Ansible task against the VM.

Check the current Vagrant and Ansible documentation for compatible versions and provider setup.

## 12. Quick Revision Questions

1. What is Ansible and where is it commonly used?
2. Explain the control node and managed node.
3. Why is Ansible called agentless?
4. What is an inventory file?
5. Differentiate modules, tasks, and playbooks.
6. Compare shell scripts and Ansible playbooks.
7. What is an ad-hoc command?
8. What is the role of Red Hat in Ansible?
9. How can Vagrant support an Ansible lab?
10. Explain Ansible's basic execution workflow.

**Next:** [Inventory and commands](Inventory-and-Commands.md) · [Practicals](Practicals/README.md)
