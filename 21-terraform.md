# Terraform :
* What is terraform ?
    * Terraform infraprovisioning tool.
    * IAC - infrastructure as a code tool.
* Why we use this ?
    * To automate the infra using code.

* resource - anything you want to create : EC2
    * arguments  - inputs  
    * attributes - outputs 
* provider - Where you want to create the resource : AWS 

## Architecture & Lab setup:

![preview](./Images/t1.png)

### Install terraform :
* Refer here for installation - https://developer.hashicorp.com/terraform/install
* on window :
```
winget install -e --id Hashicorp.Terraform

terraform --version
```
### Install AWS CLI :
* Refer here for installation - https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
* on windows :
```
winget install -e --id Amazon.AWSCLI

aws --version
```

### setup iam user :
* Go to AWS console >> IAM >> IAM users >> Create User >>
    * provider username 
    * attach policies directly 
    * Under permission policies >> Select AdministratorAccess 
    * Create User 
* Generate access key & secret key :
    * click on the IAM user created  >> Security Credentials >>
        * Under Access key >> create access key >> Unser Use case >> select CLI >> confirm i understand >> next  >> create access key 




### AWS configure :
* run ```aws configure``` on commandprompt or mobaxterm 
* provide access key , secret key , region , outformat none 
* ```aws s3 ls``` - list the buckets


## EC2 setup using terraform :
* provider.tf - provider configuration 
* resource.tf - ec2.tf  - resource configuration
* terraform init  - install all required provider plugins 

* provider.tf :
* setup access key & secret as env variables :
```
export AWS_ACCESS_KEY_ID="********************"
export AWS_SECRET_ACCESS_KEY="*******************************"
export AWS_REGION="ap-southeast-2"
```
* provider.tf

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
  region = "ap-southeast-2"
}

```
* ec2.tf :
```
resource "aws_instance" "example" {
  ami           = "ami-023929f0cc7645514"
  instance_type = "t3.micro"

  tags = {
    Name = "HelloWorld"
  }
}

```

* Terraform initialize :
```
terraform init 
```
* validate the syntax :
```
terraform validate 
```
* resource creation :
```
terraform apply 
```
* resource deletion:
```
terraform destroy 
```

## EC2 & SG setup using terraform :

* ec2.tf
```
resource "aws_instance" "example" {
  ami           = "ami-023929f0cc7645514"
  instance_type = "t3.micro"
  vpc_security_group_ids = [aws_security_group.allow_tls.id]

  tags = {
    Name = "HelloWorld"
  }
}
```
* sg.tf 
```
resource "aws_security_group" "allow_tls" {
  name        = "allow_tls"
  description = "Allow TLS inbound traffic and all outbound traffic"

  tags = {
    Name = "allow_tls"
  }


    egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
  }

    ingress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
  }

}
```