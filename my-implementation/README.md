# My AWS Three-Tier Architecture Implementation

## Project Overview

This directory contains my implementation of an AWS three-tier web application.

The project demonstrates how frontend, backend, and database components communicate using AWS infrastructure.

The application allows users to submit messages through a web interface. The backend processes the requests, stores the messages in an Amazon RDS MySQL database, and retrieves them for display.

## Architecture

The application is divided into three tiers:

### 1. Presentation Tier
- Hosted on Amazon EC2.
- Nginx installed and configured as the web server.
- Frontend developed using HTML, CSS, and JavaScript.
- Accessed through an Application Load Balancer.

### 2. Application Tier
- Hosted on Amazon EC2.
- PHP used for backend processing.
- Handles message submission and retrieval.
- Communicates with the MySQL database.

### 3. Database Tier
- Amazon RDS for MySQL.
- Stores application messages.
- Contains the `hello_world` database and `messages` table.

## AWS Infrastructure

The infrastructure was configured using the following AWS services and components:

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Application Load Balancer
- Target Groups
- EC2 Auto Scaling
- Amazon RDS for MySQL

## Technologies Used

| Technology | Usage |
|---|---|
| Linux | Server administration |
| Nginx | Frontend web server |
| Bash | Deployment and configuration commands |
| PHP | Backend processing |
| MySQL | Database management |
| HTML, CSS, JavaScript | Frontend development |
| Git and GitHub | Version control and source-code hosting |
| AWS | Cloud infrastructure |

## Application Workflow

1. A user accesses the application through the frontend Application Load Balancer.
2. Nginx serves the frontend web application.
3. The user enters a message through the website.
4. The frontend sends the request to the PHP backend.
5. The backend connects to Amazon RDS MySQL.
6. The message is stored in the `messages` table.
7. Saved messages are retrieved and displayed on the website.

## Implementation Details

### Frontend
- Created a web interface for submitting and displaying messages.
- Updated the application title to **Roshan Reji Demo**.
- Configured the frontend deployment on EC2 using Nginx.

### Backend
- Used PHP to handle application requests.
- Implemented message submission and retrieval functionality.
- Configured database connectivity.

### Database
- Created the `hello_world` database.
- Created the `messages` table.
- Connected the backend application to Amazon RDS MySQL.

### Deployment
- Used Linux commands to configure EC2 instances.
- Used Bash scripts for deployment configuration.
- Modified deployment scripts to use my own GitHub repository.
- Updated repository paths to deploy files from `my-implementation/`.

## Testing Results

The application was tested while the AWS infrastructure was running.

| Test | Result |
|---|---|
| Accessing the application through ALB DNS | Passed |
| Loading the frontend website | Passed |
| Displaying the custom project title | Passed |
| Submitting a message | Passed |
| Saving a message in MySQL | Passed |
| Retrieving and displaying saved messages | Passed |

## Screenshots

The `screenshots/` directory contains screenshots of the AWS infrastructure, service configurations, and application testing.

## Demo Video

A screen-recorded demonstration of the deployed application is available in the `demo/` directory.

See `demo/README.md` for instructions on accessing the video.

## Architecture Diagram

The AWS three-tier architecture diagram is available in the `architecture/` directory.

## Important Notes

- AWS infrastructure was terminated after completing the demonstration to avoid unnecessary ongoing costs.
- The application is not currently running on AWS.
- Database credentials and sensitive configuration values should not be committed to GitHub.

## Reference

This implementation was developed as a hands-on learning exercise using the following tutorial reference:

https://github.com/ajitinamdar-tech/three-tier-architecture-aws

The original tutorial source is maintained separately in the repository's `reference-project/` directory.


