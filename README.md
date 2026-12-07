# AWS Three-Tier Architecture Demo

A hands-on AWS cloud project demonstrating the deployment of a three-tier web application using AWS networking, compute, load balancing, auto scaling, and database services.

## Project Overview

This project focuses on building and deploying a three-tier web application on Amazon Web Services (AWS).

The architecture consists of three layers:

1. **Presentation Tier:** Hosts the frontend web application using Nginx.
2. **Application Tier:** Processes application requests through a PHP backend using Apache.
3. **Database Tier:** Stores application data using Amazon RDS MySQL.

The application allows users to submit messages through a web interface. The backend processes the requests, stores the messages in the database, and retrieves them for display.

## Architecture

The project uses AWS networking and compute resources to connect the frontend, backend, and database layers.

**Architecture Diagram:**

![AWS Three-Tier Architecture](my-implementation/architecture/aws-three-tier-architecture.png)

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
- **Apache:** Installed and configured on the backend EC2 instance to serve PHP application files.
- **Bash:** Used to execute deployment commands and server configuration scripts.
- **PHP:** Used for backend application logic.
- **MySQL:** Used as the relational database.
- **HTML, CSS and JavaScript:** Used for the frontend application.
- **Git:** Used for version control.
- **GitHub:** Used for source-code hosting and project management.

## Implementation

The project involved the following activities:

- Created a VPC and configured public and private subnets.
- Configured Internet Gateway, NAT Gateway, and route tables.
- Created security groups to control communication between application tiers.
- Launched and configured EC2 instances.
- Installed and configured Nginx on the frontend EC2 instance.
- Installed and configured Apache and PHP on the backend EC2 instance.
- Deployed frontend and backend application components.
- Configured Application Load Balancers and target groups.
- Configured EC2 Auto Scaling.
- Created an Amazon RDS MySQL database.
- Connected the backend application to the database.
- Tested the application through the load balancer DNS endpoint.

## Troubleshooting and Challenges

During implementation, I worked through practical cloud deployment and configuration challenges.

- **VPC Networking:** Worked with subnet configuration, route tables, and internet connectivity.
- **Security Group Configuration:** Configured network access between frontend, backend, and database components.
- **Load Balancer Integration:** Worked with listeners, target groups, and EC2 instance connectivity.
- **Database Connectivity:** Configured the backend connection to the Amazon RDS MySQL database.
- **Linux Server Administration:** Used Linux commands to manage application files, configure services, and troubleshoot deployment.
- **Nginx Configuration:** Installed and configured Nginx for serving the frontend application.
- **Apache Configuration:** Installed and configured Apache for serving backend PHP application files.
- **Deployment Scripts:** Modified deployment scripts to use my own GitHub repository and the correct implementation folder paths.
- **Application Deployment:** Worked through frontend and backend deployment configuration.
- **End-to-End Testing:** Verified that messages submitted through the web application were saved and retrieved from the database.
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

`my-implementation/screenshots/`

## Demo Video

A screen-recorded demonstration of the deployed application is available in:

`my-implementation/demo/`

Open the demo folder to access the video and its viewing instructions.

## Repository Structure

```text
aws-three-tier-architecture-demo/
│
├── reference-project/
│   └── Original tutorial reference files
│
├── my-implementation/
│   ├── frontend/
│   ├── backend/
│   ├── database/
│   ├── infrastructure/
│   ├── architecture/
│   │   └── aws-three-tier-architecture.png
│   ├── demo/
│   ├── screenshots/
│   ├── testing-results/
│   └── README.md
│
├── .gitignore
└── README.md
```

## AWS Resource Cleanup

After completing the project demonstration and testing, the project infrastructure was terminated to avoid unnecessary ongoing AWS costs.

## Reference and Acknowledgement

This project was developed as a hands-on learning exercise using the tutorial and reference project by Tech with Ajit.

**Original repository:**

https://github.com/ajitinamdar-tech/three-tier-architecture-aws

The `reference-project/` directory contains the original tutorial reference, while `my-implementation/` contains my implementation, modifications, and project documentation.

## License and Attribution

The original reference repository states that the project is released under the MIT License.

Please refer to the original repository for its license terms:

https://github.com/ajitinamdar-tech/three-tier-architecture-aws

The original copyright and license notices should be retained with any redistributed reference source files. This README does not claim ownership of the original tutorial code.

## Author

**Roshan Reji**
