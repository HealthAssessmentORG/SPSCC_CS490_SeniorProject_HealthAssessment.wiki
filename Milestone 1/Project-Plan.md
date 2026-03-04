**(living document)**

## Business case
* Problem statement: Manual creation, mapping, exporting, and validation of form-based data is time-consuming, error-prone, and does not scale with large volumes needed for testing and certification processes.
* Market need: Provides an automated toolchain that converts a PDFs into a populated database, produces high-volume varied test data, and this is valid against specificed criteria. Orginizations that want to reduce hours spent on data entry and visualization.
* Stakeholders: QA teams, data engineers, compliance teams, & academics (schema design exercise)
* Benefits: Rapid creation of representative data sets, reduced manual data entry effort, and demonstrable coverage metrics for testing.
* Success criteria: Ability to generate ≥ 10,000 records within performance targets
* Cost estimate: Class hours of SPSCC students, school resources, and students off hours.
* Timeline for benefits:

## Scope and non-scope (to keep in mind)

### In-scope (through Beta)

- Synthetic data generation from a form model (schema & response rows)
- Mapping system from DB fields to export spec fields (versioned mapping sets)
- Validation engine & persistent validation error reporting
- Fixed‑width file writer
- Reporting: run metadata & validation summaries with coverage metrics

### Out of scope (unless explicitly added)

- Real PHI/PII ingestion or use of real patient data
- Automatic PDF-to-schema extraction beyond basic metadata import (the initial version assumes a provided spec and manually curated schema)
- Production-grade auth/encryption (optional “Could” requirement)

### Functional and nonfunctional requirements

#### Functional requirements (FR)

| ID | Name | Requirement | Priority | Pre‑Alpha status | Acceptance criteria (DoD) |
|---|---|---|---|---|---|
| FR‑001 | Random Data | Produce 10,000+ random records/run with configurable variance & distributions; deterministic seeding for reproducibility | Must | Partial | `--gen 10000` completes; same seed reproduces identical output (byte-for-byte or field-for-field) |
| FR‑002 | Data Order / Schema | Relational schema derived from the form: field names, types, lengths, constraints, and mapping metadata | Must | Partial | Schema supports core entities (run, assessment, response, review) + export catalog; constraints enforced where appropriate |
| FR‑003 | Mapping | Map DB fields → export fields with transforms, concat, padding, defaults; mapping definitions editable + versioned | Must | Partial | Mapping set/version selects correct rules; rule changes are tracked; export reflects mapping changes |
| FR‑004 | Validation | Verify mapped values conform to export constraints; produce detailed per-field errors and summary | Must | Partial | 0 errors on happy path; errors persisted with record ordinal + field + reason |
| FR‑005 | Encryption / Password system | Authentication / password system | Could | Not started | Threat model + implemented auth (if UI is web); otherwise keep out of scope |
| FR‑006 | Fixed-width Generator | Emit fixed‑width files per spec, optimized for throughput | Must | Implemented (based on .xlsx) | Each row length equals spec row_length; writer streams output; correct placement by start/end positions |
| FR‑007 | Logging / Artifacts | Persist run metadata, logs, and artifacts | Should | Partial | Run records persisted; export file record persisted; validation errors persisted; basic report produced |

#### Nonfunctional requirements (NR)

| ID | Name | Requirement | Target / Notes |
|---|---|---|---|
| NR‑001 | Scalability | Support larger volumes (100k+) | Streamed writer; batch DB operations; avoid per-row round trips where possible |
| NR‑002 | Maintainability | Modular code, clear interfaces, automated tests | Feature folders split by pipeline stage; tests cover pipeline and regressions |
| NR‑003 | Compatibility | Support common DBs | Primary target: SQL Server; future adapter layer for MySQL/Postgres (is optional) |
| NR‑004 | Reliability | Deterministic runs; repeatable seed; resilient reruns | Same seed reproduces; reruns do not violate uniqueness; clear error messages |

### Architecture overview (as-built)

**Pipeline stages**

1. **Spec import**: read XLSX → persist export spec + fields + domains
2. **Mapping**: select mapping_set → compile rules → writer plan
3. **Generation**: create run + deployers + assessments + responses + provider review
4. **Validation**: validate each mapped value + persist validation errors
5. **Export**: fixed‑width writer emits file + records export_file metadata
6. **Reporting**: run summary + error counts + (future) coverage metrics

**Architectural note:** DB stores the “catalog” (spec + fields + rules) so generation and exporting are data‑driven and versionable.

### Minimum Viable Product
* Database that stores Pre-DHA information
* Tool with UI that exports information in fixed-width format


### Product Artifacts to produce
* Database
* Export Tool
* Systems Documentation
* Program Documentation


### Product

**Configuration Documentation needed**
* User guide for export Tool
* Engineer guide for database deployment

## Documentation to produce

### Configuration documentation

- User guide for export tool (how to run, inputs, outputs, troubleshooting)
- Engineer guide for DB deployment (schema apply/reset, roles, environment variables)

### System documentation

- Program documentation for export tool (architecture, modules, extension points)
- Design documentation for database schema + ERD + constraints

## Test strategy

- unit tests for transforms, padding, validation rules
- integration tests against SQL Server (schema apply, generation, & export)
- end‑to‑end smoke tests producing deterministic fixed‑width output
- performance tests at 10k and 100k volumes
