# Ansible with AWS – Application Deployment Lab

This guide supports the INT333 syllabus topic and practical experiment 13: use Ansible to provision and deploy a sample web application on an AWS EC2 instance.

> **Cost and security warning:** EC2, EBS, public IPv4, data transfer, and related AWS resources may incur charges. Use a small lab environment, restrict network access, review costs, and terminate resources when finished. Never commit AWS credentials or private SSH keys.

## 1. Architecture

```text
Administrator / Control Node
          |
          | SSH
          v
       AWS EC2
          |
      Ansible tasks
          |
  +-------+--------+
  | Install runtime|
  | Deploy app     |
  | Start service  |
  +----------------+
          |
       HTTP test
```

Infrastructure may be provisioned separately with Terraform. Ansible then configures the guest operating system and deploys the application.

## 2. Prerequisites

- AWS account with authorized, least-privilege access.
- EC2 instance running a supported Linux distribution.
- Network path from the Ansible control node to the instance.
- SSH key stored securely on the control node.
- Ansible installed on a supported Linux control node.
- Security group allowing SSH only from a trusted source; allow application traffic only when required for the lab.

## 3. Inventory example

Create `inventory.ini`:

```ini
[web]
ec2-lab ansible_host=YOUR_EC2_PUBLIC_IP ansible_user=ubuntu
```

Use the correct default username for the selected AMI. Do not put private-key contents or passwords in this file.

## 4. Verify access

```bash
ansible web -i inventory.ini -m ping --private-key /secure/path/lab-key.pem
```

Ensure the private key file permissions are appropriately restricted. Use your environment's approved key path.

## 5. Deploy a basic web page

Example playbook for an Ubuntu-based EC2 instance:

```yaml
---
- name: Deploy a simple web page
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy application landing page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <html>
            <body>
              <h1>INT333 – Ansible AWS Deployment</h1>
              <p>Application deployed through Ansible.</p>
            </body>
          </html>

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run syntax check and playbook:

```bash
ansible-playbook -i inventory.ini deploy.yml --syntax-check
ansible-playbook -i inventory.ini deploy.yml --private-key /secure/path/lab-key.pem
```

This example assumes Ubuntu and an AMI where Nginx is available through APT. For other distributions, use the appropriate package module/provider and paths.

## 6. Verify deployment

From an authorized client, open the instance's HTTP endpoint or run an HTTP request against the configured address. Do not expose more ports than the lab requires.

## 7. Cleanup

- Terminate the EC2 instance if it is no longer needed.
- Remove unused EBS volumes and other lab resources.
- Remove temporary security-group rules.
- Protect or securely delete temporary key material according to your organization's policy.
- Check the AWS billing console for remaining resources.

## 8. Evidence

Record the AMI/OS, instance configuration (no secrets), inventory with public IP redacted if needed, Ansible command, successful task output, browser/HTTP verification, and cleanup confirmation.
