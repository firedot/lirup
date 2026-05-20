# lirup
My work experience revolves around installing, maintaining and automating various systems, and most often this is difficult to explain on an interview, thus I have created this repository which holds a small linux-based infrastructure project, in order to servre as a showcase of my abilities 

# Linux Infrastructure Ramp-Up Lab

A practical, production-inspired Linux infrastructure lab for building, operating, securing, monitoring, backing up, and documenting a small multi-server environment.

This repository is intended to be used as the working project space for a hands-on Linux infrastructure ramp-up. It guides the implementation of a realistic environment built from multiple Debian or Ubuntu Server nodes, with SSH access control, network segmentation, web and database services, reverse proxying, TLS, monitoring, centralized logging, backups, automation, security hardening, troubleshooting, and final operational documentation.

The project can be implemented locally with VirtualBox, VMware, or Proxmox; in the cloud with VPS instances; or as a hybrid lab using local virtual machines and a public VPS.

## Project Goals

By completing this lab, the operator should be able to:

- Build and administer multiple Linux servers.
- Configure secure SSH access and non-root administration.
- Design and enforce a simple firewall policy.
- Deploy a web service behind a reverse proxy.
- Install and secure a database server.
- Expose public services through HTTPS while keeping backend services private.
- Add host and service monitoring.
- Centralize logs from multiple systems.
- Implement scheduled, encrypted backups.
- Perform restore tests and failure recovery.
- Automate infrastructure configuration with Ansible.
- Apply baseline Linux security hardening.
- Produce operational documentation suitable for handover or review.

## Target Architecture

The full lab consists of five Linux nodes.

| Hostname | Role | Operating System |
|---|---|---|
| `gateway01` | SSH jump host, firewall, VPN endpoint | Debian Server or Ubuntu Server |
| `web01` | Nginx reverse proxy and static website host | Debian Server or Ubuntu Server |
| `app01` | Application server | Debian Server or Ubuntu Server |
| `db01` | PostgreSQL or MariaDB database server | Debian Server or Ubuntu Server |
| `mon01` | Monitoring and centralized logging server | Debian Server or Ubuntu Server |

A lighter version can be implemented with three nodes.

| Hostname | Role |
|---|---|
| `gateway01` | SSH access and firewall |
| `web01` | Web server and reverse proxy |
| `db01` | Database and backup target |

## Repository Scope

This repository should contain the infrastructure implementation and supporting documentation for the lab. It is structured around staged delivery so each stage produces an operationally useful result before moving to the next one.

Recommended repository contents:

```text
.
+-- README.md
+-- ansible/
|   +-- inventory.ini
|   +-- playbooks/
|   +-- roles/
|   +-- group_vars/
+-- docs/
|   +-- architecture.md
|   +-- network-diagram.md
|   +-- server-inventory.md
|   +-- ip-address-plan.md
|   +-- firewall-rules.md
|   +-- services.md
|   +-- backup-restore.md
|   +-- monitoring.md
|   +-- logging.md
|   +-- security-hardening.md
|   +-- troubleshooting.md
+-- scripts/
|   +-- backup/
|   +-- health-checks/
|   +-- maintenance/
+-- nginx/
|   +-- sites-available/
|   +-- snippets/
+-- app/
|   +-- README.md
+-- database/
|   +-- schema/
|   +-- maintenance/
+-- tests/
    +-- connectivity/
    +-- restore/
    +-- security/
```
## Stage 1: Base Infrastructure

### Objective

Create the Linux servers, configure basic administrative access, and establish a repeatable foundation for the rest of the lab.

### Description

This stage prepares all lab nodes with a supported Debian or Ubuntu Server installation, consistent hostnames, administrative users, SSH key-based access, internal name resolution, base tooling, and time synchronization.

The expected result is that each node can be administered securely over SSH using keys, hostnames resolve correctly inside the lab, and basic system administration tools are available everywhere.

### TODO

- [ ] Install Debian Server or Ubuntu Server on all required lab nodes.
- [ ] Assign the required hostnames: `gateway01`, `web01`, `app01`, `db01`, and `mon01`.
- [ ] Create a non-root administrative user on each node.
- [ ] Configure SSH key-based authentication for the administrative user.
- [ ] Disable direct root SSH login.
- [ ] Configure `/etc/hosts` or internal DNS for lab hostname resolution.
- [ ] Install base administration and troubleshooting tools:
  - [ ] `vim`
  - [ ] `curl`
  - [ ] `wget`
  - [ ] `git`
  - [ ] `htop`
  - [ ] `tmux`
  - [ ] `net-tools`
  - [ ] `dnsutils`
  - [ ] `tcpdump`
  - [ ] `ufw`
  - [ ] `fail2ban`
- [ ] Confirm time synchronization with `timedatectl`.
- [ ] Confirm `systemd-timesyncd` status.
- [ ] Document server inventory in `docs/server-inventory.md`.
- [ ] Document IP address assignments in `docs/ip-address-plan.md`.

### Acceptance Criteria

- [ ] SSH key authentication works for the administrative user on every node.
- [ ] Direct root SSH login is disabled.
- [ ] Internal hostnames resolve successfully.
- [ ] Base packages are installed on all nodes.
- [ ] Time synchronization is active.
- [ ] Server inventory and IP address documentation are complete.

## Stage 2: Network and Firewall Design

### Objective

Make the lab behave like a segmented infrastructure environment with explicit traffic flows and default-deny inbound access.

### Description

This stage defines and enforces the network access model. Public access should be limited to required services, administrative access should be restricted, and backend services should only be reachable by the systems that need them.

Example policy:

| Source | Destination | Allowed Traffic |
|---|---|---|
| Operator workstation | `gateway01` | SSH |
| `gateway01` | All servers | SSH |
| Public internet | `web01` | HTTP and HTTPS |
| `web01` | `app01` | Application port |
| `app01` | `db01` | Database port |
| Any other source | Any destination | Denied unless explicitly documented |

### TODO

- [ ] Choose `ufw` or `nftables` as the host firewall mechanism.
- [ ] Configure default-deny inbound firewall rules.
- [ ] Allow outbound traffic required for package updates and service operation.
- [ ] Allow SSH only from trusted IP addresses or through `gateway01`.
- [ ] Allow HTTP and HTTPS only on `web01`.
- [ ] Allow the application port from `web01` to `app01`.
- [ ] Allow the database port only from `app01` to `db01`.
- [ ] Deny all other unnecessary inbound traffic.
- [ ] Test reachability with `ping` where ICMP is allowed.
- [ ] Test HTTP and HTTPS paths with `curl`.
- [ ] Inspect listening services with `ss -tulpn`.
- [ ] Test port reachability with `nc -zv`.
- [ ] Document the firewall rule table in `docs/firewall-rules.md`.

### Acceptance Criteria

- [ ] Only documented ports are reachable.
- [ ] SSH access follows the defined access path.
- [ ] The database is not reachable from unauthorized hosts.
- [ ] Public access is limited to the intended web entry point.
- [ ] Firewall rules are documented and match the implemented configuration.

## Stage 3: Web Service Deployment

### Objective

Deploy a working website or simple application through the web tier.

### Description

This stage introduces the first user-facing service. The lab can use a static Nginx site on `web01`, or a simple application hosted on `app01` and exposed through `web01` as a reverse proxy.

Supported implementation paths:

- Static site served directly by Nginx on `web01`.
- Simple application served by an application runtime on `app01`, proxied by Nginx on `web01`.

For the application path, a typical stack is:

- Nginx on `web01`.
- Flask application on `app01`.
- Gunicorn managed by `systemd`.
- PostgreSQL or MariaDB on `db01`.

### TODO

- [ ] Install Nginx on `web01`.
- [ ] Enable and start the Nginx service.
- [ ] Create the web document root at `/var/www/lab` when using the static-site path.
- [ ] Create a test page at `/var/www/lab/index.html` when using the static-site path.
- [ ] Configure an Nginx server block for the lab site.
- [ ] Deploy the application runtime on `app01` when using the application path.
- [ ] Configure the application as a `systemd` service when using the application path.
- [ ] Configure Nginx to proxy traffic from `web01` to `app01` when using the application path.
- [ ] Confirm the service responds locally on the expected host and port.
- [ ] Confirm the service responds through `web01`.
- [ ] Document web service configuration in `docs/services.md`.

### Acceptance Criteria

- [ ] The website or application is reachable through `web01`.
- [ ] Backend application services are not exposed publicly.
- [ ] Nginx is enabled and running.
- [ ] Service configuration is documented.

## Stage 4: Database Server

### Objective

Install, configure, and secure a database server for the application layer.

### Description

This stage adds persistent data storage. The database must run on `db01`, use a dedicated application database and least-privilege user, and only accept connections from the application server.

Supported database engines:

- PostgreSQL.
- MariaDB.

### TODO

- [ ] Install PostgreSQL or MariaDB on `db01`.
- [ ] Enable and start the database service.
- [ ] Create the application database.
- [ ] Create a least-privilege application database user.
- [ ] Grant only the privileges required by the application.
- [ ] Configure database listening addresses appropriately.
- [ ] Restrict database access to `app01`.
- [ ] Validate database connectivity from `app01`.
- [ ] Confirm the database port is not publicly reachable.
- [ ] Add database backup commands or scripts under `scripts/backup/`.
- [ ] Document database configuration and access rules in `docs/services.md`.

### Acceptance Criteria

- [ ] The application database exists.
- [ ] A least-privilege application user exists.
- [ ] Only `app01` can connect to the database service.
- [ ] Database connectivity has been tested.
- [ ] Initial database backup procedure is documented.

## Stage 5: TLS and Reverse Proxy

### Objective

Expose the user-facing service securely over HTTPS while keeping backend services private.

### Description

This stage configures a domain or subdomain, obtains a TLS certificate, and finalizes Nginx reverse proxy behavior. HTTP traffic should be redirected to HTTPS, and Nginx should preserve useful forwarding headers for the backend service.

### TODO

- [ ] Point a domain or subdomain to the public address of `web01`.
- [ ] Install Certbot on `web01`.
- [ ] Request a TLS certificate for the lab domain.
- [ ] Configure Nginx to use the issued certificate.
- [ ] Configure HTTP-to-HTTPS redirection.
- [ ] Configure Nginx reverse proxy settings for the application endpoint.
- [ ] Set required proxy headers, including `Host` and `X-Real-IP`.
- [ ] Validate certificate renewal configuration.
- [ ] Test HTTPS access from a browser and with `curl`.
- [ ] Document TLS and reverse proxy configuration in `docs/services.md`.

### Acceptance Criteria

- [ ] The lab site is reachable over HTTPS.
- [ ] HTTP requests redirect to HTTPS.
- [ ] TLS certificate renewal is configured.
- [ ] Backend services remain private.
- [ ] Reverse proxy behavior is documented.

## Stage 6: Monitoring

### Objective

Add visibility into host health, service status, and basic infrastructure behavior.

### Description

This stage implements monitoring so problems can be detected before users report them. A simple implementation may use Netdata on each node. A more advanced implementation may use Prometheus, Node Exporter, and Grafana.

Metrics to monitor:

- CPU usage.
- Memory usage.
- Disk usage.
- Network traffic.
- Service availability.
- Open ports.
- Database status.
- Nginx request activity.

### TODO

- [ ] Choose the monitoring approach: Netdata or Prometheus with Grafana.
- [ ] Install monitoring agents or exporters on the required nodes.
- [ ] Configure `mon01` as the monitoring server when using a centralized stack.
- [ ] Add host-level CPU, memory, disk, and network metrics.
- [ ] Add service availability checks.
- [ ] Add database health checks.
- [ ] Add Nginx monitoring where supported.
- [ ] Create or configure a dashboard for infrastructure health.
- [ ] Validate that host failures or stopped services are visible in monitoring.
- [ ] Document monitoring setup in `docs/monitoring.md`.

### Acceptance Criteria

- [ ] Monitoring data is visible for the required nodes.
- [ ] Critical host metrics are collected.
- [ ] Core service status is visible.
- [ ] A monitoring dashboard exists.
- [ ] Monitoring documentation is complete.

## Stage 7: Centralized Logging

### Objective

Collect logs from multiple servers in one place for troubleshooting and operational review.

### Description

This stage centralizes logs on `mon01` or a logging stack. A simple implementation may use `rsyslog` forwarding. A more advanced implementation may use Loki, Promtail, and Grafana.

Logs to collect:

- SSH login attempts.
- Nginx access logs.
- Nginx error logs.
- Application logs.
- Database logs.
- System logs.

### TODO

- [ ] Choose the logging approach: `rsyslog` forwarding or Loki with Promtail.
- [ ] Configure `mon01` as the central log receiver.
- [ ] Forward system logs from each node.
- [ ] Forward SSH authentication logs.
- [ ] Forward Nginx access and error logs from `web01`.
- [ ] Forward application logs from `app01`.
- [ ] Forward database logs from `db01`.
- [ ] Validate log arrival from each node.
- [ ] Test searching or filtering centralized logs.
- [ ] Document logging setup in `docs/logging.md`.

### Acceptance Criteria

- [ ] Logs from all required nodes are available centrally.
- [ ] SSH, web, application, database, and system logs are collected.
- [ ] Centralized logs can be searched or filtered.
- [ ] Logging documentation is complete.

## Stage 8: Backups and Recovery

### Objective

Implement backups and prove that the lab can be restored from them.

### Description

This stage distinguishes backup creation from actual recoverability. The lab must back up application files, database data, and critical configuration, then perform restore tests to confirm that backups are usable.

### TODO

- [ ] Back up application files.
- [ ] Back up database dumps.
- [ ] Back up Nginx configuration.
- [ ] Store backups on another server or remote storage target.
- [ ] Encrypt backups.
- [ ] Schedule backup jobs with cron or `systemd` timers.
- [ ] Implement backup retention rules.
- [ ] Test restoring the database from backup.
- [ ] Test restoring application files from backup.
- [ ] Test restoring Nginx configuration from backup.
- [ ] Document backup and restore procedures in `docs/backup-restore.md`.

### Acceptance Criteria

- [ ] Scheduled backups run successfully.
- [ ] Backup files are stored outside the source service path.
- [ ] Backups are encrypted.
- [ ] Restore tests have been performed.
- [ ] Restore procedure documentation includes commands, expected output, and validation steps.

## Stage 9: Automation with Ansible

### Objective

Make the infrastructure reproducible and reduce manual configuration drift.

### Description

This stage converts repeated manual setup into Ansible inventory, playbooks, roles, and variables. The goal is to rebuild or reconfigure the lab consistently without repeating every command by hand.

Ansible should cover:

- User creation.
- SSH configuration.
- Package installation.
- Firewall rules.
- Nginx setup.
- Database setup.
- Monitoring agents.
- Logging agents.
- Backup scripts.

### TODO

- [ ] Create `ansible/inventory.ini` with groups for gateway, web, app, database, and monitoring nodes.
- [ ] Create a base server playbook for common packages and settings.
- [ ] Automate administrative user creation.
- [ ] Automate SSH hardening settings.
- [ ] Automate package installation.
- [ ] Automate firewall configuration.
- [ ] Automate Nginx installation and configuration.
- [ ] Automate database installation and baseline configuration.
- [ ] Automate monitoring agent deployment.
- [ ] Automate logging agent deployment.
- [ ] Automate backup script deployment and scheduling.
- [ ] Store environment-specific variables under `ansible/group_vars/`.
- [ ] Test playbooks against the lab environment.
- [ ] Document Ansible usage in `ansible/README.md`.

### Acceptance Criteria

- [ ] Ansible inventory represents the lab nodes correctly.
- [ ] Common configuration can be applied with Ansible.
- [ ] Service-specific configuration can be applied with Ansible.
- [ ] Re-running playbooks is safe and repeatable.
- [ ] Ansible usage is documented.

## Stage 10: Security Hardening

### Objective

Improve the lab's operational security and align it more closely with a defensible production system.

### Description

This stage applies baseline hardening measures, reviews exposed services, audits configuration, and documents incident response steps. The lab should minimize unnecessary access, reduce credential risk, and provide clear operational guidance for common security events.

### TODO

- [ ] Disable password-based SSH login.
- [ ] Confirm root SSH login is disabled.
- [ ] Configure `fail2ban`.
- [ ] Configure automatic security updates.
- [ ] Confirm firewall default-deny inbound rules.
- [ ] Review open ports on every node.
- [ ] Run Lynis for a baseline security audit.
- [ ] Review sudo access and restrict it where appropriate.
- [ ] Rotate lab credentials.
- [ ] Review service users and permissions.
- [ ] Confirm backups are encrypted.
- [ ] Document incident response steps in `docs/security-hardening.md`.
- [ ] Create a security hardening checklist in `docs/security-hardening.md`.

### Acceptance Criteria

- [ ] SSH authentication is key-based only.
- [ ] Root SSH login is disabled.
- [ ] Failed login protection is active.
- [ ] Automatic security updates are configured.
- [ ] Open ports are reviewed and documented.
- [ ] Security audit output has been reviewed.
- [ ] Incident response documentation is complete.

## Stage 11: Troubleshooting and Failure Simulation

### Objective

Practice operational recovery by intentionally breaking and restoring parts of the lab.

### Description

This stage turns the lab from a setup exercise into operational training. The operator should use monitoring, logs, backups, and service knowledge to detect, diagnose, recover, and document failures.

Failure simulations:

- Break Nginx configuration intentionally.
- Restore Nginx service.
- Delete the application directory.
- Restore application files from backup.
- Stop the database.
- Detect the database failure through monitoring.
- Recover the database service.
- Document root cause and recovery steps.

### TODO

- [ ] Intentionally introduce a controlled Nginx configuration failure.
- [ ] Detect the failure through service status, logs, or monitoring.
- [ ] Restore Nginx configuration and service availability.
- [ ] Delete or move the application directory in a controlled test.
- [ ] Restore application files from backup.
- [ ] Stop the database service.
- [ ] Confirm the failure appears in monitoring.
- [ ] Recover the database service.
- [ ] Record commands used during diagnosis and recovery.
- [ ] Document root cause, impact, detection method, resolution, and prevention notes in `docs/troubleshooting.md`.

### Acceptance Criteria

- [ ] Each simulated failure is detected.
- [ ] Each simulated failure is recovered.
- [ ] Recovery steps are documented.
- [ ] Monitoring and logs are used during troubleshooting.
- [ ] Backup restoration is proven through at least one destructive restore test.

## Final Deliverables

The completed project should produce the following deliverables:

- [ ] Network diagram.
- [ ] Server inventory.
- [ ] IP address plan.
- [ ] Firewall rule table.
- [ ] Service documentation.
- [ ] Backup and restore procedure.
- [ ] Monitoring dashboard.
- [ ] Ansible repository.
- [ ] Security hardening checklist.
- [ ] Troubleshooting notes.

## Suggested Timeline

### 4-Week Version

| Week | Focus |
|---|---|
| Week 1 | Linux basics, SSH, networking, firewall |
| Week 2 | Nginx, application deployment, database |
| Week 3 | TLS, monitoring, logging, backups |
| Week 4 | Ansible, hardening, recovery test |

### 8-Week Version

| Week | Focus |
|---|---|
| Week 1 | Linux installation, users, permissions, systemd |
| Week 2 | Networking, SSH, DNS, firewalls |
| Week 3 | Web server and reverse proxy |
| Week 4 | Database and application deployment |
| Week 5 | TLS, certificates, domain setup |
| Week 6 | Monitoring and logging |
| Week 7 | Backups and restore |
| Week 8 | Ansible and security hardening |

## Skills Covered

### Linux Administration

- Filesystem layout.
- Users and groups.
- Permissions.
- `systemd` services.
- Package management.
- Logs.
- Shell scripting.
- Process management.
- Disk usage and storage.
- Cron and `systemd` timers.

### Networking

- IP addressing.
- DNS and hostname resolution.
- Firewalls.
- Ports.
- SSH access.
- Reverse proxying.
- VPN basics.
- Network troubleshooting with `ss`, `ip`, `dig`, `curl`, and `tcpdump`.

### Services

- Nginx.
- PostgreSQL or MariaDB.
- Simple application service.
- Prometheus and Grafana, or Netdata.
- Loki and Promtail, or simpler log aggregation.
- Backup jobs.

### Security

- SSH key-based login.
- Disabled root SSH login.
- Firewall rules.
- Least-privilege users.
- Service isolation.
- Automatic security updates.
- Basic intrusion detection.
- Backup encryption.

### Automation

- Bash scripts.
- Ansible playbooks and roles.
- Git-based configuration tracking.

## Validation Commands

Use these commands throughout the project to validate configuration and troubleshoot issues.

### Service Status

```bash
systemctl status <service-name>
journalctl -u <service-name>
journalctl -u <service-name> -b
systemctl cat <service-name>
```

### Network and Ports

```bash
ss -tulpn
ip addr
ip route
ping <host>
curl http://<host>
nc -zv <host> <port>
```

### DNS

```bash
dig <name>
nslookup <name>
host <name>
resolvectl status
cat /etc/resolv.conf
```

### Disk Usage

```bash
df -h
du -sh /*
du -sh /var/*
find /var/log -type f -size +100M
journalctl --disk-usage
```

### CPU and Process Review

```bash
top
htop
ps aux --sort=-%cpu | head
uptime
systemctl status
```

### Firewall Review

```bash
sudo ufw status verbose
sudo nft list ruleset
```

## Practical Skills Evaluation

Before starting the full lab, an operator can be evaluated with a short practical task: configure a secure Nginx web server on a fresh Linux VM.

### Requirements

- [ ] Create a user named `deploy`.
- [ ] Add `deploy` to the sudo group.
- [ ] Configure SSH key-based login for `deploy`.
- [ ] Disable root SSH login.
- [ ] Install Nginx.
- [ ] Create a custom web page at `/var/www/lab/index.html`.
- [ ] Configure Nginx to serve the page.
- [ ] Enable the firewall.
- [ ] Allow only SSH, HTTP, and HTTPS.
- [ ] Show evidence that the site works with `curl http://localhost`.
- [ ] Show listening ports with `ss -tulpn`.
- [ ] Show Nginx service status with `systemctl status nginx`.

### Evaluation Areas

| Area | What to Check |
|---|---|
| Linux basics | Correct user creation, sudo access, and file placement |
| SSH | Uses keys and avoids insecure root login |
| Web service | Nginx is installed, enabled, and working |
| Firewall | Correct inbound rules are configured |
| Troubleshooting | Can inspect logs and service status |
| Documentation | Can explain what was changed and why |

## Definition of Done

The project is complete when:

- [ ] All selected lab nodes are built and reachable through the approved access path.
- [ ] Firewall rules enforce the documented network policy.
- [ ] A web service is reachable through `web01`.
- [ ] Backend services are private and reachable only from authorized nodes.
- [ ] TLS is configured for the public endpoint.
- [ ] Monitoring shows host and service health.
- [ ] Centralized logging collects logs from the required nodes.
- [ ] Backups are scheduled, encrypted, and restorable.
- [ ] Ansible can apply core configuration repeatably.
- [ ] Security hardening is implemented and documented.
- [ ] Failure simulation has been completed and documented.
- [ ] Final project documentation is committed to the repository.

## Operating Principles

- Prefer least privilege for users, services, and network access.
- Keep public exposure limited to required entry points.
- Document implemented state, not intended state.
- Validate every major change with commands and captured evidence.
- Treat backups as incomplete until restore has been tested.
- Keep automation idempotent and safe to re-run.
- Use monitoring and logs during troubleshooting rather than guessing.
