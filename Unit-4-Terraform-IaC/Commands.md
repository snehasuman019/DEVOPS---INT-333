# Terraform Command Reference – Unit IV

Run `terraform <command> -help` to see options for your installed version.

## Version and help

```bash
terraform version
terraform -help
```

## Initialize a working directory

```bash
terraform init
```

Downloads and initializes required providers and modules for the working directory.

## Format and validate

```bash
terraform fmt
terraform validate
```

## Preview and apply

```bash
terraform plan
terraform apply
```

Review the proposed plan before approving changes. Use `terraform plan -out=tfplan` when you need to save a plan for a later apply, and protect that file appropriately.

## Inspect state and outputs

```bash
terraform show
terraform state list
terraform output
```

State commands can expose sensitive infrastructure details. Do not paste state output publicly.

## Workspaces

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace show
```

## Destroy

```bash
terraform plan -destroy
terraform destroy
```

Destroy removes resources managed by the current configuration/state. Confirm the workspace, account, region, and plan before approving it.

## Local practice without cloud resources

Use the local-only example in `Notes.md` to practice initialization, formatting, validation, and planning without creating billable cloud infrastructure.
