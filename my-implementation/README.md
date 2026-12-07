# AWS Three-Tier Architecture – My Implementation

This directory contains my implementation of a three-tier web application deployed on Amazon Web Services (AWS). The project demonstrates AWS networking, compute, load balancing, auto scaling, and database integration.

## Project Overview

The application follows a three-tier architecture consisting of:

1. **Presentation Tier:** Hosts the frontend web application using Nginx.
2. **Application Tier:** Processes application requests through a PHP backend using Apache.
3. **Database Tier:** Stores application data using Amazon RDS MySQL.

The application allows users to submit messages through a web interface. The backend processes the requests, stores the messages in the database, and retrieves them for display.

## Architecture

The application uses AWS networking and compute resources to connect the frontend, backend, and database layers.

**Architecture Diagram:**

![AWS Three-Tier Architecture](architecture/aws-three-tier-architecture.png)

## AWS Services and Components Used

| AWS Service / Component | Purpose |
|---|---|
| Amazon VPC | Created an isolated cloud network |
| Public Subnets | Hosted public-facing resources |
| Private Subnets | Hosted internal application and database resources |
| Internet Gateway | Enabled internet connectivity for public resources |
| NAT Gateway | Provided outbound internet access to private resources |
| Route Tables | Controlled network traffic routing |
| Security Groups | Controlled inbound and outbound traffic |
| Amazon EC2 | Hosted frontend and backend application components |
| Application Load Balancer (ALB) | Distributed incoming application traffic |
| Target Groups | Registered application instances with the load balancer |
| EC2 Auto Scaling | Managed the scaling configuration for EC2 instances |
| Amazon RDS (MySQL) | Hosted the application database |

## Technologies and Tools

- **Linux:** Used for EC2 server administration, file management, permissions, and service management.
- **Nginx:** Installed and configured on the frontend EC2 instance to serve the frontend web application.
- **Apache:** Installed and configured on the backend EC2 instance to support the PHP application.
- **Bash:** Used to execute deployment commands and server configuration scripts.
- **PHP:** Used for backend application logic.
- **MySQL:** Used as the relational database.
- **HTML, CSS and JavaScript:** Used for the frontend application.
- **Git:** Used for version control.
- **GitHub:** Used for source-code hosting and project management.

## Implementation

The implementation involved the following activities:

- Created a VPC and configured public and private subnets.
- Configured Internet Gateway, NAT Gateway, and route tables.
- Created security groups to control communication between application tiers.
- Launched and configured EC2 instances.
- Installed and configured Nginx on the frontend EC2 instance.
- Installed and configured Apache on the backend EC2 instance.
- Deployed frontend and backend application components.
- Configured Application Load Balancer and target groups.
- Configured EC2 Auto Scaling.
- Created an Amazon RDS MySQL database.
- Connected the backend application to the database.
- Tested the application through the load balancer DNS endpoint.

## Application Workflow

1. Users access the frontend application through the frontend Application Load Balancer.
2. Nginx serves the frontend web application.
3. The frontend sends requests to the backend through the backend Application Load Balancer.
4. Apache handles the backend PHP application.
5. The PHP application communicates with the Amazon RDS MySQL database.
6. Submitted messages are stored in the database and retrieved for display on the frontend.

## Troubleshooting and Challenges

During implementation, I worked through practical cloud deployment and configuration challenges.

- **VPC Networking:** Worked with subnet configuration, route tables, and internet connectivity.
- **Security Group Configuration:** Configured network access between frontend, backend, and database components.
- **Load Balancer Integration:** Worked with listeners, target groups, and EC2 instance connectivity.
- **Database Connectivity:** Configured the backend connection to the Amazon RDS MySQL database.
- **Linux Server Administration:** Used Linux commands to manage application files, configure services, and troubleshoot deployment.
- **Nginx Configuration:** Installed and configured Nginx for serving the frontend application.
- **Apache Configuration:** Installed and configured Apache to serve the backend PHP application.
- **Deployment Scripts:** Modified deployment scripts to use my GitHub repository and the correct implementation folder paths.
- **Application Deployment:** Worked through frontend and backend deployment configuration.
- **AWS Cost Management:** Monitored resource usage and terminated project infrastructure after completing the demonstration.

## Testing Results

The application was tested while the AWS infrastructure was running.

| Test | Result |
|---|---|
| Access application through ALB DNS | Passed |
| Verify frontend application | Passed |
| Submit a message through the website | Passed |
| Process the request through the backend | Passed |
| Store submitted message in MySQL database | Passed |
| Retrieve and display saved messages | Passed |

## Screenshots

Screenshots of the AWS infrastructure, configurations, and working application are available in:

`screenshots/`

## Demo Video

A screen-recorded demonstration of the deployed application is available in:

`demo/`

Open the demo folder to access the video and its viewing instructions.

## Project Structure

```text
my-implementation/
│
├── frontend/
├── backend/
│   └── api/
├── database/
├── infrastructure/
├── architecture/
│   └── aws-three-tier-architecture.png
├── demo/
│   ├── AWS Three tier arch. demo.mp4
│   └── README.md
├── screenshots/
├── testing-results/
│   └── testing-results.md
└── README.md
```

## AWS Resource Cleanup

After completing the project demonstration and testing, the AWS infrastructure created for this project was terminated to avoid unnecessary ongoing costs.

## Reference and Acknowledgement

This project was developed as a hands-on learning exercise using the tutorial and reference project by **Tech with Ajit**.

**Original repository:**

https://github.com/ajitinamdar-tech/three-tier-architecture-aws

The implementation includes modifications to deployment scripts, repository paths, and application configuration to support my own GitHub repository and demonstration.

The original tutorial source is retained separately in the `reference-project/` directory at the repository root.

## Author

**Roshan Reji**
