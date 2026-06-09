# Single Question Pipeline

This document describes the proposed flow for answering **one user question** through a sequence of specialized agents.

> Documentation-only update: this file defines the design only. No code behavior was changed.

## Goal

Build a simple, traceable pipeline that takes a single user question and returns a grounded response with validation and citations.

## End-to-End Flow

```text
User Question
   ↓
Router Agent
   ↓
Planner Agent
   ↓
Retrieval Agent
   ↓
Metadata Extraction Agent
   ↓
Comparison / Answer Agent
   ↓
Validation Agent
   ↓
Citation Agent
   ↓
Response Agent
```

## Sequence Overview

### 1) User Question
The pipeline begins with a single natural-language question from the user.

**Input**
- raw user text

**Output**
- normalized question payload

**Suggested payload**
```json
{
  "question": "What caused the temperature anomaly in DL1?",
  "user_context": {},
  "request_id": "optional-id"
}
```

---

### 2) Router Agent
The Router Agent decides how the question should be handled.

**Responsibilities**
- classify the question type
- determine whether the request is answerable from available repository content
- route the request into the correct pipeline branch
- apply high-level safety or scope checks

**Input**
- normalized question payload

**Output**
- routing decision
- scope definition for the rest of the pipeline

**Example output**
```json
{
  "question_type": "document-grounded-analysis",
  "domain": "DL1",
  "route": "standard_rag_pipeline",
  "constraints": ["use_workspace_documents_only"]
}
```

---

### 3) Planner Agent
The Planner Agent converts the routing decision into an execution plan.

**Responsibilities**
- decompose the question into retrieval tasks
- identify information needed to answer the question
- define search priorities and reasoning steps
- specify what evidence must be collected before answering

**Input**
- question payload
- routing decision

**Output**
- structured plan

**Example output**
```json
{
  "goal": "Explain the temperature anomaly in DL1",
  "subtasks": [
    "find references to anomaly events",
    "locate process or incident reports",
    "extract supporting metadata from available files",
    "compare evidence across sources"
  ],
  "evidence_requirements": [
    "timestamp",
    "source file",
    "observed anomaly description",
    "possible cause"
  ]
}
```

---

### 4) Retrieval Agent
The Retrieval Agent finds candidate source material relevant to the plan.

**Responsibilities**
- search across available files and extracted text
- rank documents or chunks by relevance
- return traceable source references
- avoid over-retrieval when confidence is already sufficient

**Input**
- execution plan
- workspace/document index

**Output**
- ranked evidence set

**Expected artifacts**
- matched files
- relevant excerpts or chunk ids
- retrieval scores

**Example output**
```json
{
  "results": [
    {
      "file": "raw/DL1/anomaly_report.pdf",
      "chunk_id": "anomaly_report:3",
      "score": 0.94,
      "excerpt": "...temperature exceeded expected operating range..."
    },
    {
      "file": "raw/DL1/process_report.pdf",
      "chunk_id": "process_report:8",
      "score": 0.83,
      "excerpt": "...cooling cycle interruption was observed..."
    }
  ]
}
```

---

### 5) Metadata Extraction Agent
The Metadata Extraction Agent structures the retrieved evidence.

**Responsibilities**
- extract document metadata such as file name, date, author, section, and entity references
- identify timestamps, measurements, anomalies, and operational terms
- convert raw excerpts into machine-usable fields for downstream comparison

**Input**
- ranked evidence set

**Output**
- structured evidence records

**Example output**
```json
{
  "records": [
    {
      "file": "raw/DL1/anomaly_report.pdf",
      "document_type": "anomaly_report",
      "event_date": "unknown",
      "entities": ["DL1", "temperature anomaly"],
      "measurements": [
        {
          "type": "temperature",
          "value": "above threshold"
        }
      ]
    }
  ]
}
```

---

### 6) Comparison / Answer Agent
This stage compares the structured evidence and drafts the grounded answer.

**Responsibilities**
- reconcile overlapping or conflicting evidence
- determine which evidence is strongest
- identify the most likely answer supported by sources
- write a draft response tied to evidence
- explicitly note uncertainty when evidence is incomplete

**Input**
- structured evidence records
- original plan
- original question

**Output**
- answer draft
- reasoning summary
- unresolved gaps

**Example output**
```json
{
  "draft_answer": "The anomaly was most likely caused by an interruption in the cooling cycle, supported by the anomaly report and process report.",
  "supporting_points": [
    "The anomaly report describes temperature exceeding range.",
    "The process report references a cooling cycle interruption."
  ],
  "uncertainties": [
    "A precise timestamp was not confirmed from the currently retrieved evidence."
  ]
}
```

---

### 7) Validation Agent
The Validation Agent checks whether the answer is actually supported.

**Responsibilities**
- verify the answer against retrieved evidence
- detect unsupported claims or hallucinations
- flag missing evidence, contradictions, or overstatement
- optionally request re-retrieval or re-drafting

**Input**
- answer draft
- supporting evidence

**Output**
- validation verdict
- issues to fix

**Example output**
```json
{
  "status": "pass_with_caution",
  "issues": [
    "Root cause phrasing should remain probabilistic.",
    "Timestamp claim should be omitted unless sourced."
  ]
}
```

---

### 8) Citation Agent
The Citation Agent attaches source references to each supported claim.

**Responsibilities**
- map claims to exact supporting files or chunks
- generate consistent citation formatting
- ensure every material factual statement has a source

**Input**
- validated answer draft
- evidence set

**Output**
- cited answer package

**Example output**
```json
{
  "claims": [
    {
      "text": "The anomaly was most likely caused by a cooling cycle interruption.",
      "citations": [
        "raw/DL1/anomaly_report.pdf#chunk-3",
        "raw/DL1/process_report.pdf#chunk-8"
      ]
    }
  ]
}
```

---

### 9) Response Agent
The Response Agent formats the final answer for the user.

**Responsibilities**
- present the answer clearly and concisely
- include caveats and uncertainty where needed
- preserve citations in a readable way
- ensure tone and structure match the product experience

**Input**
- cited answer package

**Output**
- final user-facing response

**Example output**
```text
Based on the available DL1 documents, the temperature anomaly was most likely caused by a cooling cycle interruption. This conclusion is supported by the anomaly report and the process report. A precise event timestamp was not confirmed in the retrieved evidence.

Sources:
- raw/DL1/anomaly_report.pdf
- raw/DL1/process_report.pdf
```

## Handoff Contract Between Agents

A minimal shared contract helps each stage stay composable.

### Recommended common fields
- `request_id`
- `question`
- `domain`
- `plan`
- `retrieval_results`
- `evidence_records`
- `draft_answer`
- `validation_status`
- `citations`
- `final_response`

### Recommended operating rules
- each agent should add structure, not discard useful upstream context
- every downstream answer must remain traceable to retrieved evidence
- confidence should decrease, not increase, when evidence is thin or conflicting
- validation failures should trigger revision rather than silent acceptance

## Failure and Retry Paths

The pipeline should support controlled fallback behavior.

### If routing is unclear
- ask for clarification, or
- continue with a broad default retrieval path

### If retrieval is weak
- expand search terms
- broaden file coverage
- retry with planner-generated subqueries

### If metadata extraction is incomplete
- preserve raw excerpts alongside structured fields
- allow downstream reasoning to continue with partial structure

### If validation fails
- send the answer draft back to the Comparison / Answer Agent
- reduce claim strength
- remove unsupported statements
- trigger another retrieval round if necessary

### If citations are missing
- block final response generation until claims are mapped to sources, or
- clearly label the response as incomplete

## Non-Goals for This First Version

To keep the first build practical, the following are out of scope:

- multi-turn memory
- autonomous tool selection across many unrelated domains
- fine-grained orchestration infrastructure
- human approval workflows
- learning or model retraining loops

## Recommended First Implementation Order

1. Router Agent
2. Planner Agent
3. Retrieval Agent
4. Metadata Extraction Agent
5. Comparison / Answer Agent
6. Validation Agent
7. Citation Agent
8. Response Agent

This order supports a thin vertical slice where one question can be processed from input to cited answer.

## Summary

For one user question, the system should:

- classify the request
- plan the evidence needed
- retrieve relevant content
- extract usable metadata
- compare evidence and draft an answer
- validate the answer
- attach citations
- return a clear final response

That gives a strong, implementation-ready baseline for a grounded single-question pipeline.

