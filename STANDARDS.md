# Technical Standards and Governance Guide

## 1. Data Persistence (DB)
* [cite_start]**Rule:** High-volume read services SHALL use PostgreSQL (RDS) for relational data[cite: 94].
* **Rule:** Event logs and temporary data SHALL use NoSQL databases (e.g., DynamoDB/MongoDB).

## 2. Security (DevSecOps)
* [cite_start]**Rule:** All services SHALL be containerized (Docker) and deployed via AWS Fargate/ECS[cite: 82, 117].
* [cite_start]**Rule:** All new feature branches MUST pass SonarQube quality gates (simulated in Project 3)[cite: 63].

## 3. Communication
* **Rule:** Asynchronous events must be documented using Avro/Schema Registry standards.
* **Rule:** Service-to-service calls MUST use mutual TLS (mTLS) for authorization.