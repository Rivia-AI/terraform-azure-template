# Terraform Azure [MODULE_NAME] Module

![Terraform Validation and Security Scan](https://github.com/Rivia-AI/terraform-azure-[MODULE_NAME]/workflows/Terraform%20Validation%20and%20Security%20Scan/badge.svg)
![CIS Azure](https://img.shields.io/badge/CIS%20Azure-compliant-brightgreen)
![Terraform](https://img.shields.io/badge/terraform-validated-blue)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## Description

[Describe what this module does]

## Usage

```hcl
module "[module_name]" {
  source  = "github.com/Rivia-AI/terraform-azure-[MODULE_NAME]"
  version = "~> 1.0"

  # Add your variables here
}
```

## Examples

See the [examples](./examples/) directory for usage examples.

## Requirements

| Name | Version |
|------|---------|
| terraform | >= 1.0 |
| azurerm | >= 3.0 |

## Providers

| Name | Version |
|------|---------|
| azurerm | >= 3.0 |

## Resources

| Name | Type |
|------|------|
| azurerm_[resource].[name] | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| [variable_name] | [Description] | `[type]` | `[default]` | [yes/no] |

## Outputs

| Name | Description |
|------|-------------|
| [output_name] | [Description] |

## Versioning

This module follows [Semantic Versioning](https://semver.org/). See [CHANGELOG.md](./CHANGELOG.md) for version history.

## License

This module is licensed under a Commercial Subscription License. Upon completion of
your first annual subscription contract, you are granted perpetual rights to use
this module within your organization. You may not resell or publicly share this
module. See the [LICENSE](LICENSE) file for complete terms and conditions.

## Contributing

Contributions welcome! Please ensure:
- Code follows Terraform best practices
- All tests pass
- Documentation is updated
- CHANGELOG.md is updated

