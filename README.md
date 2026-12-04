# DEVOPS - INT333: Advanced Configuration Management

A structured learning and practical-work repository for **INT333 – DevOps Advanced Configuration Management**. This repository follows the course syllabus and brings together unit-wise notes, commands, configuration examples, hands-on exercises, and deployment workflows using **Puppet, Nagios, Terraform, and Ansible**.

> **Purpose:** Learn how to automate infrastructure configuration, monitor systems continuously, provision cloud resources as code, and automate application deployment.

---

## Course Overview

Configuration management and Infrastructure as Code (IaC) are essential DevOps practices. They help teams provision consistent environments, automate repetitive administration tasks, reduce configuration drift, and operate reliable infrastructure.

This course progresses from configuration-management fundamentals to advanced automation and cloud deployment:

- **Puppet** – automate and enforce system configuration.
- **Nagios** – monitor hosts, services, and infrastructure health.
- **Terraform** – provision and manage infrastructure using declarative configuration.
- **Ansible** – automate configuration, orchestration, and application deployment.

## Course Outcomes

On successful completion of this course, learners should be able to:

| Outcome | Description |
|---|---|
| CO1 | Understand the basics of Puppet. |
| CO2 | Demonstrate configuration management skills using Puppet. |
| CO3 | Learn how to install and configure Nagios for continuous monitoring. |
| CO4 | Understand and implement infrastructure automation using Terraform. |
| CO5 | Describe the fundamentals of Ansible and its installation process. |
| CO6 | Construct Ansible playbooks to automate multiple system administration tasks. |

The complete unit-wise syllabus, all 15 practical experiments, and the prescribed references are documented in [SYLLABUS.md](SYLLABUS.md).

---

## Syllabus and Unit-wise Contents

### Unit I – Puppet Basics

**Focus:** Configuration-management fundamentals and Puppet architecture.

- Introduction to configuration management and its need in DevOps.
- Push-based and pull-based configuration-management models.
- Introduction to Puppet, its features, and use cases.
- Puppet components and architecture.
- Puppet Server / Master and Agent.
- Manifests, templates, files, Certificate Authority (CA), and Facter.
- Installing Puppet and understanding its basic workflow.
- Developing and testing Puppet configurations in an isolated environment.

**What you should be able to do:** Explain Puppet's architecture, set up a basic environment, and write and apply simple manifests.

### Unit II – Advanced Puppet

**Focus:** Managing infrastructure through reusable Puppet configurations.

- Puppet configuration and resource management.
- Managing packages and services.
- Writing and organizing manifests.
- Modules, classes, and functions.
- Monitoring and managing web servers.
- Configuration of load-balanced clusters and scaling concepts.
- Agent–Master communication and connection management.
- Dynamic configuration.
- Extending Puppet with custom functions.
- Puppet command-line interface (CLI).
- Using puppet apply to apply manifests.

**What you should be able to do:** Build reusable Puppet modules and manifests and automate common server-configuration tasks.

### Unit III – Nagios Monitoring

**Focus:** Continuous monitoring of hosts, services, and applications.

- Continuous monitoring concepts and benefits.
- Nagios features, architecture, and plugins.
- Understanding soft states and hard states.
- Nagios installation using package managers or from source.
- Installation prerequisites and web-server configuration.
- Nagios command-line tools.
- Monitoring web servers and services.
- Managing hosts and services through the Nagios web interface.
- Scheduling downtimes and adding comments.
- Viewing host, service, and monitoring information.
- Deploying and monitoring a simple web application.

**What you should be able to do:** Install Nagios, configure host and service checks, interpret monitoring states, and manage monitoring through its web interface.

### Unit IV – Terraform and Infrastructure as Code (IaC)

**Focus:** Declarative infrastructure provisioning and cloud resource management.

- Introduction to Infrastructure as Code.
- Benefits, principles, and use cases of Terraform.
- Terraform architecture and workflow.
- Installing and configuring Terraform.
- Terraform configuration files and core syntax.
- Cloud-provider integration:
  - Amazon Web Services (AWS)
  - Microsoft Azure
  - Google Cloud Platform (GCP)
- Resources, providers, and resource dependencies.
- Terraform state and state management.
- Modules and workspaces.
- Using Terraform with Ansible.
- Best practices, security, and safe infrastructure management.

**What you should be able to do:** Write Terraform configurations, understand plans and state, and provision cloud infrastructure in a controlled and repeatable way.

### Unit V – Ansible Basics

**Focus:** Agentless automation and configuration management with Ansible.

- Introduction to configuration management.
- What Ansible is and how it works.
- Ansible in modern infrastructure and DevOps.
- Ansible and Red Hat.
- Ansible architecture and components.
- Moving from shell scripts to Ansible automation.
- Installing and configuring Ansible.
- Creating and managing inventories.
- Introduction to Vagrant and its use in development environments.

**What you should be able to do:** Set up Ansible, define managed hosts in an inventory, and execute basic automation tasks.

### Unit VI – Advanced Ansible

**Focus:** Reusable automation, playbooks, and cloud application deployment.

- Ansible roles and command-line usage.
- Playbooks and practical playbook examples.
- Handlers and task execution.
- Environment variables.
- Variables, facts, and prompts.
- Tags and blocks.
- Organizing automation with reusable roles.
- Ansible-based application deployment on AWS.

**What you should be able to do:** Develop structured playbooks and roles, use variables and handlers, and automate an application deployment workflow on AWS.

---

## Practical Experiments

The course syllabus specifies 15 practical experiments:

1. Install and configure a virtualization platform using Oracle VirtualBox; import Puppet and Ansible learning VMs.
2. Install Puppet on a virtual machine and perform basic configuration tasks.
3. Create and apply Puppet manifests to manage system resources.
4. Create and deploy custom Puppet modules in a simulated environment.
5. Configure Puppet Master and Agent communication and certificate exchange.
6. Use Facter and templates for dynamic resource management with Puppet.
7. Install Nagios Core on CentOS/Ubuntu and configure basic host and service monitoring.
8. Create and integrate custom Bash or Python Nagios plugins.
9. Monitor Apache/Nginx web-server status, services, and logs using Nagios.
10. Manage hosts, services, comments, and alerts through the Nagios web interface.
11. Install Ansible, create inventories, and run basic ad-hoc commands.
12. Write and execute Ansible playbooks for package installation and service configuration.
13. Deploy a sample web application to an AWS EC2 instance using Ansible.
14. Install Terraform and provision cloud infrastructure using basic configuration files.
15. Combine Terraform and Ansible for end-to-end infrastructure provisioning and configuration.

See [SYLLABUS.md](SYLLABUS.md) for the full experiment descriptions and reference books.

---

## Repository Structure

The repository is organized by the six syllabus units. Each unit will contain its notes, commands, configuration examples, and practical exercises.

\`\`\`text
DEVOPS---INT-333/
│
├── README.md
│
├── Unit-1-Puppet-Basics/
│   ├── Notes.md
│   ├── Architecture.md
│   ├── Installation.md
│   ├── Commands.md
│   └── Practicals/
│
├── Unit-2-Advanced-Puppet/
│   ├── Notes.md
│   ├── Manifests-and-Resources.md
│   ├── Modules-Classes-and-Functions.md
│   ├── Commands.md
│   └── Practicals/
│
├── Unit-3-Nagios-Monitoring/
│   ├── Notes.md
│   ├── Architecture.md
│   ├── Installation-and-Configuration.md
│   ├── Monitoring-Hosts-and-Services.md
│   └── Practicals/
│
├── Unit-4-Terraform-IaC/
│   ├── Notes.md
│   ├── Architecture-and-Workflow.md
│   ├── Commands.md
│   ├── State-Modules-and-Workspaces.md
│   ├── Cloud-Provisioning/
│   └── Practicals/
│
├── Unit-5-Ansible-Basics/
│   ├── Notes.md
│   ├── Architecture.md
│   ├── Installation.md
│   ├── Inventory.md
│   └── Practicals/
│
└── Unit-6-Advanced-Ansible/
    ├── Notes.md
    ├── Playbooks.md
    ├── Roles-and-Handlers.md
    ├── Variables-Facts-and-Tags.md
    ├── AWS-Deployment/
    └── Practicals/
\`\`\`

*The unit folders contain the study notes and practical guides. Additional lab evidence and environment-specific walkthroughs can be added as the course progresses.*

## Unit Study Guides

| Unit | Main topic | Study notes | Practical guide |
|---|---|---|---|
| I | Puppet Basics | [Notes](Unit-1-Puppet-Basics/Notes.md) | [Practicals](Unit-1-Puppet-Basics/Practicals/README.md) |
| II | Advanced Puppet | [Notes](Unit-2-Advanced-Puppet/Notes.md) | [Practicals](Unit-2-Advanced-Puppet/Practicals/README.md) |
| III | Nagios Monitoring | [Notes](Unit-3-Nagios-Monitoring/Notes.md) | [Practicals](Unit-3-Nagios-Monitoring/Practicals/README.md) |
| IV | Infrastructure as Code with Terraform | [Notes](Unit-4-Terraform-IaC/Notes.md) | [Practicals](Unit-4-Terraform-IaC/Practicals/README.md) |
| V | Introduction to Ansible | [Notes](Unit-5-Ansible-Basics/Notes.md) | [Practicals](Unit-5-Ansible-Basics/Practicals/README.md) |
| VI | Advanced Ansible | [Notes](Unit-6-Advanced-Ansible/Notes.md) | [Practicals](Unit-6-Advanced-Ansible/Practicals/README.md) |

Additional references:
- [Puppet architecture](Unit-1-Puppet-Basics/Architecture.md)
- [Puppet installation](Unit-1-Puppet-Basics/Installation.md)
- [Nagios installation and configuration](Unit-3-Nagios-Monitoring/Installation-and-Configuration.md)
- [Terraform commands](Unit-4-Terraform-IaC/Commands.md)
- [Ansible inventory and commands](Unit-5-Ansible-Basics/Inventory-and-Commands.md)
- [Advanced Ansible playbook examples](Unit-6-Advanced-Ansible/Playbooks.md)
- [Ansible AWS deployment lab](Unit-6-Advanced-Ansible/AWS-Deployment/README.md)

---

## Tools and Technologies

| Tool | Role in this course |
|---|---|
| Puppet | Configuration management |
| Nagios | Infrastructure and service monitoring |
| Terraform | Infrastructure as Code and provisioning |
| Ansible | Configuration management and deployment automation |
| AWS | Cloud infrastructure and application deployment |
| Linux | Server administration and automation environment |
| Git and GitHub | Version control and documentation |

---

## Suggested Learning Workflow

1. Read the unit notes and understand the concepts.
2. Review the architecture and important commands.
3. Set up the required tool or lab environment.
4. Perform the practical exercises step by step.
5. Verify the expected output and document issues or fixes.
6. Revise the key concepts and commands before assessments.

## Lab and Security Notes

- Prefer virtual machines or isolated lab environments for experiments.
- Check operating-system and tool-version compatibility before installation.
- Never commit passwords, private keys, access tokens, cloud credentials, or sensitive inventory data.
- Use least-privilege IAM permissions when working with AWS or other cloud providers.
- Review Terraform plans before applying infrastructure changes.
- Clean up cloud resources after practical exercises to avoid unnecessary charges.
- Treat sample configurations as learning examples; review them before using them in production.

## How to Use This Repository

Start with **Unit I – Puppet Basics** and proceed in syllabus order. Each unit is intended to become a self-contained reference with theory, commands, configuration examples, and practical work.

## Contribution and Improvements

This is a learning repository. Notes, corrections, additional examples, and improvements can be added as the course progresses. Keep contributions organized under the relevant unit and include clear steps and expected results for practical exercises.

---

**Course:** INT333 – DevOps Advanced Configuration Management  
**Repository:** [DEVOPS---INT-333](https://github.com/snehasuman019/DEVOPS---INT-333)  
**Maintainer:** [snehasuman019](https://github.com/snehasuman019)
