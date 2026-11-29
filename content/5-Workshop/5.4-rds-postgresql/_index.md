---
title: "Amazon RDS PostgreSQL 16 Setup"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Amazon RDS PostgreSQL 16 Setup

RDS PostgreSQL stores users, permissions, catalogs, questions, exams, AI jobs, and audit logs. The database is the durable source of business state for both API and worker.

The API and worker reach RDS through the intended security-group path. Database credentials and connection strings remain in managed configuration and are never written into this report.

Before a schema-changing migration, create a manual snapshot and wait for `Available`. Keep the snapshot until the team confirms the deployment.

> **Image placeholder — `5.4-01-rds-available.png`**  
> Capture the database status.

> **Image placeholder — `5.4-02-rds-snapshot.png`**  
> Capture the completed manual snapshot.
