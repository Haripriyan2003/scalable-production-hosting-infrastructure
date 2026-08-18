# Scalable Production Hosting & Storage Infrastructure

A high-capacity production server infrastructure designed, hardened, configured, and managed for hosting multiple production applications, websites, databases, APIs, object storage workloads, and distributed application services.

This project represents my hands-on experience as a:

**Software Engineer — Full Stack / DevOps**

The environment was built and configured by me with a focus on:

* Production reliability
* Server security
* Application hosting
* Object storage
* Database services
* Performance
* Scalability
* Resource management
* Production troubleshooting

> **Confidentiality Notice**
>
> This repository documents only the high-level architecture, technologies, responsibilities, and engineering work involved in the project.
>
> Production IP addresses, hostnames, credentials, customer information, firewall rules, internal ports, private configuration files, application secrets, and other sensitive company infrastructure details are intentionally excluded.

---

# Project Overview

This project involved building and managing a high-capacity Linux production server used to support multiple applications and hosting environments.

The server was configured from the infrastructure level to provide:

* Web application hosting
* Backend API hosting
* Database services
* Object storage
* Cache services
* Multi-account cPanel hosting
* Production security
* Application data storage
* Scalable infrastructure for high-traffic applications

The infrastructure currently supports more than:

* **30+ cPanel hosting accounts**
* Multiple production applications
* Multiple databases
* Object storage workloads
* Large-scale application traffic
* Applications collectively serving a significant user base

Where applicable, applications operating on this infrastructure serve **20M+ users**.

---

# Server Configuration

The production server is built on dedicated resources including:

| Resource         |       Configuration |
| ---------------- | ------------------: |
| CPU              |            16 vCPUs |
| RAM              |               32 GB |
| Storage          |                3 TB |
| Environment      |          Production |
| Hosting Accounts | 30+ cPanel Accounts |

Exact infrastructure provider details, network addresses, and internal configuration values are intentionally not published.

---

# Core Technologies

## Linux Server Administration

The underlying infrastructure is managed as a Linux production environment.

My responsibilities include:

* Linux installation and configuration
* Service management
* Package management
* Storage management
* Filesystem configuration
* User and permission management
* System resource monitoring
* Process management
* Network troubleshooting
* Production incident troubleshooting
* System maintenance

---

# Server Hardening

Security was an important part of preparing the server for production workloads.

The environment was hardened by applying production security practices around areas such as:

* SSH access
* User privileges
* Linux permissions
* Service exposure
* Firewall policies
* Unnecessary service reduction
* Network access restrictions
* SSL/TLS
* Application permissions
* Database access
* File ownership
* Production secrets
* Logging
* System updates

Detailed security rules and firewall configurations are intentionally excluded from this public repository.

---

# cPanel / WHM Infrastructure

cPanel and WHM were configured to provide a centralized hosting environment for multiple production applications and websites.

The environment currently manages:

**30+ cPanel accounts**

My work with cPanel / WHM includes:

* Account management
* Domain configuration
* Subdomain management
* DNS management
* SSL certificate management
* Web application hosting
* PHP environments
* Database management
* Email-related configuration
* Resource management
* Application troubleshooting
* Service configuration
* Hosting environment maintenance

---

# Web Infrastructure

The environment supports multiple production web workloads including:

```text
Internet
   |
   v
DNS / SSL
   |
   v
Web Server / Hosting Layer
   |
   +-------------------+
   |                   |
   v                   v
Web Applications     Backend APIs
   |                   |
   +---------+---------+
             |
     +-------+-------+--------+
     |               |        |
     v               v        v
 MongoDB           Redis     MinIO
 Database          Cache    Storage
```

This is intentionally a simplified architecture diagram.

It does not expose the actual internal production infrastructure.

---

# MinIO Object Storage

I installed and configured **MinIO** to provide S3-compatible object storage for production applications.

MinIO is used for application assets and object-based data storage requirements.

My work includes:

* MinIO installation
* Storage preparation
* Service configuration
* Object storage configuration
* Bucket management
* Access management
* Application integration
* Storage troubleshooting
* Capacity management
* Production maintenance

This allowed applications to use centralized object storage instead of depending entirely on local application directories.

---

# MongoDB

MongoDB was installed and configured as part of the production database infrastructure.

Responsibilities include:

* MongoDB installation
* Service configuration
* Database configuration
* User access management
* Application connectivity
* Database troubleshooting
* Storage management
* Security configuration
* Production maintenance

MongoDB is used by applications that require flexible document-based data storage.

---

# Redis

Redis was installed and configured to support high-performance application workloads.

Redis can be used by hosted applications for areas such as:

* Caching
* Temporary application data
* Session management
* Fast key-value storage
* Queue-related workloads
* Performance optimization

My responsibilities include Redis installation, configuration, service management, application integration, and troubleshooting.

---

# Object Storage Architecture

One of the major infrastructure components of this project is centralized object storage.

A simplified request flow can look like:

```text
User
 |
 v
Application
 |
 +-----------------------+
 |                       |
 v                       v
Application Database   Object Storage
                           |
                           v
                         MinIO
```

Instead of storing large application files directly inside application deployments, object storage provides a more structured approach for managing application assets and uploaded content.

---

# Multi-Application Hosting

The server supports many independent hosting environments simultaneously.

These workloads can include:

* Business websites
* APIs
* Web applications
* Backend services
* PHP applications
* Node.js applications
* Databases
* Object storage
* Cache services

Each application can have different requirements while sharing the underlying dedicated infrastructure.

---

# Production Scale

This environment is not a laboratory or local development setup.

It is built for real production workloads and currently supports:

* **16 vCPU compute capacity**
* **32 GB RAM**
* **3 TB storage**
* **30+ cPanel accounts**
* Multiple databases
* Multiple backend services
* Centralized object storage
* Redis-based application workloads
* Multiple public-facing applications

Applications hosted or supported by the infrastructure collectively serve a large user base, including workloads reaching **20M+ users** where applicable.

---

# Reliability & Resource Management

Running multiple production workloads on shared dedicated infrastructure requires careful resource management.

Areas I work with include:

* CPU utilization
* RAM usage
* Disk utilization
* Storage growth
* Database resource consumption
* Web service performance
* Background services
* Application processes
* Network connectivity
* Service availability

Resource usage is continuously considered when deploying additional workloads to the environment.

---

# Troubleshooting Experience

Managing this environment has provided extensive hands-on production troubleshooting experience.

Examples include:

* Web server issues
* DNS problems
* SSL certificate issues
* Application deployment failures
* Database connectivity issues
* MongoDB service problems
* Redis connectivity
* MinIO storage configuration
* File permissions
* Linux ownership problems
* Disk utilization
* Resource exhaustion
* cPanel account issues
* PHP configuration
* Application runtime issues
* Network connectivity
* Service startup failures
* Production access problems

---

# My Responsibilities

I was directly responsible for configuring and managing major components of this infrastructure.

Responsibilities include:

* Dedicated server preparation
* Linux administration
* Server hardening
* cPanel / WHM installation and administration
* Hosting account management
* Web server configuration
* SSL configuration
* DNS configuration
* MinIO installation
* MinIO configuration
* Object storage administration
* MongoDB installation
* MongoDB configuration
* Redis installation
* Redis configuration
* Database administration
* Storage management
* Production deployment support
* Infrastructure troubleshooting
* Performance analysis
* Application support
* Production maintenance

---

# Skills Demonstrated

This project demonstrates practical experience with:

`Linux`

`AlmaLinux`

`DevOps`

`Server Administration`

`Server Hardening`

`cPanel`

`WHM`

`Nginx`

`Apache`

`SSL/TLS`

`DNS`

`MinIO`

`S3-Compatible Storage`

`MongoDB`

`Redis`

`MySQL`

`MariaDB`

`Node.js`

`PHP`

`Systemd`

`Linux Networking`

`Storage Management`

`Infrastructure Security`

`Production Deployment`

`Production Troubleshooting`

`Performance Monitoring`

`Full Stack Engineering`

---

# Engineering Perspective

As a **Software Engineer working across Full Stack and DevOps**, this project gave me experience beyond application development alone.

Building applications helped me understand:

```text
Frontend
   |
   v
Backend
   |
   v
Database
```

Building and operating the production infrastructure expanded that understanding to:

```text
Users
  |
  v
DNS / SSL
  |
  v
Production Server
  |
  +---------+---------+---------+
  |         |         |         |
  v         v         v         v
Web Apps   APIs    Databases   Storage
                      |           |
                      v           v
                   MongoDB      MinIO

                      +
                    Redis
```

Working across both sides gives me a broader understanding of how an application moves from:

**Development → Deployment → Infrastructure → Production → Scaling → Maintenance**

---

# Key Learning

One of the most valuable outcomes of this project was understanding that deploying an application is only one part of production engineering.

A reliable production platform also requires:

* Infrastructure planning
* Security
* Resource management
* Storage design
* Database management
* Caching
* SSL
* DNS
* Backup planning
* Monitoring
* Troubleshooting
* Capacity planning
* Continuous maintenance

Managing these areas alongside software development has strengthened my experience across both **Full Stack Development and DevOps Engineering**.

---

# Security & Confidentiality

This infrastructure belongs to a company production environment.

For security reasons, this repository intentionally does **not** publish:

* Production server IP addresses
* Server hostname
* SSH port
* SSH configuration
* Root credentials
* cPanel credentials
* WHM credentials
* Database passwords
* MongoDB credentials
* Redis authentication information
* MinIO credentials
* Access keys
* Secret keys
* API keys
* `.env` files
* Internal domains
* Customer domains
* Customer information
* Firewall rules
* Private network configuration
* Exact internal ports
* SSL private keys
* Production configuration files
* Database names
* Bucket names
* Internal storage paths
* Backup destinations

The purpose of this repository is to demonstrate the **engineering work and technologies involved**, not expose the production environment.

---

# About Me

## Hari Priyan

**Software Engineer — Full Stack / DevOps**

I work across application development and infrastructure, including:

* Full Stack Development
* Backend Development
* Linux Administration
* DevOps
* Production Deployment
* Server Infrastructure
* Monitoring
* Databases
* Object Storage
* Production Troubleshooting

GitHub: **Haripriyan2003**

---

# Project Status

**Production — Actively Managed**

The infrastructure continues to support production workloads while evolving based on application, storage, security, and scalability requirements.
