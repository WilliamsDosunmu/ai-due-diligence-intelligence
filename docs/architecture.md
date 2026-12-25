# Architecture

Pipeline: ingestion -> extraction -> normalisation -> chunking -> retrieval -> structured generation -> evidence validation -> human review -> export.

Each source should retain document ID, title, provenance/URL, retrieval date, document hash, page/section, access classification and processing version.

Each generated claim should include claim text, workstream, source document ID, page/section, supporting evidence, review status and analyst disposition.

Fail closed when evidence is missing. Separate source facts from model interpretation. Log model, prompt and pipeline versions. Never fabricate citations.
