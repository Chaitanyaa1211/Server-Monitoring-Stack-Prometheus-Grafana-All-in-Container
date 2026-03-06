# Docker Monitoring Stack (Prometheus + Grafana)

## Overview

This project demonstrates a monitoring stack using Docker Compose.

It collects server metrics and visualizes them using Grafana dashboards.

## Architecture

Node Exporter → Prometheus → Grafana

## Technologies

* Docker
* Prometheus
* Grafana
* Node Exporter

## Setup

Clone repository

```
git clone <repo>
cd docker-monitoring-stack
```

Start containers

```
docker compose up -d
```

## Access Services

Prometheus

```
http://server-ip:9090
```

Grafana

```
http://server-ip:3001
```

Login

```
admin / admin
```

## Dashboard

Import Grafana dashboard ID:

```
1860
```

This displays system metrics including CPU, memory, disk, and network usage.

## DevOps Concepts

* Infrastructure monitoring
* Metrics collection
* Observability
* Containerized monitoring stack

