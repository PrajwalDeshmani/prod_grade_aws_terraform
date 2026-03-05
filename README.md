TO RUN THE PROJECT FOLLOW BELOW STEPS :

terraform init
terraform plan
terraform apply


Above Terraform code will create:
VPC
Public Subnet
Internet Gateway
Route Table
Security Group
EC2 Web Server

All state stored in Amazon S3
with locking in Amazon DynamoDB.
