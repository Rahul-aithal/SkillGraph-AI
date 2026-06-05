# High-Level Design (HLD)

# GraphRAG Job Matching Engine

## 1. System Overview

### Objective

The GraphRAG Job Matching Engine analyzes an incoming Job Description (JD), identifies required technologies and architectural concepts, matches them against a user's engineering projects, and generates highly tailored resume bullet points that emphasize direct architectural alignment.

The core challenge is avoiding semantic retrieval failures caused by abstraction mismatches.

Example:

```text
JD:
"Experience with Database Management Systems"

Project:
"Built a fintech platform using MySQL"

Traditional Vector Search:
May miss the project because "DBMS" and "MySQL" are semantically distant.

GraphRAG:
DBMS → MySQL, PostgreSQL, MongoDB, Redis

Expanded Query:
"Database Management System MySQL PostgreSQL MongoDB Redis"

Result:
Project is retrieved successfully.
```

This architecture combines:

* Symbolic Retrieval (Graph DB)
* Semantic Retrieval (Vector DB)
* Generative Reasoning (LLM)

---

## 2. High-Level Architecture

```text
                    ┌──────────────────┐
                    │ Job Description  │
                    └─────────┬────────┘
                              │
                              ▼
                   ┌────────────────────┐
                   │ NLP Parser Service │
                   └─────────┬──────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Registry Lookup │
                    │ (HashMap O(1))  │
                    └────────┬────────┘
                             │
               ┌─────────────┴─────────────┐
               ▼                           ▼
       Concept Nodes                Skill Nodes
               │                           │
               ▼                           │
       ┌────────────────┐                  │
       │ Neo4j Graph DB │                  │
       └───────┬────────┘                  │
               │                           │
               └─────────────┬─────────────┘
                             ▼
                   Expanded Skill Set
                             │
                             ▼
                    ┌────────────────┐
                    │ Chroma Vector  │
                    │ Search Engine  │
                    └───────┬────────┘
                            │
                            ▼
                Matching Project IDs
                            │
                            ▼
                 ┌───────────────────┐
                 │ Document Store DB │
                 └─────────┬─────────┘
                           │
                           ▼
                  Raw Project Content
                           │
                           ▼
                   ┌──────────────┐
                   │ Gemini LLM   │
                   └──────┬───────┘
                          │
                          ▼
               Tailored Resume Bullets
```

---

# 3. Core Components

---

## A. NLP Parser

### Responsibilities

* Clean Job Description
* Remove stopwords
* Extract n-grams
* Detect technical entities

### Example

Input:

```text
Experience building scalable backend systems using DBMS technologies.
```

Output:

```json
[
  "scalable backend",
  "backend systems",
  "dbms",
  "technologies"
]
```

---

## B. Registry (HashMap)

### Purpose

Fast normalization layer.

Instead of querying Neo4j for every token:

```text
"postgres"
"postgresql"
"pgsql"
```

All map to:

```text
SKILL_POSTGRESQL
```

Lookup complexity:

```text
O(1)
```

---

## C. Graph Database (Neo4j)

### Purpose

Convert abstract concepts into concrete implementation skills.

Example:

```text
CONCEPT_DBMS
    ├── MySQL
    ├── PostgreSQL
    ├── MongoDB
    └── Redis
```

The graph acts as the system's knowledge taxonomy.

---

## D. Vector Database (Chroma)

### Purpose

Store embeddings of project summaries.

Not raw markdown.

Not resumes.

Only clean architectural descriptions.

Example:

```text
Built a fintech platform with NestJS,
PostgreSQL, Redis caching and JWT auth.
```

Embedding this dense summary produces higher retrieval quality.

---

## E. Document Store

### Purpose

Store complete project details.

Examples:

* README
* Architecture notes
* Features
* Deployment notes
* Achievements

This prevents vector pollution while preserving context.

---

## F. LLM Engine (Gemini)

### Purpose

Generate final resume bullets.

Input:

* Expanded JD
* Retrieved projects
* Raw project content

Output:

```text
• Designed and deployed scalable backend services using NestJS and PostgreSQL,
aligning with enterprise database management requirements.
```

---

# 4. Data Ingestion Pipeline

When a user adds a project, all storage layers are updated simultaneously.

## Step 1: Project Submission

```text
README
Architecture Notes
Tech Stack
Achievements
```

↓

---

## Step 2: NLP Extraction

Extract:

```text
NestJS
PostgreSQL
Redis
Docker
AWS S3
JWT
```

↓

---

## Step 3: Registry Normalization

```text
postgres
postgresql
pgsql

→ SKILL_POSTGRESQL
```

↓

---

## Step 4: Neo4j Graph Updates

Create:

```text
(Project)-[:USES]->(Skill)

FintechApp
    USES
PostgreSQL
```

↓

---

## Step 5: Summary Generation

Create dense retrieval text.

```text
Built scalable fintech backend using
NestJS, PostgreSQL, Redis caching,
JWT authentication and Docker deployment.
```

↓

---

## Step 6: Embedding Creation

```text
text
  → embedding
  → Chroma
```

↓

---

## Step 7: Store Full Project

Save raw content into SQL.

```text
README
Architecture
Features
Deployment
Metrics
```

---

# 5. Retrieval & Query Expansion Pipeline

---

## Step 1

User submits JD.

```text
Need experience with DBMS and backend systems.
```

---

## Step 2

NLP extracts terms.

```text
DBMS
backend systems
```

---

## Step 3

Registry classification.

```text
DBMS → CONCEPT
backend systems → CONCEPT
```

---

## Step 4

Graph Expansion

Neo4j traversal:

```text
DBMS
 ├─ MySQL
 ├─ PostgreSQL
 ├─ MongoDB
 └─ Redis
```

---

## Step 5

Expanded Query Construction

Original:

```text
DBMS backend systems
```

Expanded:

```text
DBMS backend systems
MySQL PostgreSQL MongoDB Redis
NestJS Express FastAPI
```

---

## Step 6

Semantic Search

Search Chroma using:

```text
Expanded Query
```

Retrieve Top-K projects.

---

## Step 7

Fetch Full Context

Using Project IDs:

```text
SELECT *
FROM projects
WHERE id IN (...)
```

---

## Step 8

LLM Processing

Inputs:

* Original JD
* Expanded JD
* Retrieved Projects
* Raw Project Content

---

## Step 9

Generate Resume Bullets

Output:

```text
• Developed backend services using NestJS and PostgreSQL,
demonstrating experience with database management systems.

• Implemented Redis caching layers to improve
API performance and scalability.
```

---

# 6. Key Architectural Decisions

---

## Why Query Expansion?

### Problem

Vector retrieval operates on semantic proximity.

Abstractions often lose specificity.

Example:

```text
Query:
Database Systems

Project:
MySQL
```

No guarantee of retrieval.

---

### Query Expansion Solution

Before semantic search:

```text
Database Systems

→

Database Systems
MySQL
PostgreSQL
MongoDB
Redis
```

The vector search now contains explicit anchor terms.

---

## Why Not Post-Search Intersection?

Alternative:

```text
1. Vector Search
2. Retrieve Results
3. Graph Filter
```

Problems:

### Failure Mode

If MySQL project never appears in Top-K:

```text
Vector Search Misses Project
```

Graph filtering cannot recover it.

The project is already lost.

---

### Query Expansion Advantage

```text
Graph First
Vector Second
```

The vector search sees enriched intent before retrieval.

Benefits:

* Higher Recall
* Better Ranking
* Lower False Negatives
* Deterministic Concept Resolution

---

## Architectural Principle

```text
Graph = Explicit Knowledge

Vector = Semantic Understanding

LLM = Language Generation
```

Each layer solves a different problem.

---

This design ensures **high recall**, **low hallucination risk**, **fast O(1) normalization**, and **recoverable semantic retrieval** through graph-driven query expansion before vector search.
