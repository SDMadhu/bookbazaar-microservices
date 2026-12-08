# BookBazaar - Deployment Guide

> **Status: placeholder.** This document will be completed in Phase 4 (infrastructure setup) once `docker-compose.yml`, Flyway migrations, and Kafka topic initialization exist. It will cover:
>
> - Prerequisites (Docker Desktop, JDK 21, Maven).
> - `docker compose up` full-stack startup and shutdown.
> - Running infrastructure only in Docker with services launched from IntelliJ (dual mode per requirements §18/Phase 4).
> - Environment variable setup from `.env.example`.
> - Health-check verification steps.
> - Known startup-order dependencies (Postgres/Kafka must be healthy before services start).
