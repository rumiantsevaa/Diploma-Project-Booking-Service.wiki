# System Administration & Security Deliverables Implemented:

## 1. GitHub Project Infrastructure Setup

1. _Creation of a public GitHub repository._
2. _Creation of branch protection rules for the `/main` branch._
3. _Creation of `GitHub secrets` to store sensitive data._
4. _Creation of a `GitHub Actions workflow` pipeline for deployment and security testing._
5. _Creation of a `GitHub Actions workflow` pipeline for monitoring._
6. _Creation of a `GitHub Actions workflow` pipeline for external website availability checks._
7. _Creation of three branches `/main`, `/design`, `/development` to isolate processes._
8. _Implementation of `Personal Access Token (PAT)`._
9. _Creation of versioning automation:_
   - Setting up automatic incremental versioning
   - Creation of a tagging system for releases
   - Implementation of semantic versioning (`major`/`minor`/`patch`)
   - Creation of a mechanism to track successful versions
10. _Creation of a `rollback` and `rerun` mechanism for deployment to ensure continuous website availability and rollback capability._
11. _Saving security reports in the `GitHub Actions` output._
12. _Maintaining a `project.log` for documenting progress, with open licensing under the `MIT License`._
13. _Configuring `GitHub Actions trigger`: by `commit` – for `deploy.yml` (deployment and security testing), scheduled – for `External_Website_Health_Check.yml` (external health checks), and manual trigger – `IPS.yml` (Intrusion Prevention System) for the `GitHub Actions workflow` pipelines._

## 2. Domain Name Purchase and SSL Certificate Implementation

1. _Renting the domain `bbooking.pp.ua` at `nic.ua`._
2. _Cloudflare Configuration:_
   - Configuring `Custom rules` and `IP Access Rules` in `Zone-level Web Application Firewall (WAF)`
   - Activating `Under Attack Mode`
   - Enabling the `Bot Fight Mode` module
   - DNS support for two records: `@-root` and `www` prefixed domain
   - Enabling traffic proxying via `Cloudflare` with `SSL/TLS encryption /Full (strict)`
3. _Configuring `SSL` certificates on the server level via `Let's Encrypt` to encrypt traffic between the server `Nginx` and the `Cloudflare` proxy system._
4. _Setting up tokens for interacting with the `Cloudflare API` for whitelisting `GitHub Actions worker` IPs for security testing._

## 3. AWS Project Infrastructure Setup

1. _Renting an `AWS EC2 instance`._
2. _Setting up automatic SSL certificate renewal on the server level via `cron`._
3. _Setting up automatic log cleanup via `cron`._
4. _Setting up automatic service restart._
5. _Setting up automatic cache cleanup in the `Nginx` container via `cron`._
6. _Implementing `Fail2Ban` for brute-force attack protection:_
   - Configuring rules to block direct access by IP
   - Detecting and creating blocks based on attack patterns for `ssh` and `Nginx` vectors
   - Standardizing permanent log storage for `ssh` and `Nginx`

## 4. Nginx Configuration

1. _Configuring reverse proxy._
2. _Ensuring end-to-end security in conjunction with the `Flask` application, duplicating security headers and access control mechanisms._
3. _Implementing the application-level `Flask nonce` token in headers._
4. _Configuring `SSL/TLS`:_
   - Blocking insecure `HTTP` connections
   - Limiting to `TLSv1.2` and `TLSv1.3`
   - Forcing `HTTPS` connection (`Strict-Transport-Security`)
   - Blocking direct access to the server IP
   - Blocking access to hidden files/directories
   - Configuring caching (separate policies for static and dynamic content)

### Security Header Configuration to Address All Vulnerabilities:

- _Basic security headers (in `Nginx.conf` and `default.conf`):_
  - `X-Frame-Options "DENY"` - protection against clickjacking
  - `X-Content-Type-Options "nosniff" always` - prevention of MIME sniffing
  - `Strict-Transport-Security "max-age=31536000; includeSubDomains"` - forced HTTPS
- _Content-Security-Policy headers with script execution based on the `nonce` generated in the `Flask` app (`'nonce-$csp_nonce'`)_
- _`Cross-Origin` headers for controlling shared access to resources_
- _Extended security policies (`Permissions-Policy`)_

## 5. Docker Infrastructure Setup

1. _Checking/installing `Docker` and `Docker Compose` on the `AWS` server via deployment in `GitHub Actions`._
2. _Creating a `Dockerfile` for the `Flask` app tailored for the `Docker` environment._
3. _Creating a `Dockerfile` for `Nginx-reverse-proxy` tailored for the `Docker` environment._
4. _Writing the container orchestration file `compose.yaml`._
5. _Building `Docker images` in the `GitHub Actions` runtime._
6. _Publishing images to `Docker Hub` via deployment in `GitHub Actions`._
7. _Pulling built images from `Docker Hub` to the `AWS` server via deployment in `GitHub Actions`._
8. _Using `non-root` users with restricted privileges in containers on the server._
9. _Automating the cleanup of unused images on the server._
10. _Setting up `Docker volumes` for persistent data on the server._
11. _Setting up isolated networks (`frontend`/`backend`) via `Docker Compose`._
12. _Automating image testing and enabling the ability to revert to any image due to versioned image storage._
13. _Checking and removing existing images from `Docker Hub` during redeployment with an existing tag (`rerun flag`) on `GitHub Actions`._
14. _Configuring container restart policies (`restart policies`) in `compose.yaml`._
15. _Setting up `healthcheck` for containers in `compose.yaml`._
16. _Using a lightweight base image `alpine` for the `nginx` container and `depends_on` for the `flask` container to ensure proper reverse proxy functionality._
17. _Centralizing management of confidential `Docker` data through `GitHub secrets`._

## 6. Monitoring and Security

### 1. Integration of ZAP Security Scanner

- _Adding `GitHub Actions worker` IP to the `Cloudflare whitelist` for scanning via deployment in `GitHub Actions`._
- _Implementing dynamic `OWASP ZAP` scanning for the site's domain via deployment in `GitHub Actions`._
- _Saving results in the output of the `job: ZAP Scan with Official Stable Image` step via deployment in `GitHub Actions`._

### 2. Netdata Implementation for System Monitoring

- _Configuring `GitHub Actions` for automatic copying of configuration files and installing `Netdata` on the `AWS` server._
- _Setting up operation on the `loopback interface` to prevent external access to the service._
- _Configuring monitoring plugins:_
  - `proc` - processes
  - `diskspace` - disk space
  - `cgroups` - Docker containers
  - `health` - system health monitoring
  - `registry` - metrics registration
- _Setting up email alerts through a `Python` script with `Gmail` app password configuration for sending via `yagmail`._
- _Storing credentials in environment variables._
- _Automatically updating configuration during deployment._
- _Checking service status after installation._
- _Restoring configuration during migration._

# Development Deliverables Implemented Out of Grade:

## 1. Flask Application Development

1. _Creating the core `Flask` application_
2. _Implementing routes and handlers_
3. _Setting up a production server for `Flask` with `WSGI Gunicorn` and an `SQLite` database_
4. _Creating an `html` template according to approved security standards_
5. _Integrating project security and resolving vulnerabilities found during `ZAP` scanning at the `Flask` and `HTML` levels:_
   - Generating one-time `nonce` tokens for `CSP` in the `Python backend` of the app using `Flask` library `g`
   - Implementing security headers at the `backend` app level in the `def add_security_headers` function
   - Implementing the security headers, permissions, and `nonce` (`nonce="{{ g.csp_nonce }}"`) specified in `nginx` at the `frontend` app level in the `html` template
   - Using only local resources (fonts, images, and other `CSS` elements) for enhanced security
   - Parameterized database queries
   - Phone number validation
   - `Cross-Origin Resource Sharing (CORS)` via the `@app.after_request` decorator
6. _Implementing `health-check` endpoints_
7. _Optimizing the website using `.avif` image format and `min.js`_
