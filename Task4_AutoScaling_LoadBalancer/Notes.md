# Task 4 Notes - Auto Scaling and Load Balancing

## 1. Created Launch Template: evershop-launch-template

- Ubuntu 22.04 LTS (t2.micro)
- IAM Role: evershop-AutoScaleRole
- AppTier Security Group attached

## 2. Created Auto Scaling Group: evershop-ASG

- Minimum: 1, Maximum: 3, Desired: 1
- Target tracking scaling policy configured

## 3. AppTier Target Group attached to internal Load Balancer

- Health check: HTTP, port 80, path "/"
- Initial instances: some draining/unhealthy, auto-healing

## 4. Verified functionality

- Curl test from Ubuntu instance (internal LB) → app page displayed
- Load Balancer DNS (Internet-facing) → e-commerce platform accessible
- Free Tier compliant (t2.micro, max 3 instances)
