## User data : 
* EC2 User Data is a startup script that automatically runs commands when you launch a virtual server in AWS


## Provisioners :
1. file  
2. local-exec
3. remote-exec
![preview](./Images/provisioners.png)

* file :   Copies files or directories from the machine where Terraform is running to the new resource.

```
provisioner "file" {
  source      = "conf/myapp.conf"
  destination = "/etc/myapp.conf"

  connection {
    type     = "ssh"
    user     = "root"
    password = var.root_password
    host     = var.host
  }
}
```
* local-exec : Invokes an executable on the local machine after Terraform creates the resource. 


```
resource "aws_instance" "web" {
  # ...

  provisioner "local-exec" {
    when    = destroy
    command = "echo 'Destroy-time provisioner'"
  }
}
```


* remote-exec : Invokes an executable on the remote resource after Terraform creates the resource.

```
resource "aws_instance" "cluster" {
  count = 3

  # ...
}

resource "terraform_data" "cluster" {
  triggers_replace = aws_instance.cluster[*].id

  connection {
    host = aws_instance.cluster[0].public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "bootstrap-cluster.sh ${join(" ", aws_instance.cluster[*].private_ip)}",
    ]
  }
}
```


* provisioners example :

```
## ec2.tf 
resource "aws_instance" "server1" {
  ami           = "ami-023929f0cc7645514"
  instance_type = "t3.small"

  provisioner "file" {
    source = "./tree.sh"
    destination = "/home/devops/tree.sh"
  }
  
  connection {
    type = "ssh"
    user = "devops"
    password = var.serverpassword
  # private_key = file("./krishna.pem")
    host = self.public_ip
  }
  
  provisioner "local-exec" {
    command = "echo The servers public Ip address is : ${self.public_ip}  private Ip address is ${self.private_ip}"    
  }

  provisioner "remote-exec" {
    inline = [
      "/bin/bash /home/devops/tree.sh"
    ]
  }
  tags = {
    Name = "HelloWorld"
  }
}


```