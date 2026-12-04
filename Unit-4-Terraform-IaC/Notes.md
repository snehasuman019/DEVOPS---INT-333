# Unit IV – Infrastructure as Code with Terraform

This unit follows the INT333 syllabus: Terraform introduction, benefits and use cases, architecture and workflow, installation, configuration files, provisioning on AWS/Azure/GCP, resources and dependencies, state, modules and workspaces, Terraform with Ansible, best practices, and security.

## 1. Infrastructure as Code

Infrastructure as Code (IaC) is the practice of defining infrastructure using machine-readable configuration files. Instead of manually creating every resource, teams describe the desired infrastructure and use automation tools to provision and manage it.

Examples of infrastructure resources include:

- Virtual machines.
- Networks and subnets.
- Firewalls and security groups.
- Storage.
- Databases.
- Load balancers.
- DNS records.

### Benefits

- Repeatable infrastructure creation.
- Version-controlled changes.
- Reduced manual configuration errors.
- Easier environment replication.
- Reviewable infrastructure changes.
- Support for automation and collaboration.

## 2. What is Terraform?

Terraform is an Infrastructure as Code tool that uses declarative configuration to manage infrastructure through provider plugins. Configuration is commonly written in HashiCorp Configuration Language (HCL).

Terraform can manage resources across many providers, including AWS, Azure, and Google Cloud Platform. The exact resources supported depend on the provider.

## 3. Benefits and Use Cases

- Provisioning cloud infrastructure.
- Creating repeatable development, testing, and production environments.
- Managing network and compute resources.
- Reviewing infrastructure changes before applying them.
- Reusing configurations through modules.
- Coordinating infrastructure provisioning with configuration tools such as Ansible.

## 4. Terraform Architecture

Key concepts:

| Component | Role |
|---|---|
| Terraform CLI | Reads configuration and runs Terraform commands |
| Configuration files | Describe the desired infrastructure |
| Provider | Plugin that communicates with a platform or service |
| Resource | Infrastructure object managed by Terraform |
| Data source | Reads information about existing infrastructure |
| State | Records Terraform's mapping of configuration to real objects |
| Module | Reusable collection of Terraform configuration |
| Backend | Stores state locally or remotely |

## 5. Terraform Workflow

The common workflow is:

1. **Write:** Create or edit configuration files.
2. **Initialize:** Run `terraform init` to initialize the working directory and providers.
3. **Format:** Run `terraform fmt` to format configuration.
4. **Validate:** Run `terraform validate` to check configuration syntax and internal consistency.
5. **Plan:** Run `terraform plan` to preview proposed changes.
6. **Apply:** Run `terraform apply` to execute approved changes.
7. **Inspect:** Review state and outputs.
8. **Destroy:** Use `terraform destroy` only when intentionally removing managed resources.

## 6. Installing Terraform

Install Terraform using the official HashiCorp installation instructions for your operating system. Verify:

```bash
terraform version
terraform -help
```

Keep track of the installed version and use a version constraint appropriate for the project.

## 7. Terraform Configuration Files

Terraform configuration commonly uses `.tf` files.

Important blocks:

- `terraform`: Terraform settings and required providers.
- `provider`: Provider configuration.
- `resource`: Infrastructure to create or manage.
- `data`: Existing information to read.
- `variable`: Inputs.
- `output`: Values to display after apply.

Example local-only configuration (does not create cloud resources):

```hcl
terraform {
  required_version = ">= 1.5.0"
}

variable "project_name" {
  type    = string
  default = "int333-lab"
}

output "project_name" {
  value = var.project_name
}
```

Initialize and validate:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

## 8. Provisioning on AWS, Azure, and GCP

Terraform uses provider plugins to communicate with cloud platforms.

- **AWS provider:** manages supported AWS resources.
- **Azure provider:** manages supported Azure resources.
- **Google provider:** manages supported Google Cloud resources.

The general pattern is to configure the provider, declare resources, authenticate securely, initialize the provider, review a plan, and apply it.

Cloud resources can incur charges. Start with a minimal lab, review costs and permissions, and destroy resources when they are no longer needed. Never commit credentials or state files containing secrets.

## 9. Resources and Dependencies

Resources describe infrastructure objects. Terraform builds a dependency graph to determine a safe order of operations.

An explicit dependency can be declared using `depends_on`, but references between resources usually create implicit dependencies.

Example concept:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Created by Terraform"
}
```

This local example demonstrates a resource without provisioning cloud infrastructure.

## 10. Terraform State

State records Terraform's understanding of managed infrastructure and maps resource addresses in configuration to real resource objects.

Important points:

- State is important for planning and managing updates.
- Do not manually edit state unless following a documented recovery procedure.
- Use remote state and locking where appropriate for team workflows.
- Restrict access to state because it may contain sensitive values.
- Back up state and protect it with encryption and access controls.

## 11. Modules and Workspaces

### Modules

A module is a collection of Terraform configuration files used together. The root module is the working directory from which Terraform is run. Child modules help organize reusable infrastructure patterns.

Typical structure:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Workspaces

Workspaces provide separate state instances for a configuration. They can be useful for simple environment separation, but they are not a substitute for a complete environment isolation and access-control strategy.

Commands:

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace show
```

## 12. Terraform with Ansible

Terraform and Ansible serve complementary roles:

- Terraform provisions infrastructure such as networks, instances, and security rules.
- Ansible configures operating systems, installs packages, deploys application files, and manages services.

Typical workflow:

1. Terraform provisions the VM and network.
2. Terraform outputs the connection information.
3. Ansible inventory is populated with the target host.
4. Ansible connects to the host and configures it.
5. The application is verified.

Avoid storing SSH private keys or cloud credentials in source control.

## 13. Best Practices and Security

- Keep configuration in version control.
- Pin provider and tool versions appropriately.
- Run `fmt`, `validate`, and `plan` before applying.
- Review plans carefully.
- Use least-privilege cloud permissions.
- Store secrets in an approved secret manager or environment-based credential mechanism.
- Protect state and remote backends.
- Avoid committing `.tfstate`, credentials, and private keys.
- Use modules to reduce duplication.
- Separate environments and access permissions appropriately.
- Clean up lab resources to prevent unexpected charges.

## 14. Quick Revision Questions

1. Define Infrastructure as Code.
2. What is Terraform and what is a provider?
3. Explain the Terraform workflow.
4. Differentiate a resource and a data source.
5. What is Terraform state and why must it be protected?
6. Explain modules and workspaces.
7. How does Terraform determine resource dependencies?
8. Compare Terraform and Ansible.
9. List security best practices for Terraform.
10. Why should a plan be reviewed before apply?

**Next:** [Terraform practicals](Practicals/README.md) · [Commands](Commands.md)
