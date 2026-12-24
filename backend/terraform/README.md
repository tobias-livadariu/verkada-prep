# Terraform and infrastructure workflows

Terraform expresses desired infrastructure in configuration. A provider talks to an API. A resource manages an object, while a data source reads information. Modules group reusable configurations behind inputs and outputs. State binds resource addresses in code to real objects.

## Follow a change

1. `terraform init` configures the working directory and installs required providers and modules.
2. `terraform fmt` formats configuration, and `terraform validate` checks it for internal consistency.
3. `terraform plan` shows the proposed operations for a configuration and environment. Read replacement and deletion lines carefully.
4. A reviewed apply executes those operations. A subsequent plan helps show whether the environment matches the configuration. Changes outside Terraform can produce drift.

A shared backend stores state remotely. With a backend that supports locking, concurrent state writers are serialized. State can contain sensitive values, so restrict access and keep it out of source control. An internal workflow can add PR plans, approval, policy checks, and audit history. Grace mentioned an internal Terraform cloud-like effort. Verkada's public GovCloud article separately describes an OpenTofu workflow for that deployment. [Terraform workflow](https://developer.hashicorp.com/terraform/intro/core-workflow) · [State locking](https://developer.hashicorp.com/terraform/language/state/locking) · [GovCloud engineering write-up](https://www.verkada.com/ca/blog/behind-the-scenes-of-building-a-government-grade-product/)

## Local exercise

The built-in `terraform_data` resource lets you practice without a cloud account. In a scratch directory, save this as `main.tf`.

```hcl
resource "terraform_data" "visitor_demo" {
  input = "workflow-preview-v1"
  triggers_replace = "v1"
}
```

Run `terraform init`, `terraform fmt`, `terraform validate`, and `terraform plan`. Apply locally, change `input`, and inspect the new plan. Then change `triggers_replace` and explain why that plan shows replacement. [terraform_data reference](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
