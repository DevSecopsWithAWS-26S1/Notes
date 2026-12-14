* resourcee
    * arguments 
    * attributes 
* provider - AWS/AZURE/GCP 

## Resource syntax :

```
resource "<resourcetype>" "<localname>" {
    arguments

    tags = {

    }
}
```

## Creating the inbound and outbound rules seperately using terraform 

* plan:
```
terraform plan 
```

* auto approve 
```
terraform apply --auto-approve
terraform destroy --auto-approve
```

## varibles :
* string 
* int 
* array 
* boolean 

* syntax:
```
variable "variablename" {
    type = string
    default = 
}
```

# Terraform Variable Types Reference

Terraform enforces type constraints on input variables using **primitive types**, **complex types** (collections and structural types), and **dynamic/special types**.

---

## 1. Primitive Types

Primitive types hold a single, simple value.

### `string`
A sequence of Unicode characters.

```hcl
variable "region" {
  type    = string
  default = "ap-south-1"
}
```

### `number`
Whole integers or floating-point numbers.

```hcl
variable "instance_count" {
  type    = number
  default = 3
}
```

### `bool`
Boolean values (`true` or `false`) used for conditional logic.

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

---

## 2. Collection Types

Collection types group multiple values of the **exact same type**.

### `list(<TYPE>)`
An ordered sequence of items, indexed starting at `0` (e.g., `var.availability_zones[0]`). Duplicates are allowed.

```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["ap-south-1a", "ap-south-1b"]
}
```

### `set(<TYPE>)`
An unordered collection of unique items. Duplicates are automatically removed, and elements cannot be accessed by index.

```hcl
variable "allowed_ports" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

### `map(<TYPE>)`
Key-value pairs where keys are always strings and all values share the same `<TYPE>`.

```hcl
variable "resource_tags" {
  type = map(string)
  default = {
    environment = "production"
    owner       = "devops"
  }
}
```

---

## 3. Structural Types

Structural types group multiple values that can have **different types**.

### `object({ <ATTR> = <TYPE>, ... })`
A map-like structure with fixed attribute names and specific types for each attribute. Supports `optional()` attributes with optional default values.

```hcl
variable "server_config" {
  type = object({
    hostname   = string
    cpu_cores  = number
    public_ip  = optional(bool, false) # Optional, defaults to false
    extra_tags = optional(map(string)) # Optional, defaults to null
  })
  default = {
    hostname  = "app-server-01"
    cpu_cores = 4
  }
}
```

### `tuple([<TYPE>, <TYPE>, ...])`
A list-like structure with a fixed length and a specific type required at each exact position.

```hcl
variable "subnet_rule" {
  type    = tuple([string, number, bool])
  default = ["10.0.1.0/24", 100, true]
}
```

---

## 4. Dynamic & Special Types

### `any`
A placeholder that accepts any type. If used inside a collection (such as `list(any)` or `map(any)`), Terraform requires all elements to convert to a single shared type at runtime.

```hcl
variable "flexible_input" {
  type    = any
  default = "can-be-anything"
}
```

### `null` (Special Value)
Represents the absence of a value. While `null` is not a type itself (you cannot set `type = null`), you can assign `default = null` to any variable type to make it optional when no default value makes sense.

```hcl
variable "custom_vpc_id" {
  type    = string
  default = null
}
```

---

## 5. Nested Types (Combining Types)

Complex types can be nested inside one another to model structured infrastructure configurations, such as `list(object(...))` or `map(list(string))`.

```hcl
variable "security_group_rules" {
  type = list(object({
    port        = number
    protocol    = string
    cidr_blocks = list(string)
  }))
  default = [
    {
      port        = 443
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  ]
}
```


## conditions :
* syntax :
```
condition ? true_val : false_val
```

### Variable defining methods in terraform :
1. default in variables.tf 
2. terrafrom.tfvars 
3. command-line -var="variablename=variablevalue"  -var-file="<pathtovaraiblefile>"
4. Environmental variables ```set/export TF_VAR_<variablename>=<variablevalue>```

### variable precedence :
1. commandline
2. tf.vars
3. env_variables
4. variable default value 

instance_type = "t4.xlarge"
