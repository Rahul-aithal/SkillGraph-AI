# Low-Level Design (LLD)

# GraphRAG Job Matching Engine - LLD

## Tech Stack

| Layer      | Technology             |
| ---------- | ---------------------- |
| API        | FastAPI                |
| Graph DB   | Neo4j Community        |
| Vector DB  | Chroma                 |
| Registry   | JSON                   |
| LLM        | Gemini API             |
| Storage    | PostgreSQL             |
| Embeddings | Gemini Embedding Model |
| Frontend   | Next.js                |

---

# 1. Registry Schema

```json
{
  "dbms": {
    "node_id": "CONCEPT_DBMS",
    "type": "CONCEPT"
  },
  "database management system": {
    "node_id": "CONCEPT_DBMS",
    "type": "CONCEPT"
  },
  "mysql": {
    "node_id": "SKILL_MYSQL",
    "type": "SKILL"
  },
  "postgresql": {
    "node_id": "SKILL_POSTGRESQL",
    "type": "SKILL"
  },
  "redis": {
    "node_id": "SKILL_REDIS",
    "type": "SKILL"
  }
}
```

---

# 2. Neo4j Data Model

## Node Types

### Concept Node

```cypher
(:Concept {
    id:"CONCEPT_DBMS",
    name:"Database Management System"
})
```

---

### Skill Node

```cypher
(:Skill {
    id:"SKILL_POSTGRESQL",
    name:"PostgreSQL"
})
```

---

### Project Node

```cypher
(:Project {
    id:"PROJ_FINTECH_001",
    name:"Fintech Platform"
})
```

---

## Relationships

### IS_A

```text
(PostgreSQL)-[:IS_A]->(DBMS)
```

---

### USES

```text
(Project)-[:USES]->(Skill)
```

---

## Example Graph

```text
          DBMS
        /   |   \
      MySQL PG Mongo
         \   |   /
          FintechApp
```

---

# 3. Chroma Vector Payload

```json
{
  "id": "PROJ_FINTECH_001",
  "document": "Built scalable fintech backend using NestJS PostgreSQL Redis JWT Docker AWS S3",
  "metadata": {
    "project_id": "PROJ_FINTECH_001",
    "project_name": "Fintech Platform",
    "embedding_version": "v1"
  }
}
```

---

# 4. PostgreSQL Document Store

```sql
CREATE TABLE projects (
    project_id VARCHAR(64) PRIMARY KEY,
    project_name TEXT NOT NULL,
    github_url TEXT,

    architecture_notes TEXT,
    readme_content TEXT,
    deployment_notes TEXT,
    achievements TEXT,

    created_at TIMESTAMP DEFAULT NOW()
);
```

---

# 5. Query Expansion Algorithm

## Objective

Convert:

```text
DBMS
```

Into:

```text
DBMS PostgreSQL MySQL MongoDB Redis
```

---

## Python Pseudo-Code

```python
def expand_query(tokens):

    expanded_terms = set()

    for token in tokens:

        item = registry.get(token.lower())

        if not item:
            continue

        node_id = item["node_id"]

        expanded_terms.add(token)

        if item["type"] == "CONCEPT":

            skills = neo4j.get_descendant_skills(node_id)

            for skill in skills:
                expanded_terms.add(skill)

        else:
            expanded_terms.add(token)

    return " ".join(expanded_terms)
```

---

# 6. Neo4j Traversal Query

```cypher
MATCH (c:Concept {id:$concept_id})
<-[:IS_A*]-
(s:Skill)

RETURN s.name
```

---

# 7. Semantic Fetch Algorithm

```python
def semantic_fetch(expanded_query):

    embedding = embed(expanded_query)

    results = chroma.query(
        query_embeddings=[embedding],
        n_results=10
    )

    return results
```

---

# 8. End-to-End Retrieval Service

```python
def retrieve_projects(jd_text):

    tokens = extract_tokens(jd_text)

    expanded_query = expand_query(tokens)

    matches = semantic_fetch(expanded_query)

    project_ids = [
        x["metadata"]["project_id"]
        for x in matches
    ]

    projects = sql.fetch_projects(project_ids)

    return {
        "expanded_query": expanded_query,
        "projects": projects
    }
```

---

# 9. FastAPI Endpoint

```python
@router.post("/match")
async def match_jd(request: JDRequest):

    data = retrieve_projects(
        request.job_description
    )

    output = generate_resume_points(
        jd=request.job_description,
        expanded_query=data["expanded_query"],
        projects=data["projects"]
    )

    return output
```

---

# 10. LLM Prompt Structure

## System Prompt

```text
You are an expert technical resume writer.

Your task is to generate truthful resume bullet points.

Rules:

1. Use ONLY the supplied project information.
2. Never invent technologies.
3. Never invent achievements.
4. Never mention skills not present.
5. Focus on architectural alignment.
6. Prioritize overlap with JD requirements.
7. Use strong engineering verbs.
8. Output resume-ready bullets only.
9. Maximum 2 lines per bullet.
10. No explanations.
```

---

## User Prompt Template

```text
JOB DESCRIPTION:

{original_jd}

EXPANDED REQUIREMENTS:

{expanded_query}

PROJECTS:

{project_context}

TASK:

Generate 5 highly tailored resume bullets.

Requirements:

- Highlight exact technology overlap.
- Highlight architecture overlap.
- Mention scale/performance only if explicitly present.
- Do not hallucinate.
- Use ATS-friendly language.
```

---

# 11. Recommended Production Enhancements (V2)

### Hybrid Ranking

```text
Final Score =
0.6 * Vector Similarity
+
0.4 * Graph Overlap Score
```

---

### Skill Importance Weighting

```text
Required Skills = Weight 3
Preferred Skills = Weight 1
```

---

### Multi-Hop Expansion

```text
Backend Development
      ↓
API Development
      ↓
FastAPI
      ↓
Docker
```

---

### Feedback Loop

Store:

```text
JD
Matched Projects
Generated Bullets
User Acceptance Score
```

For future ranking optimization.

---

## Final Architecture Summary

```text
JD
 ↓
NLP Parser
 ↓
Registry Lookup
 ↓
Neo4j Query Expansion
 ↓
Expanded Query
 ↓
Chroma Semantic Search
 ↓
Project IDs
 ↓
PostgreSQL Raw Documents
 ↓
Gemini Prompt
 ↓
Tailored Resume Bullets
```

This design ensures **high recall**, **low hallucination risk**, **fast O(1) normalization**, and **recoverable semantic retrieval** through graph-driven query expansion before vector search.
