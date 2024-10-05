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


# Allowing user to turn on servers from the web app.
Each micro-service runs in containers managed by AWS Fargate. The containers are not part of the free-tier, so they cost money.
Since we don’t have any user, it’s not worth paying the money. However, as a portfolio project, when someone comes to check out the website, we want them to be able to have access to its full functionalities, and independently. 

This is why we created a small interface for the user to turn on the servers with a button. After a few minutes of inactivity (no request received), it would be automatically turn on

## How we build it
The micro-services are running on ECS, with the Fargate Launch Type. This means that the "desired count" value of the service should be set to at least 1 to make the services run, and if not, 0. 
To do so, we set up a Lambda Function which:
- Receives a number of desired services count (in practice defaults to 1 or 0)
- makes an `update_services` call via boto3, and then polls `describe_services` for 2 minutes until the `runningCount` value matches the desired value.
For simplicity, this lambda function has a public URL (which is not ideal due to the risk of getting a high volume of requests). 

A separate docker-compose.yaml file has been created in the `/lambda` folder to emulate the lambda function locally.

Next to this, a Lambda Trigger is set up with a cron job to turn off the server every 15 minutes. Because a Lambda Trigger cannot pass parameters, the lambda function code infers the origin by looking for a `source` key in the event dictionary. A regular POST request does not contain `source`, while a Lambda Trigger event does.

Second, a new route in the reverse proxy is set up, called `/servers` and accepts POST requests with body `desired_count: <int>`. This request is proxied to the Lambda function for execution.

Third, a front-end banner is set up where the user can click to turn on the server.


# Authentication
We use Auth0 as the main Identity Provider for OAuth and password authentication. The code is structured with an abstract base class `OAuthServiceProvider` which can be subclassed to add a new Identity Provider in the future.

We decided to implement two Authentication System Patterns: [Backend For Frontend (BFF) Proxy](https://www.ietf.org/archive/id/draft-ietf-oauth-browser-based-apps-10.html#name-backend-for-frontend-bff-pr) on the Back-End and [JavaScript Applications Direct Access architecture](https://www.ietf.org/archive/id/draft-ietf-oauth-browser-based-apps-10.html#name-javascript-applications-acc) on the Front-End (not done yet). The reasons are: 1. It is interesting to learn both ways. 2. It allows to test OAuth-type user authorization without being dependent on a running Web Client.

### Notes
- We decided to not encrypt the password on client side before making HTTPS requests, after [considering this article](https://blog.huli.tw/2023/01/10/en/security-of-encrypt-or-hash-password-in-client-side/)

## Authorizing users
### Auth Service

The Auth service exposes internally a gRPC server for token validation. Other services can pass the JWT received in their requests and obtain a validation. 
The JWT contains already all claims and the user id. We simply validate that its authenticity is real.

The Auth service runs both gRPC server and the main WSGI process in the same container, listening on a different port respectively.

The gRPC service is described in its own gRPC repository and all services requiring to make use of it can simply pull from it and call its stub.

In the future, we could create an internal library (via pip) so that we can avoid code duplication across services

### Any service requiring token validation

Any service can pull from the gRPC AuthTokenValidationProto and use the Stub to call the service. 

The service simply needs to provide the Token and will get a bool as an answer.

For each service, we create a decorator `login_required` that makes sure the provided token is valid, and if not raises an exception and stop the execution of the function.