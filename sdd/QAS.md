# Quality Attribute Scenarios (QAS) — gustav_rag_worker

**SDD template version:** 2

## Terms

- **operator:** The person who configures the sources, the model routes, the storage and the backups. The operator grants the access to each source.
- **agent:** A program on the LAN that retrieves evidence through the MCP endpoint. An authorized agent has a token and a permission for each collection that it reads.
- **worker:** The part of gustav_rag_worker that imports the sources: it discovers the objects, extracts the evidence and publishes it.
- **source:** A store from which the worker imports. It is a recording folder, a Nextcloud photo folder, a Gmail account, or the Google Docs of an account.
- **account:** One user identity at a source system, e.g. one Google account. The worker keeps the data of each account separate.
- **collection:** The documents of one account or of one source. A grant gives access to a collection.
- **document:** One imported object of a source: a recording, a photo, a mail message or a Google Doc.
- **document version:** The extracted content of one revision of a document, made with one processing profile. Retrieval shows one version of a document: the visible version.
- **evidence:** Text that the worker extracts from a document, with a locator to its place in the document. A generated summary is not evidence.
- **evidence chunk:** One part of the extracted text of a document version. It has an evidence locator and an original reference.
- **evidence locator:** The position of evidence in one document version, e.g. a time range of a recording or a tab of a Google Doc.
- **original reference:** The link or the filename that identifies the original resource of a result at its source.
- **citation:** The original reference and the evidence locator of a result.
- **summary:** Generated text about one document version. It carries the IDs of the evidence chunks that support it.
- **publication:** The step that makes a complete document version visible to retrieval.
- **inventory:** The complete list of the objects of a source at one time.
- **reconciliation:** The comparison of an inventory with the stored state. It finds additions, changes, moves and removals.
- **source cursor:** The position in the changes of a source up to which the worker has stored the events.
- **freshness:** The time since the last successful scan of a source.
- **diarization:** The split of a transcript into speaker turns.
- **speaker turn:** A part of a transcript that one speaker said, with its start time, its end time and a speaker label.
- **model route:** A configured path to a model service for one kind of work, e.g. summaries or vision. A local route stays on the local network. A cloud route sends content to a cloud service.
- **data policy:** The setting that permits or forbids cloud routes for content. Without a permission of the operator, it is local-only.
- **processing profile:** The extractor version, the prompts and the models that make a document version. A change of one of them makes a new profile.
- **hybrid search:** A search that combines lexical results and vector results.
- **lexical fallback:** A search with lexical results only. The system uses it when embeddings are not available.
- **MCP endpoint:** The HTTP listener of the system for agents. It serves the retrieval tools over the Model Context Protocol (MCP).
- **principal:** The identity of a client of the MCP endpoint. It has a token digest, an expiry and grants.
- **grant:** The permission of a principal to read an account or a source.
- **job:** A durable record of one stage of the work on one document version.
- **stage:** One step of the import: discovery, fetch, extraction, summary, embedding or publication.
- **lease:** The claim of a worker process on a job. It has a time limit.
- **artifact:** An immutable file with a SHA-256 digest: an original capture or a derived output.
- **capture:** The stored original of a document: the audio, the photo, the mail snapshot or the Docs API snapshot.
- **primary disk:** The disk that holds the database, the artifacts, the backup staging and the request counters.
- **backup disk:** A separate physical disk that holds the encrypted backup repository.
- **recovery point:** The state of the data in the last verified archive.
- **target host:** The machine on which the deployment runs.

---

## QAS-001 — Freshness

- **Quality attribute:** Timeliness.
- **Source of stimulus:** A source account or a local producer.
- **Stimulus:** A supported object appears or changes.
- **Environment:** Healthy dependencies, an empty queue, and objects within the configured limits.
- **Artifact:** The import of the sources, from discovery to publication.
- **Response:** The worker discovers the object and publishes its current evidence. Incomplete diarization does not qualify as complete audio publication.
- **Response measure:** Discovery takes at most DISCOVERY_TARGET (600 s). Text or photo publication takes at most PUBLICATION_TARGET (1200 s), excluding provider throttling.

## QAS-002 — Retrieval latency

- **Quality attribute:** Performance.
- **Source of stimulus:** Authorized LAN agents.
- **Stimulus:** Agents search concurrently during imports.
- **Environment:** Warm models, EVAL_CHUNKS (100000 chunks), EVAL_CLIENTS (5 clients), and active imports.
- **Artifact:** The search for agents.
- **Response:** The service returns bounded authorized evidence with citations.
- **Response measure:** The 95th percentile of end-to-end search latency stays within SEARCH_P95 (3 s). Lexical fallback stays within LEXICAL_P95 (1 s) at the same percentile.

## QAS-003 — Security boundary

- **Quality attribute:** Confidentiality and authorization.
- **Source of stimulus:** A LAN client without the required credentials or permissions.
- **Stimulus:** The client requests another account’s content, metadata, counts, status, or original references.
- **Environment:** Multiple accounts, overlapping text, valid identifiers, and malicious instructions in source data.
- **Artifact:** The retrieval for agents, the model processing, and the network listeners of the system.
- **Response:** The service denies access and conceals the existence of unauthorized resources.
- **Response measure:** Unauthorized disclosures equal SECURITY_FAILURES_ALLOWED (0 disclosures). Unexpected published ports equal SECURITY_FAILURES_ALLOWED (0 ports).

## QAS-004 — Recoverability

- **Quality attribute:** Durability and recoverability.
- **Source of stimulus:** Loss of the primary disk.
- **Stimulus:** The operator restores data to clean storage from the separate backup disk.
- **Environment:** EVAL_BACKUP_DATA (100 GiB), working backup media, and available recovery credentials.
- **Artifact:** The backup and the restored data.
- **Response:** The system restores consistent data, reconciles sources, and resumes authenticated retrieval.
- **Response measure:** During normal backup operation, recovery point age stays within RPO_TARGET (24 h). A backup that takes longer than BACKUP_INTERVAL (86400 s) misses the recovery point target. This condition requires a change in capacity. Local restoration takes at most RTO_TARGET (4 h). Missing or corrupt artifacts in active references equal SECURITY_FAILURES_ALLOWED (0 references).

## QAS-005 — Crash consistency and bounded recovery

- **Quality attribute:** Reliability.
- **Source of stimulus:** Process termination or a dependency timeout.
- **Stimulus:** The worker stops around a cursor commit, artifact rename, model call, or publication transaction.
- **Environment:** Repeated pages, expired leases, delayed responses, and a concurrent source deletion.
- **Artifact:** The import state and the visible document versions.
- **Response:** The worker recovers unfinished work and preserves one coherent visible version.
- **Response measure:** Duplicate visible chunks and dangling active references equal SECURITY_FAILURES_ALLOWED (0 records). Expired work becomes eligible within RECOVERY_TARGET (180 s) after database recovery.

## QAS-006 — Retrieval and extraction usefulness

- **Quality attribute:** Functional quality.
- **Source of stimulus:** A curated corpus with at least EVAL_QUERIES (100 queries).
- **Stimulus:** An agent asks questions with known evidence among irrelevant documents.
- **Environment:** Polish and English data from all source types, with duplicate content in separate accounts.
- **Artifact:** The extracted evidence, the summaries, and the search results.
- **Response:** The service returns supported evidence with valid original references. Photo descriptions preserve uncertainty and exclude unsupported identification of people.
- **Response measure:** Recall at EVAL_TOP_K (10 results) reaches RECALL_TARGET (0.85 fraction). Citation validity equals CITATION_TARGET (1.0 fraction). Human-rated summary support reaches SUPPORT_TARGET (0.95 fraction). Diarization error stays within DIARIZATION_TARGET (0.25 fraction) on annotated recordings with consent (QAS-OI-01).

## QAS-007 — Resource and dependency isolation

- **Quality attribute:** Resource control and availability.
- **Source of stimulus:** A large backlog and a slow dependency.
- **Stimulus:** Queues fill and model requests stall while another source remains available.
- **Environment:** The target host also runs other services. Container caps are APP_MEMORY_LIMIT (2 GiB), DB_MEMORY_LIMIT (4 GiB), and BACKUP_MEMORY_LIMIT (1 GiB).
- **Artifact:** The import scheduling and the model processing.
- **Response:** The scheduler limits new work and continues discovery for healthy sources.
- **Response measure:** Memory stays within APP_MEMORY_LIMIT (2 GiB), DB_MEMORY_LIMIT (4 GiB) and BACKUP_MEMORY_LIMIT (1 GiB). Healthy sources meet DISCOVERY_TARGET (600 s). Requests to cloud models under a local-only policy equal SECURITY_FAILURES_ALLOWED (0 requests).

---

## Scenario register

| ID | Attribute | Measure |
| --- | --- | --- |
| QAS-001 | Timeliness | Discovery and publication times |
| QAS-002 | Performance | Warm search and fallback latency |
| QAS-003 | Confidentiality and authorization | Unauthorized disclosures and unexpected ports |
| QAS-004 | Durability and recoverability | Recovery point age, restore time, and artifact integrity |
| QAS-005 | Reliability | Duplicate chunks, dangling references, and recovery delay |
| QAS-006 | Functional quality | Recall, citation validity, claim support, and speaker error |
| QAS-007 | Resource control and availability | Container memory, discovery delay, and cloud requests |

## PRD map

| PRD entry | Scenarios |
| --- | --- |
| S-01 | QAS-006 |
| S-02 | QAS-006 |
| S-03 | none |
| S-04 | none |
| S-05 | QAS-006 |
| S-06 | QAS-003 |
| S-07 | QAS-004 |
| S-08 | QAS-005, QAS-007 |
| D-01 | QAS-001 |
| D-02 | QAS-003 |
| D-03 | QAS-006 |
| D-04 | QAS-004 |
| D-05 | QAS-005, QAS-007 |
| D-06 | QAS-002 |
| C-01 | QAS-007 |
| C-02 | QAS-004 |

## Open issues

- **QAS-OI-01** — [#22](https://github.com/npstash/gustav_rag_worker/issues/22): The diarization scorer, treatment of overlapping speech, and speaker label alignment policy.

## Default values

| Name | Default | Unit | Configuration key | Meaning |
| --- | --- | --- | --- | --- |
| DISCOVERY_TARGET | 600 | s | — | Healthy source discovery bound |
| PUBLICATION_TARGET | 1200 | s | — | Text and photo publication bound |
| EVAL_CHUNKS | 100000 | chunks | — | Retrieval benchmark corpus |
| EVAL_CLIENTS | 5 | clients | — | Concurrent benchmark load |
| SEARCH_P95 | 3 | s | — | Warm hybrid search latency |
| LEXICAL_P95 | 1 | s | — | Lexical fallback latency |
| SECURITY_FAILURES_ALLOWED | 0 | failures | — | No accepted security or integrity failures |
| EVAL_BACKUP_DATA | 100 | GiB | — | Restore benchmark dataset |
| BACKUP_INTERVAL | 86400 | s | backup.interval_seconds | Scheduled snapshot interval |
| RPO_TARGET | 24 | h | — | Normal maximum data recovery age |
| RTO_TARGET | 4 | h | — | Local restore duration target |
| RECOVERY_TARGET | 180 | s | — | Expired job recovery eligibility |
| EVAL_TOP_K | 10 | results | — | Recall cutoff |
| RECALL_TARGET | 0.85 | fraction | — | Minimum retrieval recall |
| CITATION_TARGET | 1.0 | fraction | — | Correct resolvable source references |
| SUPPORT_TARGET | 0.95 | fraction | — | Evidence-supported summary claims |
| DIARIZATION_TARGET | 0.25 | fraction | — | Maximum diarization error rate |
| EVAL_QUERIES | 100 | queries | — | Minimum quality query set |
| APP_MEMORY_LIMIT | 2 | GiB | compose.services.app.mem_limit | Initial cap excluding model services |
| DB_MEMORY_LIMIT | 4 | GiB | compose.services.db.mem_limit | Initial database cap |
| BACKUP_MEMORY_LIMIT | 1 | GiB | compose.services.backup.mem_limit | Initial backup cap |
