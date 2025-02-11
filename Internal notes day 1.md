![](images/IMG-111355.png)
Terraform is managing the entire lifecycle of the infrastructure. 
Terrafrom config is immatuable. Meaning if config is changed, it needs to be destroyed and rebuilt
including destroying and rebuilding

Ansible is useful to change existing infrastructure

Declarative is defining the final state of our infrastructure
Imperative is talking about and adding to states 

![](images/IMG-111405.png)

Research what Idempotent is in this context
Look into configuration drift and why it is useful for making sure config remains the same

![](images/IMG-111410.png)

![](images/IMG-111415.png)
![](images/IMG-111419.png)
![](images/IMG-111422.png)
terraform will destroy everything in your config file (.tf)
![](images/IMG-111441.png)

![](images/IMG-111448.png)
terraform init
![](images/IMG-111449.png)


need to .gitignore state files


terraform locks the aws version

![](images/IMG-111500.png)

terraform fmt used to standarise and format the files

![](images/IMG-111506.png)

terraform plan not save, you need t ouse -out to save it

![](images/IMG-111508.png)

![](images/IMG-111509.png)

![](images/IMG-111518.png)

![](images/IMG-111534.png)