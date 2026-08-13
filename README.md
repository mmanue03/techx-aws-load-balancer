# TechX AWS Load Balancer Project

This project demonstrates a basic AWS load-balanced web application using two EC2 instances and an Application Load Balancer.

## AWS Services Used

- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups

## Architecture

The Application Load Balancer receives HTTP traffic on port 80 and distributes requests between two EC2 web servers:

- techx-server-1
- techx-server-2

Both servers run a web server and are registered as healthy targets in the target group.

## Load Balancing Test

The load balancer was tested by refreshing its public DNS address. Requests alternated between Server 1 and Server 2, confirming that traffic was being distributed between both EC2 instances.

## Health Check / Failover Test

To test availability, techx-server-1 was stopped.

AWS detected that Server 1 was no longer available and stopped routing traffic to it. Requests continued to be handled by Server 2.

After Server 1 was restarted and passed its health checks, the load balancer began distributing traffic between both servers again.

## Result

The project successfully demonstrates load balancing, health checks, and basic failover using AWS.

## Screenshots

### Application Load Balancer

![Application Load Balancer](albactive.png)

### Healthy Targets

![Healthy Targets](targetshealthy.png)

### Load Balancing Test - Server 1

![Server 1](loadbalancerserver1.png)

### Load Balancing Test - Server 2

![Server 2](loadbalancerserver2.png)
