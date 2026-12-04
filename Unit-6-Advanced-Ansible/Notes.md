# Unit VI – Advanced Ansible

This unit follows the INT333 syllabus: Ansible roles and command-line usage, playbook structure, writing and running playbooks with `ansible-playbook`, real-world playbook examples, handlers, environment variables, variables, facts, prompts, tags, blocks, and Ansible with AWS for application deployment.

## 1. Ansible Roles

A role is a reusable structure for organizing related automation content. Roles can contain tasks, handlers, variables, defaults, files, templates, and metadata.

Typical role structure:

```text
roles/
└── webserver/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── vars/
    │   └── main.yml
    └── meta/
        └── main.yml
```

Role directory purposes:

- `tasks`: tasks executed by the role.
- `handlers`: actions triggered by notifications.
- `defaults`: low-precedence default variables.
- `vars`: role variables.
- `files`: static files.
- `templates`: Jinja2 templates.
- `meta`: role metadata and dependencies.

## 2. Ansible Command-Line Usage

Useful commands:

```bash
ansible --version
ansible-playbook --version
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible-playbook -i inventory.ini site.yml --list-tasks
```

Check mode attempts to preview changes, but not every module supports full check-mode behavior. Always review results.

## 3. Playbook Structure

A playbook is a YAML file containing one or more plays. A play maps tasks to a set of hosts.

Example:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run it:

```bash
ansible-playbook -i inventory.ini webserver.yml
```

## 4. Handlers

Handlers are tasks that run when notified by another task. They are commonly used to restart or reload a service only when its configuration changes.

```yaml
tasks:
  - name: Deploy Nginx configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

## 5. Environment Variables

Environment variables can be passed to tasks when a program needs environment-specific settings.

```yaml
- name: Run application command with environment
  ansible.builtin.command: /usr/local/bin/my-app-check
  environment:
    APP_ENV: staging
```

Avoid putting passwords, tokens, or secret values directly in playbooks or shell history. Use Ansible Vault or an approved secrets manager.

## 6. Variables

Variables make playbooks reusable.

```yaml
---
- name: Install a web server
  hosts: web
  become: true
  vars:
    web_package: nginx

  tasks:
    - name: Install web package
      ansible.builtin.package:
        name: "{{ web_package }}"
        state: present
```

Variables can be defined in playbooks, inventory, group variables, host variables, role defaults, and other supported sources. Ansible has a precedence system; avoid defining the same variable in many places without a clear reason.

## 7. Facts

Facts are system information gathered from managed nodes, such as OS family, hostname, memory, and network details.

Gather facts by default in most plays, or explicitly:

```yaml
- name: Gather managed host facts
  hosts: all
  tasks:
    - name: Display operating system
      ansible.builtin.debug:
        var: ansible_facts['distribution']
```

Ad-hoc fact gathering:

```bash
ansible all -i inventory.ini -m setup
```

## 8. Prompts

Playbooks can prompt for non-secret runtime input using `vars_prompt`.

```yaml
---
- name: Prompt example
  hosts: localhost
  connection: local
  gather_facts: false

  vars_prompt:
    - name: deployment_environment
      prompt: "Enter deployment environment"
      private: false

  tasks:
    - name: Show selected environment
      ansible.builtin.debug:
        var: deployment_environment
```

For sensitive input, use `private: true` and follow secure secret-handling practices. Do not store secrets in source control.

## 9. Tags

Tags allow selected tasks or plays to be run selectively.

```yaml
tasks:
  - name: Install packages
    ansible.builtin.package:
      name: nginx
      state: present
    tags:
      - install
```

Run only the tagged task:

```bash
ansible-playbook -i inventory.ini site.yml --tags install
```

## 10. Blocks

Blocks group tasks and can apply shared settings or error handling.

```yaml
tasks:
  - name: Configure web server
    become: true
    block:
      - name: Install Nginx
        ansible.builtin.package:
          name: nginx
          state: present

      - name: Start Nginx
        ansible.builtin.service:
          name: nginx
          state: started
    rescue:
      - name: Report configuration failure
        ansible.builtin.debug:
          msg: "The web-server configuration block failed."
    always:
      - name: Finish block
        ansible.builtin.debug:
          msg: "Configuration block completed."
```

## 11. Real-world playbook example

A basic web-server deployment playbook can install a package, deploy a page, and ensure the service is running. Use a lab VM and confirm package/service names for its OS.

```yaml
---
- name: Deploy a simple web page
  hosts: web
  become: true

  vars:
    page_title: "INT333 Ansible Lab"

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy index page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>{{ page_title }}</h1>"

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

## 12. Ansible with AWS for Application Deployment

A typical AWS deployment workflow includes:

1. Provision an EC2 instance and network/security resources (often with Terraform or approved AWS tooling).
2. Restrict inbound access to required ports and trusted source addresses.
3. Configure SSH access securely.
4. Add the instance to an Ansible inventory.
5. Use Ansible to install runtime dependencies and application packages.
6. Deploy application configuration and files.
7. Start and verify the application service.
8. Monitor the service and collect evidence.
9. Stop or destroy lab resources when no longer needed.

Ansible can configure AWS resources through supported collections and modules, but credentials and permissions must be configured securely.

## 13. Security best practices

- Use least-privilege SSH and cloud permissions.
- Store secrets with Ansible Vault or an approved secrets manager.
- Do not commit private keys, tokens, or passwords.
- Restrict AWS security-group ingress.
- Review playbooks before execution.
- Use check mode and syntax checks where supported.
- Test changes on disposable hosts before production.

## 14. Quick Revision Questions

1. What is an Ansible role and why is it useful?
2. Explain the structure of a playbook.
3. What is a handler? Give an example.
4. How are environment variables passed to tasks?
5. Explain variables and facts in Ansible.
6. What is `vars_prompt`?
7. How do tags help execute selected tasks?
8. What is the purpose of blocks, rescue, and always?
9. Explain a real-world web-server deployment playbook.
10. Describe the steps for deploying an application to AWS using Ansible.

**Next:** [Playbook examples](Playbooks.md) · [AWS deployment lab](AWS-Deployment/README.md) · [Practicals](Practicals/README.md)
