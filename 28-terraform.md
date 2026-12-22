## Multi environments : 
1. terraform workspace 
2. tfvars 
3. repos 

### terraform workspace :
* terraform.workspace = dev/prod/uat
* terrafrom workspace new <workspacename>  - create new workspace 
* terraform workspace list  - workspace list 
* deafault workspace will be by default 

```
Subcommands:
    delete    Delete a workspace
    list      List Workspaces
    new       Create a new workspace
    select    Select a workspace
    show      Show the name of the current workspace

```

#### Advantages :
* No duplication of code 
* Worspace manages the terraformstate itself in the environment wise segregation

#### Disadvantages :
* Chances of human erros runing the code from wrong workspace 
* No code isolation 
* Blast radius is high 

### tfvars 

* By using tfvars we can segrarate the environments using seperate folder 
* point to environment using below command 
```
terraform init -backend-config="./dev/backend.tf"
```

```
terraform init -reconfigure -backend-config="./prod/backend.tf"
```
* pass var file withrespect to the environment

```
terraform apply -var-file="./prod/prod.tfvars"
```
#### Advantages :
* terraform state segregated with respect to environment 
* variables segregated with respect to environment 
* No duplication of code 

### Disadvantages:
* Chances of human erros runing the code with wrong tfvars  
* No code isolation for environment 


* Implememt this tf vard with CI/CD tools :
    * provide option to slect environment. backend script takes care of configuring backend s3 pointing to environment and tfvar file related to environment
        * dev
        * prod 

### Repos :

* Maintain seperate repo for each environment 

#### Disadvantage:
* Code duplication

#### Advantages :
* Env segregation
* state file segregation
* code Isolation


