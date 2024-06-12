# Notes to sort


Deploy infrastructure change to prod
`terraform apply -var-file "terraform.tfvars" -var-file "./environments/prod.tfvars" -var-file "./environments/prod_secret.tfvars"`