# Task 2 – Evershop Deployment on EC2

## Step 1: EC2 Web Server Setup

- Connected to the Web Server EC2 instance via SSH:

```bash
ssh -i <keyfile.pem> ubuntu13.233.173.114
sudo su
```

- Purpose: Prepare the instance for Evershop deployment.

## Step 2: Docker Container Deployment

- Started Docker containers for the application and PostgreSQL database.
- Verified container status with:

```bash
docker ps
```

- Purpose: Ensure both app and database containers are running correctly.

## Step 3: Port Configuration and Accessibility

- Configured app container to forward internal port 3000 to external port 80.
- Ensured WebTier security group allows inbound rules such as:
  - Type: HTTP, TCP, Port: 80, Source: Internet (0.0.0.0/0)
  - Type: HTTP, TCP, Port: 80, Source: Internet-facing LB security group
- Verified Evershop application is accessible via the EC2 public IP:
  - http://13.233.173.114
- Purpose: Allow access to the Evershop web application from the internet and load balancer.

## Step 4: Database Verification

- Accessed PostgreSQL container and confirmed schema with:

```bash
sudo docker exec -it task2_evershop_app_database_1 psql -U postgres
\dt
```

- Purpose: Ensure the database tables are present and correctly configured for the application.

## Step 5: Validation of Deployment

- Verified that:
  - Web application runs successfully on the public IP.
  - Application communicates with PostgreSQL container without errors.
  - All required ports and security groups are correctly configured.
