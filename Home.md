# Notes to sort


Deploy infrastructure change to prod
`terraform apply -var-file "terraform.tfvars" -var-file "./environments/prod.tfvars" -var-file "./environments/prod_secret.tfvars"`


#TODO add to wiki

How we deploy

- ECS tasks which resolve DNS through DNS services
- how does Nginx know where to find servers, for dev and prod -> nginx gets right hostname by using templating. We use env variables in docker-compose and ecs task definition

- the services are always running, with task 0 when idle (to save money) and a lambda function to update scale to 1 when user. also use cloudwatch alarm.

We want a static IP for our Reverse Proxy.
We could set up a network load balancer connecting to ECS but this would increase our monthly cost significantly
So this is why we are setting EIP on EC2 instance (free tier eligible)

script needed to register ECS configured AMI to ecs cluster
