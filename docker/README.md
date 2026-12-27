# Docker & Kubernetes

Containerized multi-service stacks, Kubernetes deployments, and production-ready CI/CD apps.

## Overview

Three stages: Docker Compose multi-service stacks, a Kubernetes sample application, and production todo applications with CI pipelines.

## Stack

- Docker, Docker Compose, Kubernetes
- Node.js, PHP, Apache, Nginx
- MongoDB, MariaDB, PostgreSQL, Redis
- GitLab CI, GitHub Actions

## Layout

```text
docker/
├── compose/
│   ├── nodejs-mongodb/
│   ├── php-apache-mariadb/
│   └── multi-service/
├── k8s/
│   └── quote-app/
└── projects/
    ├── todo-app/
    └── todo-production/
```

## Run

```bash
cd docker/projects/todo-app
docker compose up -d
```

```bash
cd docker/k8s/quote-app
docker compose -f compose.yaml up --build
```

Open any lab README for build and access details.
