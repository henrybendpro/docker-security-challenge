# Docker Security Challenge

This project demonstrates how to deploy a basic web service using Docker while applying strict security controls at both the container and host levels. It includes firewall hardening, privilege reduction, monitoring, and a simulated vulnerability for professional purposes.

---

## Project Overview

- A simple web application is served using an Nginx container.
- The container is hardened with reduced privileges and limited capabilities.
- Host-level firewall rules are enforced using `iptables`.

---

## How to Run the Service

### 1. Install Docker
```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
```

### 2. Prepare the project structure
```bash
mkdir docker-security-challenge
cd docker-security-challenge
mkdir html logs vuln
touch README.md .gitignore
```

### 3. Run the container
```bash
docker run -d --name webapp \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --read-only \
  --user nobody \
  -p 8080:80 \
  -v $(pwd)/html:/usr/share/nginx/html \
  -v $(pwd)/logs:/var/log/nginx \
  nginx
```

---

## Container Hardening

- Dropped all capabilities (`--cap-drop ALL`)
- Disabled privilege escalation (`--security-opt no-new-privileges:true`)
- Mounted the container filesystem as read-only (`--read-only`)
- Used a non-root user (`--user nobody`)
- Exposed only port 8080 to the host

---

## Host Firewall Configuration (`iptables`)

Only the following traffic is allowed:

### Inbound
- SSH (port 22)
- HTTP (port 8080)
- DNS responses (UDP port 53)
- Established and related connections

### Outbound
- DNS requests (UDP port 53)
- Established and related connections

All other traffic is dropped by default:

```bash
# INPUT rules
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -j DROP

# OUTPUT rules
sudo iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -j DROP
```

---

## GitHub Publication Strategy

GitHub requires HTTPS (port 443) for repository access. To comply with the exercise constraints while still publishing the project:

- The project was cloned and pushed to GitHub before applying firewall restrictions.
- Alternatively, port 443 was temporarily opened during deployment and closed immediately after.

This ensures secure publication without compromising the exercise’s security requirements.

---

## Repository

**Name**: `docker-security-challenge`
# docker-security-challenge
# docker-security-challenge
