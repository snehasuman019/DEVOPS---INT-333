# Unit VI – Advanced Ansible Practicals

This page supports practical experiments 12 and 13 from the supplied INT333 syllabus.

## Practical 12 – Write and Execute Ansible Playbooks

**Aim:** Create playbooks to automate package installation and service configuration.

1. Prepare a working inventory with authorized lab hosts.
2. Write a YAML playbook.
3. Use Ansible modules for package and service management.
4. Run a syntax check.
5. Run check mode where supported.
6. Execute the playbook.
7. Verify the package and service state on the managed host.

Example command sequence:

```bash
ansible-inventory -i inventory.ini --graph
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml
```

## Practical 13 – Deploy Applications Using Ansible with AWS

**Aim:** Use Ansible to provision and deploy a sample web application on an AWS EC2 instance.

1. Prepare an authorized EC2 lab instance.
2. Configure a restrictive security group.
3. Store the SSH key securely.
4. Add the instance to Ansible inventory.
5. Test connectivity.
6. Write and run the deployment playbook.
7. Verify the application through an approved HTTP endpoint.
8. Clean up resources and confirm no lab infrastructure remains.

See [AWS Deployment Lab](../AWS-Deployment/README.md).

## Additional advanced exercises

- Create a role for web-server installation.
- Use a handler to reload a service after configuration changes.
- Use variables to select package names.
- Gather and display facts.
- Add a `vars_prompt` input.
- Use tags to run selected tasks.
- Use blocks with `rescue` and `always`.

## Practical record

Include aim, requirements, inventory, playbook, commands, syntax-check output, execution output, verification, screenshots, result, and security precautions. Redact all credentials and private host information.
