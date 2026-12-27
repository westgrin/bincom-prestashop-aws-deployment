# PrestaShop 9.0.0 Deployment on AWS EC2

## Project Overview

This project demonstrates the deployment of **PrestaShop 9.0.0**, an open-source e-commerce platform, on Amazon Web Services (AWS).

The deployment uses two separate Ubuntu EC2 instances: one hosting the web application and the other hosting the MariaDB database.

## Architecture

- **Application Server:** Ubuntu 24.04, Apache 2.4 and PHP 8.3.
- **Database Server:** Ubuntu 24.04 and MariaDB 10.11.14.
- **Cloud Platform:** AWS EC2.
- **Database Connectivity:** Private communication between application and database servers.
- **Storage:** Encrypted 8 GiB gp3 EBS volumes.

### Architecture Flow

```text
                 Internet
                    |
             HTTP (Port 80)
                    |
                    v
          +--------------------+
          |  Application EC2   |
          |  Ubuntu 24.04      |
          |  Apache 2.4        |
          |  PHP 8.3           |
          |  PrestaShop 9.0.0  |
          +--------------------+
                    |
          Private IP Communication
              MySQL Port 3306
                    |
                    v
          +--------------------+
          |    Database EC2    |
          |  Ubuntu 24.04      |
          |  MariaDB 10.11.14  |
          +--------------------+
```

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu Linux 24.04
- Apache HTTP Server
- PHP 8.3
- MariaDB 10.11.14
- PrestaShop 9.0.0
- Git and GitHub

## Live Application

- **Storefront:** http://ec2-98-80-139-110.compute-1.amazonaws.com/
- **Back Office:** http://ec2-98-80-139-110.compute-1.amazonaws.com/admin301vfpqfza39jc8wcdt/

The deployment is accessible over HTTP. HTTPS configuration is a future improvement.

## Repository Structure

```text
bincom-prestashop-project/
├── documentation/
│   └── prestashop-aws-deployment.md
├── screenshots/
│   ├── 01-default-vpc.png
│   ├── 02-existing-subnets.png
│   ├── 03-internet-gateway.png
│   ├── 04-main-route-table.png
│   ├── 06-security-groups.png
│   ├── 08-application-ec2-instance.png
│   ├── 09-apache-default-page.png
│   ├── 10-database-ec2-instance.png
│   ├── 10-mariadb-server-installation.png
│   ├── 13-prestashop-installer-welcome.png
│   ├── 14-system-compatibility.png
│   ├── 15-prestashop-storefront.png
│   └── 16-prestashop-backoffice.png
└── .gitignore
```

## Security Considerations

- HTTP traffic is publicly accessible on port 80.
- SSH access is restricted to the administrator's IP address.
- Database access on port 3306 is restricted to the application server's security group.
- The database server is accessed through its private IP address.
- EBS volumes are encrypted.
- Private keys and sensitive environment files are excluded from version control.

## Documentation and Evidence

Detailed deployment documentation is available in:

`documentation/prestashop-aws-deployment.md`

Screenshots showing the AWS infrastructure, server configuration, database connectivity, installation and application verification are available in the `screenshots/` directory.

## Future Improvements

- Configure HTTPS using SSL/TLS.
- Implement automated database backups.
- Introduce monitoring and alerting.
- Improve infrastructure availability and scalability.
- Further reduce unnecessary public network exposure.

## Purpose

This project demonstrates practical experience with AWS infrastructure provisioning, Linux server administration, web application deployment, database configuration, network security and technical documentation.