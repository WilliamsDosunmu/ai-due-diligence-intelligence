# AI-Powered Due Diligence & Deal Intelligence

A research prototype to assist investment teams with structured document review, evidence extraction and diligence-workstream tracking.

**Status:** Initial scaffold. No live deal documents or verified diligence findings are included.

## Objectives
- Ingest permitted public or synthetic company documents.
- Extract claims, metrics, dates and entities with source references.
- Summarise documents by diligence workstream.
- Identify inconsistencies, missing evidence and follow-up questions.
- Preserve human review, traceability and confidentiality controls.

## Proposed pipeline
1. Validate and ingest documents.
2. Extract text with page/section provenance.
3. Chunk text and enrich metadata.
4. Retrieve relevant source passages.
5. Generate structured claims and metrics.
6. Validate evidence links and flag gaps.
7. Route outputs to human review and export.

## Workstreams
Commercial, financial, operational, legal/regulatory and technology diligence.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Use only public, synthetic or explicitly authorised documents. Every material generated claim must link to evidence and be reviewed by a human. Do not upload privileged, confidential or personal data to unapproved services. Educational prototype only.
