---
draft: true
title: "Backend and RDS"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Backend API and PostgreSQL on RDS

## Backend responsibility

The backend is the trust boundary for application operations. It validates authenticated requests, checks application permissions, applies business rules, reads and writes PostgreSQL, and creates AI jobs when generation is requested.

> **Image placeholder — `5.4-01-ec2-running.png`**  
> Capture the EC2 instance in the Running state and show only the necessary instance information.

## EC2 runtime

The API and worker run on EC2 in the current demonstration environment. Systems Manager is preferred for administration so the team can avoid exposing SSH access unnecessarily. The instance profile provides temporary AWS permissions to the running software.

The service layout should be documented clearly: API process, worker process, Nginx fallback, release directories, and logs. Do not publish private IPs or connection strings in the report.

## RDS PostgreSQL data model

RDS stores users, permissions, subjects, questions, exams, AI job records, and audit information. The API uses the database for durable state; the queue is not the source of truth for whether a job ultimately succeeded.

## Migration and snapshot safety

Schema migrations must be treated as a deployment risk. Before a migration that changes tables or columns, create a manual RDS snapshot and confirm its status becomes `Available`. The snapshot name should include the purpose and date, for example `before-backend-deploy-YYYYMMDD`.

Do not delete the snapshot immediately after the deployment. Keep it until the team confirms the release and migration are healthy.

> **Image placeholder — `5.4-02-rds-available.png`**  
> Capture the RDS instance in the Available state.

> **Image placeholder — `5.4-03-rds-manual-snapshot.png`**  
> Capture the Manual snapshots page showing the completed snapshot. Hide unnecessary account or network identifiers.

## Evidence checklist

- [ ] EC2 running.
- [ ] Systems Manager node online.
- [ ] RDS PostgreSQL available.
- [ ] Manual snapshot completed before a schema-changing deployment.
- [ ] No password, connection string, private key, or secret value visible.
