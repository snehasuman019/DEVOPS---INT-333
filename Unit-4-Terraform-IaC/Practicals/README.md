# Unit IV – Terraform Practicals

The INT333 syllabus includes experiment 14 (Terraform installation and configuration) and experiment 15 (Terraform with Ansible end-to-end automation).

## Practical 14 – Install and Configure Terraform

**Aim:** Set up Terraform and write basic configuration files to provision cloud infrastructure.

Suggested steps:

1. Install Terraform using the official instructions for your OS.
2. Verify with `terraform version`.
3. Create a project directory.
4. Write a small local-only Terraform configuration first.
5. Run `terraform init`, `terraform fmt`, `terraform validate`, and `terraform plan`.
6. For a cloud lab, configure credentials securely and use a minimal resource.
7. Review the plan before applying.
8. Record outputs and clean up resources when finished.

## Practical 15 – Terraform with Ansible for End-to-End Automation

**Aim:** Automate infrastructure provisioning with Terraform and configure it using Ansible.

Suggested phases:

1. Use Terraform to create the required cloud infrastructure.
2. Output the target instance address.
3. Add the instance to an Ansible inventory.
4. Use Ansible to configure the operating system and install required packages.
5. Deploy a simple application.
6. Verify application availability.
7. Destroy lab infrastructure after collecting evidence.

## Suggested local-only first exercise

Create a `main.tf` file:

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "local_file" "lab_note" {
  filename = "terraform-lab.txt"
  content  = "INT333 Terraform practice"
}

output "created_file" {
  value = local_file.lab_note.filename
}
```

Initialize, format, validate, and plan. This example requires the local provider and creates a file rather than a cloud resource. Review the plan before applying.

## Evidence to record

- Terraform version.
- Configuration files.
- Provider initialization output.
- Format and validation result.
- Plan output (redact sensitive details).
- Apply result and verification.
- Cleanup result.
- For experiment 15, the Ansible inventory and application verification.
