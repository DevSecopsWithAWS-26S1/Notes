## terraform modules :
* terraform modules are for reusability 
* We write module and that can used by anyone so that no repetetion in the code 

```
module "ec2_instance" {
  source  = "terraform-aws-modules/ec2-instance/aws"

  name = "single-instance"

  instance_type = "t3.micro"
  key_name      = "user1"
  monitoring    = true
  subnet_id     = "subnet-eddcdzz4"

  tags = {
    Terraform   = "true"
    Environment = "dev"
  }
}

```

## Naming conventions:
* https://www.terraform-best-practices.com/naming
* Always use ```_``` for resource names 
* Dont use Upper case 
* security_group_ids 
* Include argument count / for_each inside resource or data source block as the first argument at the top and separate by newline after it.
* Include argument tags, if supported by resource, as the last real argument, following by depends_on and lifecycle, if necessary. All of these should be separated by a single empty line.
```
depends_on = [aws_internet_gateway.this]
``` 
* When using conditions in an argumentcount / for_each prefer boolean values instead of using length or other expressions.
```
resource "aws_nat_gateway" "that" {    # Best
  count = var.create_public_subnets ? 1 : 0
}

resource "aws_nat_gateway" "this" {    # Good
  count = length(var.public_subnets) > 0 ? 1 : 0
}
```
* Use ```-``` where it will be redable to humans 
* _ : - 