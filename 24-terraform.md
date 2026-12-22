## for_each 
* incount we used list to loop the values 
* for_each we use set or map for loop the values 


### set :

```
variable "environments" {
  type    = set(string)
  default = ["dev", "staging", "prod", "dev"] # Duplicate "dev" is ignored
}

resource "aws_s3_bucket" "buckets" {
  for_each = var.environments
  bucket   = "my-app-${each.value}"
}

```

### map :

```
variable "instance_sizes" {
  type = map(string)
  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}

resource "aws_instance" "web" {
  for_each      = var.instance_sizes
  instance_type = each.value

  tags = {
    Environment = each.key
  }
}

```

### dynamic :
* a dynamic block is a loop used inside a single resource to repeat a smaller sub-section (a nested block) over and over, so you don't have to copy and paste it.

```
variable "ingress_ports" {
  type = map(object({
    port        = number
    description = string
  }))
  default = {
    http  = { port = 80, description = "Allow HTTP" }
    https = { port = 443, description = "Allow HTTPS" }
    ssh   = { port = 22, description = "Allow SSH" }
  }
}

resource "aws_security_group" "web_sg" {
  name = "web-server-sg"

  # Generates an "ingress { ... }" block for each item in var.ingress_ports
  dynamic "ingress" {
    for_each = var.ingress_ports

    content {
      description = "${ingress.key}: ${ingress.value.description}"
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}

```