## terrafrom state :
* Store the Terraform state file in an S3 bucket using backend configuration.
* terraform.tfstate stores the details of all the resources created after terraform apply. It is the local copy of the resources.
* Store the Terraform state in S3 so that multiple users can use and work with the same state file.
* Implement state locking to prevent multiple users from modifying the state file at the same time. The user who starts the Terraform operation first gets the lock.
* Enable S3 versioning to protect the state file from corruption or accidental deletion.

![preview](./Images/terraformstate.png)

* Youl will be seeing the beow error , if someone using the terraform state file and it is locker . To unlock get the lockid from the below output error: ```terraform force-unlock <lockid> ```
```
Error: Error acquiring the state lock

Lock Info:
  ID:        8f3a2c1b-4d5e-6f7a-8b9c-0d1e2f3a4b5c
  Path:      my-terraform-state-bucket/env/prod/terraform.tfstate
  Operation: OperationTypeApply
  Who:       user@host

```


### locals :

# Terraform `locals` Explained Simply

In simple words, **`locals` in Terraform are like private, internal variables used to store computed or reusable values inside a module**, whereas `variables.tf` (`variable` blocks) are input parameters passed in from the outside.

---

## Key Rules: `locals` vs. `variables.tf`

* **Interpolation is supported in `locals` (not in `variables.tf`):** In `variables.tf`, `default` values must be plain, static literals (like `"prod"`). Inside a `locals` block, you can freely combine variables, resource attributes, and data sources using string interpolation (`"${var.env}-${var.app}"`).
* **Functions are supported in `locals`:** You can run Terraform built-in functions (such as `lower()`, `merge()`, `format()`, `concat()`, or `timestamp()`) inside `locals` to transform data once and reuse the clean result everywhere.
* **Internal only (cannot be overridden externally):** Unlike input variables—which users can change via `.tfvars` files or `-var` CLI flags—local values are fixed inside the module's code.
* **Defined as plural, referenced as singular:** You declare values inside a `locals { ... }` block, and access them using `local.<NAME>`.

---

## Quick Comparison

| Feature | `variables.tf` (`variable`) | `locals.tf` (`locals`) |
| :--- | :--- | :--- |
| **Purpose** | External inputs passed into a module | Internal computed or reusable values |
| **String Interpolation (`${...}`)** | ❌ Not allowed in `default` values | ✅ Supported |
| **Built-in Functions (`lower()`, `merge()`)** | ❌ Not allowed in `default` values | ✅ Supported |
| **Overridable via CLI / `.tfvars`** | ✅ Yes | ❌ No |

---

## Example: Using Interpolation and Functions in `locals`

```sh
# variables.tf (Static inputs only — no interpolation or functions allowed)
variable "env" {
  type    = string
  default = "PROD"
}

variable "common_tags" {
  type    = map(string)
  default = { Owner = "DevOps" }
}

# locals.tf (Supports interpolation + built-in functions)
locals {
  # Uses interpolation + lower() function
  bucket_name = "\${lower(var.env)}-app-state-bucket"

  # Uses merge() function + interpolation
  all_tags = merge(var.common_tags, {
    Environment = lower(var.env)
    Name        = "\${lower(var.env)}-stack"
  })
}

# main.tf (Reusing the local values with singular "local.")
resource "aws_s3_bucket" "state" {
  bucket = local.bucket_name
  tags   = local.all_tags
}
```
