# Jenkins Deployment – CORIOTLAB

This repository contains the Docker Compose configuration used to deploy **Jenkins** as part of the CORIOTLAB infrastructure.

## Overview

The purpose of this repository is to provide a reproducible and containerized Jenkins setup using Docker Compose.

Jenkins is used for:

- Continuous Integration (CI)
- Automated builds
- Pipeline orchestration
- Deployment automation
- Integration with Docker and infrastructure services

Currently, this repository only stores the `docker-compose.yml` file required to run Jenkins.

---

## Requirements

- Docker
- Docker Compose (v2 recommended)

Verify installation:

```bash
docker --version
docker compose version
```

---

## Deployment

### Start Jenkins

From the repository root directory:

```bash
docker compose up -d
```

This command will:

- Pull the Jenkins image (if not already available locally)
- Create the required Docker volumes
- Start the Jenkins container in detached mode

### Stop Jenkins

```bash
docker compose down
```

To remove volumes as well:

```bash
docker compose down -v
```

---

## Access Jenkins

After deployment, Jenkins will be available at:

```
http://<server-ip>:<configured-port>
```

To retrieve the initial admin password:

```bash
docker logs <jenkins-container-name>
```

---

## Project Context

This repository is part of the **CORIOTLAB** infrastructure ecosystem, focused on containerized services, DevOps automation, and distributed system deployment.

Developed by  
**Juan Carlos Morales**
