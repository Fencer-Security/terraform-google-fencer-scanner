## terraform-google-fencer-scanner

This Terraform module gives [Fencer](https://www.fencer.dev) the GCP access that configuration scanning
requires. The access is read-only and least-privilege. The module does these steps:

- It enables the required APIs.
- It creates a custom project role with the read-only permissions that Fencer needs.
- It creates a `fencer-scanner` service account and binds it to that role.
- By default, it makes a JSON key that you upload into Fencer.

The Fencer GCP connection wizard shows the same steps as manual console steps. Apply this module instead
of the console steps.

### Usage

```hcl
module "fencer_scanner" {
  source  = "Fencer-Security/fencer-scanner/google"
  version = "~> 1.0"

  project_id = "my-project-id"
}

# Decode and upload the JSON key into Fencer:
#   terraform output -raw service_account_key | base64 --decode > fencer-scanner-key.json
output "service_account_key" {
  value     = module.fencer_scanner.service_account_key
  sensitive = true
}
```

After `terraform apply`, upload the decoded JSON key into the GCP connection form in Fencer.

### Use from Pulumi

Pulumi uses this module directly. You do not rewrite it. Add the module to your project. Then create the
generated `Module` component. This works in TypeScript, Python, Go, or YAML.

```bash
pulumi package add terraform-module Fencer-Security/fencer-scanner/google 1.0.0 fencerscanner
```

```ts
import * as fencerscanner from "@pulumi/fencerscanner";

const scanner = new fencerscanner.Module("fencer-scanner", {
  project_id: "my-project-id",
});

export const serviceAccountKey = scanner.service_account_key;
```

The inputs and outputs are the same as the module variables and outputs below.

### What gets created

- The Google APIs the scanner needs, enabled on the project (`iam`, `cloudasset`, `cloudresourcemanager`,
  `serviceusage`; optionally `accesscontextmanager`).
- A custom project role (`FencerScannerRole`) with the read-only permissions Fencer needs (the exact list
  lives in [`role_permissions.txt`](./role_permissions.txt)).
- A `fencer-scanner` service account, bound to the custom role.
- A service-account JSON key (unless `create_key = false`).

Fencer generates `role_permissions.txt` from its single source of truth. The console instructions, this
module, and the CLI setup script all come from that source, so they always match. Do not edit the file by
hand.

Container and registry scanning (Artifact Registry, GKE) needs no more configuration. The base role
already has those permissions.

> **Security note:** When `create_key` is on, Terraform writes the service-account private key into
> Terraform state. Use a secure, encrypted remote backend. Treat the state as sensitive. To manage the key
> out of band, set `create_key = false`.

### Custom permissions

By default, the custom role uses the Fencer permission list (`role_permissions.txt`). You can control
exactly what Fencer can read. For example, you can keep Fencer out of your registries and GKE clusters.
To do this, set `override_permissions`. It replaces the full list. You use the default list or your own
list, not a mix. This module grants **only** the custom role (no `roles/viewer`), so your list is the
full access.

```hcl
module "fencer_scanner" {
  source  = "Fencer-Security/fencer-scanner/google"
  version = "~> 1.0"

  project_id = "my-project-id"

  # Start from role_permissions.txt, drop what you don't want, pass the result here.
  override_permissions = split("\n", trimspace(file("${path.module}/my-fencer-permissions.txt")))
}
```

> **Note:** When you override the list, you must keep it aligned with what Fencer needs. If you remove
> permissions, scans can have gaps.

### Inputs

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | :---: |
| `project_id` | GCP project to grant scanning access to. | `string` | n/a | yes |
| `service_account_id` | Account ID of the service account Fencer authenticates as. | `string` | `"fencer-scanner"` | no |
| `custom_role_id` | ID of the custom project role. | `string` | `"FencerScannerRole"` | no |
| `override_permissions` | Full permission list to use instead of Fencer's default custom-role list. | `list(string)` | `null` | no |
| `enable_apis` | Enable the required Google APIs on the project. | `bool` | `true` | no |
| `enable_access_context_manager` | Also enable the Access Context Manager API. | `bool` | `false` | no |
| `create_key` | Create a service-account JSON key to upload into Fencer. | `bool` | `true` | no |

### Outputs

| Name | Description |
| --- | --- |
| `service_account_email` | Email of the created service account. |
| `service_account_key` | Base64-encoded JSON key (sensitive). Decode it and upload it into Fencer. |
| `project_id` | The project the service account was created in. |

### Requirements

- Terraform `>= 1.5`
- Google provider `>= 5.0`

### License

[MIT](./LICENSE)
