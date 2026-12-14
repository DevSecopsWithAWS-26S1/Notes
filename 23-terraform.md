## Recap :
* IAC - Infraprovidioning tool 
* provider  - AWS 
* resource 
    * arguments - inputs 
    * atribites - outputs 

* Lab setup 
    * Terraform 
    * Aws cli 
        * aws configure : IAM user - Accesskey / secret key 

* terraform init 
* terraform validate 
* terraform plan -out <filename>
* terraform apply 
* terraform destroy 
* terrform apply --auto-approve 

* Varables 
* Variable precedence 
    * command line -var="varname=varvalue"/--varfile=<pathtothefile>
    * terraform.tfvars variable = "variablevalue"
    * environment variables set/export TF_VAR_<variablename>="Variablevalue"
    * default in variables.tf 
        ```
        variable "variablename"{
            type = string
            default = variablevalue
        }
        ```

* conditions
    * expression/condition ? true_value : false_value

## output : 
* Use outputs to expose module data
* Syntax :
```
output "outputname" {
    description = ""
    value = ""
}
```


## Loops :
* Loops are used to create multiple resources by using a collection

1. count 
2. for_each
3. dynamic 

### count :
* count.index - it starts with 0 and increments with +1 evrytime it loops
* routes in aws 
    * zone.id 
    * type - A 
    * ttl = 1 
    *  <__________>.krishna26s1.online : expense-frontend.krishna26s1.online
    * privateip :  expense-frontend.krishna26s1.online >>> expense-frontend
