
# PrestaShop Deployment on AWS

## 1. Introduction

This project involved deploying PrestaShop 9.0.0 on Amazon Web Services (AWS). I used two separate EC2 instances: one for the web application and another for the database.

The application server runs Apache, PHP and PrestaShop, while the database server runs MariaDB. Both servers communicate over the private network within the same AWS VPC.

I used the default VPC in the `us-east-1` region and accessed the completed website through the public DNS address assigned to the application EC2 instance. No custom domain or Elastic IP was configured.

The main requirement was to keep the application and database on separate servers while restricting database access to the application server.

## 2. Infrastructure and Architecture

### 2.1 Technology Stack

| Component | Configuration |
|---|---|
| Cloud platform | Amazon Web Services |
| Region | US East (N. Virginia) – us-east-1 |
| Operating system | Ubuntu Server 24.04 LTS |
| Web server | Apache 2.4 |
| PHP | 8.3 |
| E-commerce platform | PrestaShop 9.0.0 |
| Database | MariaDB 10.11.14 |
| Compute | Amazon EC2 t3.micro |
| Storage | 8 GiB gp3 EBS per instance |
| Website protocol | HTTP |
| Database protocol | MariaDB over TCP 3306 |

### 2.2 Network Configuration

I reused the existing default VPC rather than creating a new one.

The network details are:

| Resource | Identifier / Value |
|---|---|
| VPC ID | `vpc-0c79aefbe815010ea` |
| VPC CIDR | `172.31.0.0/16` |
| Subnet ID | `subnet-0dc2a99dc8400d84d` |
| Subnet CIDR | `172.31.0.0/20` |
| Availability Zone | `us-east-1a` |

The VPC already had an Internet Gateway attached, and its main route table contained a local route and a default route to the Internet Gateway.

Both EC2 instances were launched in the same subnet and Availability Zone. This allowed them to communicate using their private IP addresses.

### 2.3 Application Server

| Property | Value |
|---|---|
| Instance name | `bincom-prestashop-app` |
| Instance ID | `i-0ea5628a28c21ba77` |
| Instance type | `t3.micro` |
| Operating system | Ubuntu 24.04 LTS |
| Private IP | `172.31.15.171` |
| Public IP at verification | `98.80.139.110` |
| Security group | `bincom-prestashop-app-sg` |
| Security group ID | `sg-005be8a63678170ea` |
| Root volume | 8 GiB gp3, encrypted |

This instance hosts Apache, PHP and the PrestaShop application files.

### 2.4 Database Server

| Property | Value |
|---|---|
| Instance name | `bincom-prestashop-db` |
| Instance ID | `i-0c5f6a41edeb2cb2a` |
| Instance type | `t3.micro` |
| Operating system | Ubuntu 24.04 LTS |
| Private IP | `172.31.15.89` |
| Public IP at verification | `32.196.124.105` |
| Security group | `bincom-prestashop-db-sg` |
| Security group ID | `sg-09f018e7335eb73e0` |
| Root volume | 8 GiB gp3, encrypted |

This instance hosts MariaDB and stores the data used by PrestaShop.

The public IP addresses shown above were the addresses observed during deployment. They are not Elastic IPs and may change when an instance is stopped and started.

## 3. EC2 Provisioning and Access

I launched two Ubuntu Server 24.04 LTS instances using the `t3.micro` instance type.

Each instance was configured with an 8 GiB encrypted gp3 root volume, with deletion enabled when the instance is terminated.

I also enabled the requirement for IMDSv2 on both instances.

A key pair named `bincom-prestashop-key` was created for SSH access. I downloaded and stored the private key locally in my WSL Ubuntu environment and restricted its file permissions.

The application server was accessed using:

```bash
ssh -i ~/.ssh/bincom-prestashop-key.pem ubuntu@98.80.139.110
```

The database server was administered separately using the same key pair and its own SSH access rule.

## 4. Security Group Configuration

I created two security groups to separate the access requirements of the application and database servers.

### 4.1 Application Security Group

**Name:** `bincom-prestashop-app-sg`

**ID:** `sg-005be8a63678170ea`

The inbound rules were configured as follows:

| Protocol | Port | Source | Reason |
|---|---:|---|---|
| TCP | 22 | `102.92.25.10/32` | SSH administration |
| TCP | 80 | `0.0.0.0/0` | Public website access |

HTTP traffic is allowed from the internet because visitors need to access the storefront. SSH is limited to my public IP address.

### 4.2 Database Security Group

**Name:** `bincom-prestashop-db-sg`

**ID:** `sg-09f018e7335eb73e0`

The inbound rules were:

| Protocol | Port | Source | Reason |
|---|---:|---|---|
| TCP | 22 | `102.92.25.10/32` | SSH administration |
| TCP | 3306 | Application security group | Database communication |

For port 3306, I used the application security group as the source instead of allowing access from a public IP range.

This means the application server can connect to MariaDB, but the database port is not open to the general internet.

During verification, I also discovered that the database SSH rule still contained an outdated public IP address. I replaced it with my current address and confirmed that the old rule had been removed.

The final security group configuration was checked using the AWS CLI.

## 5. Database Server Setup

### 5.1 Installing MariaDB

After connecting to the database EC2 instance, I updated the package index:

```bash
sudo apt update
```

I installed MariaDB Server:

```bash
sudo apt install mariadb-server -y
```

I enabled and started the service:

```bash
sudo systemctl enable mariadb
sudo systemctl start mariadb
```

I checked its status:

```bash
sudo systemctl status mariadb --no-pager
```

The service was active and running.

I also confirmed the installed version:

```bash
mariadb --version
```

The result showed MariaDB 10.11.14.

### 5.2 Configuring Remote Database Access

MariaDB initially listened on the local loopback interface. This would prevent the application server from connecting remotely.

I opened the server configuration file:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

I changed the bind address to the database server's private IP:

```ini
bind-address = 172.31.15.89
```

I restarted MariaDB:

```bash
sudo systemctl restart mariadb
```

To confirm that the change had taken effect, I ran:

```bash
sudo ss -lntp | grep 3306
```

The output confirmed that MariaDB was listening on:

```text
172.31.15.89:3306
```

I used the private address because the application and database instances are in the same VPC.

### 5.3 Creating the PrestaShop Database

I opened the MariaDB administrative console:

```bash
sudo mariadb
```

I created a database named `prestashop_db` with the `utf8mb4` character set:

```sql
CREATE DATABASE prestashop_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### 5.4 Creating the Application Database User

Rather than connecting PrestaShop with the MariaDB administrative account, I created a separate user for the application.

```sql
CREATE USER 'prestashop_user'@'172.31.15.171'
IDENTIFIED BY 'YOUR_STRONG_UNIQUE_PASSWORD';
```

I granted this user privileges on the PrestaShop database only:

```sql
GRANT ALL PRIVILEGES ON prestashop_db.*
TO 'prestashop_user'@'172.31.15.171';
```

I then applied the changes:

```sql
FLUSH PRIVILEGES;
```

The database account was restricted to connections originating from the application's private IP address.

I kept the actual password private and did not include it in this report.

## 6. Application Server Setup

### 6.1 Installing Apache

I connected to the application EC2 instance and updated its package index:

```bash
sudo apt update
```

I installed Apache:

```bash
sudo apt install apache2 -y
```

I enabled and started the service:

```bash
sudo systemctl enable apache2
sudo systemctl start apache2
```

I checked the service:

```bash
sudo systemctl status apache2 --no-pager
```

I then accessed the instance's public DNS address in a browser. The default Apache page loaded successfully, confirming that the web server was reachable from outside the instance.

### 6.2 Installing PHP and Required Extensions

I installed PHP and the extensions needed by the application:

```bash
sudo apt install php libapache2-mod-php php-mysql \
php-curl php-gd php-intl php-mbstring php-xml \
php-zip php-soap php-bcmath -y
```

I checked the installed version:

```bash
php -v
```

The installed version was PHP 8.3.6.

The extensions provide functionality for database connections, image processing, internationalization, XML handling, compression and other PrestaShop operations.

### 6.3 PHP Configuration

I edited the Apache PHP configuration file:

```bash
sudo nano /etc/php/8.3/apache2/php.ini
```

I adjusted the following settings:

```ini
max_execution_time = 300
max_input_time = 300
memory_limit = 512M
post_max_size = 64M
upload_max_filesize = 64M
```

These settings allow longer-running PHP operations and larger file uploads during application use.

### 6.4 Enabling Apache Rewrite

I enabled Apache's rewrite module:

```bash
sudo a2enmod rewrite
```

I backed up the main Apache configuration file:

```bash
sudo cp /etc/apache2/apache2.conf \
/etc/apache2/apache2.conf.backup
```

I edited:

```bash
sudo nano /etc/apache2/apache2.conf
```

Within the `/var/www/` directory configuration, I changed:

```apache
AllowOverride None
```

to:

```apache
AllowOverride All
```

This allows `.htaccess` rules to be processed where required by the application.

I checked the configuration before restarting Apache:

```bash
sudo apache2ctl configtest
```

The output was:

```text
Syntax OK
```

I restarted Apache:

```bash
sudo systemctl restart apache2
```

## 7. Installing PrestaShop

### 7.1 Downloading the Installation Package

I downloaded the official PrestaShop 9.0.0 Basic Edition archive into `/tmp`:

```bash
cd /tmp
```

```bash
sudo wget -O prestashop_9.0.0.zip \
https://assets.prestashop3.com/dst/edition/corporate/9.0.0-1.0/prestashop_edition_basic_version_9.0.0-1.0.zip
```

I extracted the archive into Apache's document root:

```bash
sudo unzip -q prestashop_9.0.0.zip \
-d /var/www/html
```

I assigned ownership of the application files to the Apache service account:

```bash
sudo chown -R www-data:www-data /var/www/html
```

I set directory permissions to `755`:

```bash
sudo find /var/www/html -type d -exec chmod 755 {} \;
```

I set file permissions to `644`:

```bash
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

### 7.2 Completing the Web Installation

I opened the application's public DNS address in my browser to start the PrestaShop installer.

The installer performed its system compatibility checks. It reported that the system was compatible, although it displayed a recommendation concerning the ICU system package and PHP `intl` extension.

I proceeded with the installation.

I entered the store information and connected PrestaShop to the separate database server using the following configuration:

| Setting | Value |
|---|---|
| Database server | `172.31.15.89` |
| Database name | `prestashop_db` |
| Database user | `prestashop_user` |
| Database password | Configured private password |
| Store name | Bincom Demo Store |
| Country | Nigeria |

The installation completed successfully.

### 7.3 Removing the Installer Directory

After installation, I checked the contents of the web root and confirmed that the installer directory was still present.

I removed it:

```bash
sudo rm -rf /var/www/html/install
```

I also identified the renamed administration directory:

```text
admin301vfpqfza39jc8wcdt
```

This directory is used to access the PrestaShop back office.

## 8. Testing the Application and Database

After installation, I tested the connection between the two servers rather than relying only on the installer completing successfully.

### 8.1 Testing the Database Port

From the application server, I ran:

```bash
nc -vz 172.31.15.89 3306
```

The connection succeeded, confirming that the application server could reach the MariaDB service on the database server.

### 8.2 Testing Database Authentication

I connected to MariaDB from the application server:

```bash
mariadb -h 172.31.15.89 \
-P 3306 \
-u prestashop_user -p prestashop_db
```

After authentication, I checked the selected database:

```sql
SELECT DATABASE();
```

The result was:

```text
prestashop_db
```

I checked the authenticated account:

```sql
SELECT CURRENT_USER();
```

The result was:

```text
prestashop_user@172.31.15.171
```

I also executed a simple query:

```sql
SELECT 1;
```

It returned `1`, confirming that the database accepted and processed the query.

### 8.3 Confirming PrestaShop Database Tables

I checked how many tables PrestaShop had created:

```sql
SELECT COUNT(*) AS total_tables
FROM information_schema.tables
WHERE table_schema = 'prestashop_db';
```

The result was:

```text
total_tables
------------
298
```

I listed the tables:

```sql
SHOW TABLES;
```

The tables used the `ps_` prefix, including tables for products, customers, orders, payments, categories, configuration and other application functions.

The result confirmed that the PrestaShop installation had populated the separate database successfully.

### 8.4 Testing the Website

I tested both the storefront and the administration interface in a browser.

**Storefront:**

http://ec2-98-80-139-110.compute-1.amazonaws.com/

**Back office:**

http://ec2-98-80-139-110.compute-1.amazonaws.com/admin301vfpqfza39jc8wcdt/

Both addresses opened successfully.

## 9. Final Security Verification

I used the AWS CLI to inspect the inbound rules on both security groups.

The application security group showed:

- TCP port 80 open to `0.0.0.0/0` for public website access.
- TCP port 22 restricted to `102.92.25.10/32`.

The database security group showed:

- TCP port 22 restricted to `102.92.25.10/32`.
- TCP port 3306 permitted only from the application security group.

The final database security group configuration did not contain a public inbound rule for MariaDB.

I also confirmed that the PrestaShop installer directory had been removed.

## 10. Deployment Results

The following checks were completed during the deployment:

| Verification | Result |
|---|---|
| Two EC2 instances provisioned | Successful |
| Apache installed and running | Successful |
| PHP 8.3 installed | Successful |
| MariaDB 10.11 installed and running | Successful |
| MariaDB listening on private IP | Confirmed |
| Dedicated PrestaShop database created | Successful |
| Application database user created | Successful |
| Application-to-database connection | Successful |
| Database authentication | Successful |
| PrestaShop installation | Successful |
| Installer directory removed | Confirmed |
| Database tables created | 298 tables |
| Storefront accessible | Successful |
| Back office accessible | Successful |
| Application security group checked | Verified |
| Database security group checked | Verified |

## 11. Observations and Areas for Improvement

The deployment was completed successfully, but there are some limitations that would need attention before using the environment for a live e-commerce business.

**HTTPS:** The website currently uses HTTP. A valid TLS certificate should be configured before handling real customer information or transactions.

**Database isolation:** The database instance has a public IPv4 address for SSH administration and package updates. Its MariaDB port is restricted to the application security group, but a production design should place the database in a private subnet without direct public access.

**Availability:** Both EC2 instances are in the same Availability Zone. This means the deployment does not provide multi-AZ resilience.

**Server resources:** Both instances use `t3.micro`. During installation, the application server showed limited available memory. The instance size should be reviewed if the application is expected to handle significant traffic.

**Monitoring and backups:** Automated database backups, application monitoring and a tested recovery process should be introduced before production use.

**Cost:** The deployment uses two EC2 instances and their associated EBS volumes. The `t3.micro` instance type is classified by AWS as Free Tier eligible, but actual charges depend on the account's current Free Tier or credit entitlement, usage and applicable limits. I did not treat the instance type alone as proof that the deployment was free.

## 12. Conclusion

I deployed PrestaShop 9.0.0 on AWS using separate application and database EC2 instances.

The application server runs Apache and PHP, while MariaDB runs on the second instance. I configured MariaDB to listen on its private IP and restricted database access to the application security group.

After completing the PrestaShop installation, I tested the connection from the application server, confirmed that the database contained 298 tables and accessed both the storefront and administration interface through the EC2 public DNS address.

The deployment was completed with the application and database operating on separate servers and their network access controlled through dedicated security groups.

## 13. Screenshot Evidence

The following screenshots should accompany this report. Each image should show the actual configuration or test result from the deployment.

| Filename | Evidence |
|---|---|
| `01-default-vpc.png` | Default VPC details |
| `02-existing-subnets.png` | Subnet details |
| `03-internet-gateway.png` | Internet Gateway attachment |
| `04-main-route-table.png` | Main route table and routes |
| `05-ubuntu-ami.png` | Selected Ubuntu 24.04 AMI |
| `06-security-groups.png` | Application and database security groups |
| `07-key-pair.png` | EC2 key pair details; no private key |
| `08-application-ec2-instance.png` | Application EC2 instance |
| `09-apache-default-page.png` | Initial Apache test page |
| `10-database-ec2-instance.png` | Database EC2 instance |
| `11-database-security-group.png` | Database inbound rules |
| `12-mariadb-server-installation.png` | MariaDB version and service status |
| `13-prestashop-installer-welcome.png` | PrestaShop installer welcome page |
| `14-system-compatibility.png` | Installer compatibility results |
| `15-prestashop-storefront.png` | Working storefront |
| `16-prestashop-backoffice.png` | Administration interface |
| `17-database-tables.png` | SQL output confirming 298 tables |
| `18-database-connectivity.png` | Successful connection from application to database |

