# Terraform
Mastering Terraform.

# Integrating Terraform Cloud with GitHub Actions workflow

What is Terraform Cloud?

Terraform Cloud is a web-based SaaS (Software as a Service) platform provided by HashiCorp, the creators of Terraform. It serves as a central hub for managing and automating infrastructure provisioning using HashiCorp's Infrastructure as Code (IaC) tool, Terraform. Terraform Cloud enhances the deployment workflow by offering features such as remote execution, collaboration, version control integration, and secure state management.

Why should we use Terraform Cloud over Terraform Open Source?

HashiCorp announced that now Terraform will not be fully open source. Link to article
Better and secure State management - HashiCorp provides feature of keeping the state file in TFC workspace and also provides an option to lock that state i.e, one cannot write upon the locked state.
Remote execution.
TFC has their own agents which works well with Terraform.
TFC provides HashiCorp's Sentinel policies which can help in integrating Policy-as-Code in our infrastructure.

Why integrating TFC with GH Actions workflow?

TFC can handle only Terraform steps/commands ,i.e, terraform init, terraform validate, terraform plan, terraform apply. So, if you are having any other step, or any of your jobs are using some other scripts, then you might need GitHub Action for running those scripts, which will run on either GitHub runners or Self hosted runners.
