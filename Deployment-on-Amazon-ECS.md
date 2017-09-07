# Deploy Scribe Web App on Amazon ECS

## Centralized Container Logs
Create CloudWatch Log Group named `scribe-log-group`, set Expire Events After to something appropriate, for example 1 week.
 
## Create Task Definition
Create a task definition with the following settings:

* Task Definition Name: scribe-web-app
* Network Mode: Bridge

Within the Container Definitions section, create a container:

* Container Name: scribe-web-app
* Image: (examples: `tongwang/scribeapi_loc:1.0` or `1234566789012.dkr.ecr.us-east-1.amazonaws.com/scribeapi_loc:1.0`)
* CPU Units: 1024
* Hard/Soft memory limits (MB): 4000/500
* Port Mappings: 0:80
* Environment Variables: 
  * RAILS_ENV=production
  * MONGOLAB_URI=mongodb://scribe:password@34.231.237.38:27017/scribe_loc
  * DEVISE_SECRET_TOKEN=
  * SECRET_KEY_BASE_TOKEN=
  * GOOGLE_ID=
  * GOOGLE_SECRET=
* Log driver: awslogs
  * awslogs-group: scribe-log-group (the one you just created)
  * awslogs-region: us-east-1
  * awslogs-stream-prefix: (e.g. scribe)

## Create an ECS Cluster
Create a Cluster with the following settings:
* Cluster name: scribe-web-app-cluster
* EC2 instance type: m4.large
* Number of Instances: 3
* EBS storage (GiB): 22 (default)
* VPC: (your vpc)
* Subnets: (add all your subnets on different AZs)
* Security group: (proper security group so that they can connect to MongoDB instance and can be reached by Load Balancer)

## Create a Load Balancer
Select "Application Load Balancer", then click "Continue".
* Name: 
* Scheme: internet-facing
* Load Balancer Protocol and Port: HTTP 80
* Availability Zones: select all AZs
* Security Group: (set proper security group)
* Target group: (New target group)
* Advanced health check settings
  * Timeout: 30 (sec)
  * Interval: 120 (sec)


## Create Services
Create a Service within the cluster, with the following settings:
* Task Definition: scribe-web-app:1 (1 is the revision number)
* Service Name: scribe-web-app-service
* Number of tasks: 6

Click "Configure ELB" button to set up Elastic load balancing:
* ELB type: Application Load Balancer
* ELB Name: (the Application Load Balancer you created)
* Select a Container: (select the right container `scribe-web-app:0:80`), then click "Add to ELB")
* Listener port: 80:HTTP
* Target group name: (the target group you created in your Application Load Balancer)

Now the application can be reached by the DNS name of your load balancer.
