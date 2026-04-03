# tf-gcp-infra

Infrastructure as Code using GCP
This repo conatins setting up our networking resources such as Virtual Private Cloud (VPC), Internet Gateway, Route Table, and Routes. Terraform is used for infrastructure setup and tear down.

Prerequisites
Google Cloud SDK: Install and configure the Google Cloud SDK on your local machine.

Terraform: Install Terraform on your local machine.

Google Cloud Platform Account: Create a project on GCP and set up billing.


install terraform
  >> brew tap hashicorp/tap
  >> brew install hashicorp/tap/terraform

install gcloud CLI (install python) and set path
Enable API's in cloud - Compute Engine API, IAM API (if creating service acct)

now write the terraform files and execute below commands
 >> terraform init
 >> gcloud auth login
 >> terraform validate
 >> terraform plan
 >> terraform apply
 >> gcloud auth revoke

 if you want to destroy the terraform
 terraform destroy
