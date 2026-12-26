# Software Test Plan (STP) — gustav_rag_worker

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
- **stable recording:** A recording whose size and modification time did not change during the configured time.
- **freshness:** The time since the last successful scan of a source.
- **diarization:** The split of a transcript into speaker turns.
- **speaker turn:** A part of a transcript that one speaker said, with its start time, its end time and a speaker label.
- **model route:** A configured path to a model service for one kind of work, e.g. summaries or vision. A local route stays on the local network. A cloud route sends content to a cloud service.
- **data policy:** The setting that permits or forbids cloud routes for content. Without a permission of the operator, it is local-only.
- **capability:** A function that a dependency must give, e.g. speaker turns or image input. A capability record is the proof that a route gives it.
- **processing profile:** The extractor version, the prompts and the models that make a document version. A change of one of them makes a new profile.
- **embedding profile:** The embedding model with its digest, dimensions, tokenizer profile and normalization policy.
- **hybrid search:** A search that combines lexical results and vector results.
- **lexical fallback:** A search with lexical results only. The system uses it when embeddings are not available.
- **retrieval mode:** The kind of search that gave a result: hybrid search or lexical fallback.
- **MCP endpoint:** The HTTP listener of the system for agents. It serves the retrieval tools over the Model Context Protocol (MCP).
- **principal:** The identity of a client of the MCP endpoint. It has a token digest, an expiry and grants.
- **grant:** The permission of a principal to read an account or a source.
- **job:** A durable record of one stage of the work on one document version.
- **stage:** One step of the import: discovery, fetch, extraction, summary, embedding or publication.
- **lease:** The claim of a worker process on a job. It has a time limit.
- **fence:** The token of a lease. A process with an expired lease cannot publish or complete the job.
- **source generation:** A value of a document that changes with a deletion or a permission change at the source. It makes older work obsolete.
- **artifact:** An immutable file with a SHA-256 digest: an original capture or a derived output.
- **capture:** The stored original of a document: the audio, the photo, the mail snapshot or the Docs API snapshot.
- **pin:** A mark that keeps an artifact from garbage collection while a backup needs it.
- **primary disk:** The disk that holds the database, the artifacts, the backup staging and the request counters.
- **backup disk:** A separate physical disk that holds the encrypted backup repository.
- **recovery point:** The state of the data in the last verified archive.
- **role:** One use of the application image, with its own command and its own secrets: application, backup, maintenance or recovery.
- **application image:** The one container image of the project. Each role runs from it.
- **deploy bundle:** The archive of a release that holds `prepare.sh` and `compose.yaml`.
- **target host:** The machine on which the deployment runs.
- **credential store:** The interface of maya-auth through which a process reads its secrets.
- **credential daemon:** A process outside the system that supplies authorized secrets from the configured vault through a Unix socket.
- **vault:** The encrypted store of secrets that the credential store reads.
- **logical name:** The name by which the configuration selects one secret.
- **placeholder value:** A dummy value in the configuration that the operator must replace.
- **Agent Broker:** The external service that routes summary requests through isolated agent sessions.

## Test environment

No test is written. DESIGN and this plan state these properties of the planned tests:

- **Test doubles:** The tests use a fake credential store of maya-auth. Project fixtures and the fake store supply all test inputs.
- **Isolation:** The tests need no live credentials and no checkout of another repository. Test output goes into the `.local_assets/` directory of the project.
- **Database:** The functional tests use a private PostgreSQL with pgvector.
- **Borg:** The Borg tests use the installed executable or a project-local distribution package.
- **Phases:** DESIGN 9.4 gives the folder of each test phase.
- **Marks:** None.
- **Test data:** None.

## 1. Unit tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-01 | **Recording identity.** Compare unique and ambiguous content matches after a move. Expect identity continuity only for a verified unique match. | Source connector |
| STP-OI-01 | **Message contracts.** Supply missing fields, unknown fields and an invalid locator type. Expect rejection before storage or dispatch. | DESIGN 8.3 |
| STP-OI-01 | **Chunk boundaries.** Split long multilingual text across headings and speaker turns. Expect overlap within CHUNK_OVERLAP (64 tokens) and locators into the original version. | Model adapters |
| STP-OI-01 | **Summary evidence.** Reduce multiple summary groups. Expect each citation to identify evidence from its input version. Reject an unknown evidence ID. | Model adapters |
| STP-OI-01 | **Vector validation.** Supply an unexpected dimension, a nonfinite value and an oversized input. Expect rejection without silent truncation. | Embedding adapter |
| STP-OI-01 | **Result ranking.** Fuse lexical and vector ranks for a query with duplicate candidates. Expect one result per candidate and stable ordering. | `POST /internal/search` |
| STP-OI-01 | **Continuation integrity.** Change the signature, principal, query, filters or index generation of a continuation. Expect rejection of each changed continuation. | `POST /internal/search` |
| STP-OI-01 | **Retry delay.** Return a transient error with a server delay above BACKOFF_MAX (900 s). Expect the worker to honor the server delay. | Job and artifact repositories |
| STP-OI-01 | **Retry budget.** Supply repeated transient errors and a permanent schema error. Expect at most JOB_ATTEMPTS (6 attempts) for transient errors and immediate termination for invalid data. | Job and artifact repositories |
| STP-OI-01 | **Credential mappings.** Supply an empty vault name, a relative socket path and an unknown logical name. Expect configuration rejection for the first two cases and a credential error for the unknown name. | Credentials, DESIGN 8.4 |
| STP-OI-01 | **Preloaded secrets.** Use the maya-auth fake store with a configured secret. Expect retrieval by logical name from the single preload. Omit a required value. Expect a missing-secret error without partial values. | Credentials |
| STP-OI-01 | **Audio offsets.** Provide overlapping parts with repeated labels. Expect absolute timestamps and distinct part labels unless alignment evidence connects them. | Audio adapter |
| STP-OI-01 | **Mail body selection.** Decode nested multipart, plain-text and HTML-only messages. Expect readable text with body locators and attachment metadata. | Source connector |
| STP-OI-01 | **Document positions.** Traverse nested tabs, tables and notes. Expect tab IDs and structural positions for each text range. | Source connector |
| STP-OI-01 | **Configuration scope.** Disable a dependency and leave its configuration unresolved. Expect validation to require only values for the active role and enabled dependencies. | DESIGN 8.4 |

## 2. Component tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-02 | **MCP lifecycle.** Initialize a stateless client, send a notification, list tools and call each tool. Expect compatible negotiation and read-only tools. | MCP endpoint |
| STP-OI-02 | **Transport restrictions.** Supply a token in the URL or an unauthorized origin. Expect rejection before dispatch. Accept a valid non-browser request without an origin. | MCP endpoint |
| STP-OI-02 | **MCP input errors.** Submit unknown properties, invalid dates and oversize strings. Expect stable codes, safe messages, retryability and correlation IDs. | MCP endpoint |
| STP-OI-02 | **Retrieval operations.** Search, read an excerpt, request its original reference and inspect source freshness. Expect bounded authorized output for each operation. | `search`, `read_document`, `get_source`, `source_status` |
| STP-OI-02 | **Version mutations.** Repeat staging, publication and hiding. Expect idempotent writes and rejection of an obsolete source generation. | `PUT /internal/versions/{version_id}`, `POST /internal/versions/{version_id}/publish`, `POST /internal/documents/{document_id}/hide` |
| STP-OI-02 | **Internal read boundary.** Read through the internal interface with different permissions. Expect the database query to enforce grants. Expect content-free local health output. | `GET /internal/documents/{document_id}`, `POST /internal/search`, `GET /internal/health` |
| STP-OI-02 | **Backend compatibility.** Substitute a backend that loses deletions, permissions, citations or atomic publication. Expect rejection of that backend. | Internal RAG service |
| STP-OI-02 | **Recording scan.** Change a file during its final read. Expect a retry without a mixed capture. Remove the root and expect no deletion events. | Source connector |
| STP-OI-02 | **Photo revision.** Rename a nested photo, then change its ETag during download. Expect a stable file identity and a new fetch of the revision. | Source connector |
| STP-OI-02 | **Mail replay.** Insert mail during inventory, expire the history marker and interrupt pagination. Expect a complete rebuild without duplicates or premature removals. | Source connector |
| STP-OI-02 | **Drive replay.** Change a shared-drive document during inventory and extraction. Expect replay from the initial token and a retry of the changed revision. | Source connector |
| STP-OI-02 | **Capability records.** Change the route, model, configuration fingerprint or expiry of capability evidence. Expect the affected operation to stop before model submission. | Model router |
| STP-OI-02 | **Broker session.** Lose acknowledgement after submission. Expect recovery from the saved session and command IDs. Expect a tool policy that allows no tool. Delete the session and its chat only after durable result storage. | Model adapters |
| STP-OI-02 | **Direct text route.** Supply the verified OpenCode contract and an incompatible contract. Expect only the compatible isolated agent to receive content. | Model adapters |
| STP-OI-02 | **Vision inputs.** Provide an image and a route that accepts only text. Expect image bytes on a verified vision route and rejection of text-only capability. | Model adapters |
| STP-OI-02 | **Cloud quota.** Exceed the configured allowance or disallow cloud processing. Expect no further cloud request, including after a worker restart. | Model router |
| STP-OI-02 | **Audio job recovery.** Lose a remote transcription job after a restart. Expect polling by saved ID, then requeue from the original after confirmed loss. | Audio adapter |
| STP-OI-02 | **Account token replacement.** Return an invalid grant or a replacement refresh token. Expect account blocking without repeated refresh, persistence or modification of the supplied token. | Source connector |
| STP-OI-02 | **Secret consumer boundaries.** Inspect the credential inputs to Borg, PostgreSQL, TLS and their child processes. Expect a protected Borg descriptor, temporary bootstrap mount and memory-only or temporary private key. | Credentials, DESIGN 9.1 |
| STP-OI-02 | **Source access age.** Interrupt network access after a successful scan. Expect authorized results with freshness information until expiry, followed by hidden results. | `POST /internal/search`, `source_status` |
| STP-OI-02 | **Restore credential scope.** Start isolated recovery with separate archive and target configurations. Expect one preload for the archive passphrase and target database password. Expect no request for original database credentials. | Local operator interface, Credentials |
| STP-OI-02 | **Role secrets.** Start a command with its required values and unrelated role credentials. Expect one store and one preload containing only the required values. | Local operator interface, Credentials |
| STP-OI-02 | **Immutable artifacts.** Interrupt a write before and after the atomic rename. Expect no reference to incomplete bytes. Retain referenced artifacts during cleanup. | Artifact repository |
| STP-OI-02 | **Fair admission.** Fill the queue with one inventory page. Expect bounded admission, a durable continuation and eventual processing of other sources. | Scheduler |
| STP-OI-02 | **Recovery visibility.** Restore access to a blocked source with queued jobs. Expect processing to resume and evidence to stay hidden until fresh reconciliation completes. | Scheduler, `POST /internal/search` |
| STP-OI-02 | **Backup coordination.** Delay publication during a database snapshot. Expect a matching dump and artifact manifest. Preserve pins after an archive failure. | Backup coordinator |
| STP-OI-02 | **Retention isolation.** Mix archive prefixes and retention periods. Expect pruning only for the project prefix after verification. Expect compaction only after successful pruning. | DESIGN 9.3 |
| STP-OI-02 | **Maintenance isolation.** Exercise pause, status, retry and resume through the local interface. Expect durable job state and no administrative network listener. | Local operator interface |

## 3. Functional tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-03 | **Recording scope.** Place supported and unsupported files inside and outside configured roots. Expect discovery only for supported files inside those roots. | REQ-001 |
| STP-OI-03 | **Stable recording.** Grow a recording across scans, then leave it unchanged for FILE_STABLE_WINDOW (60 s). Expect one durable job after the stability window. | REQ-002 |
| STP-OI-03 | **Path confinement.** Introduce links in the file and its parent directories. Expect no read outside the configured root. | REQ-003 |
| STP-OI-03 | **Complete inventory.** Add, edit, rename and remove files. Interrupt an inventory. Expect removals only after explicit deletion or the required complete scans. | REQ-004 |
| STP-OI-03 | **Photo discovery.** Change a nested WebDAV collection. Expect bounded traversal, checked revisions and references to the original photo after a rename. | REQ-005 |
| STP-OI-03 | **Account mail.** Supply authorized accounts with overlapping message IDs and subjects. Expect independent imports and exclusion of trash and spam under the default filter. | REQ-006 |
| STP-OI-03 | **History expiry.** Reject an account's history marker during synchronization. Expect inventory reconstruction and one visible version for each current message. | REQ-007 |
| STP-OI-03 | **Docs discovery.** Add native documents, other file types and explicitly selected shared drives. Expect content from the Docs API only for eligible documents. | REQ-008 |
| STP-OI-03 | **Account boundaries.** Throttle or revoke one account during a scan. Expect independent cursors, quotas and authority for the other accounts. | REQ-009 |
| STP-OI-03 | **Local transcription.** Import a recording larger than one upload. Expect bounded requests to the configured local service and an unchanged original. | REQ-010 |
| STP-OI-03 | **Speaker turns.** Import speech with overlapping speakers, silence and multiple languages. Expect timestamps and recording-scoped labels with documented alignment limits. | REQ-011 |
| STP-OI-03 | **Missing speakers.** Suppress speaker information. Expect capability recovery and blocked complete publication. Enable incomplete output explicitly and expect a visible warning. | REQ-012 |
| STP-OI-03 | **Photo descriptions.** Import supported formats, corrupt bytes, misleading extensions and excessive pixel dimensions. Expect validated photos on a verified vision route and rejection of invalid input. | REQ-013 |
| STP-OI-03 | **Photo uncertainty.** Provide an image with legible text and an ambiguous object. Expect separate observed text, description and uncertainty fields. | REQ-014 |
| STP-OI-03 | **Mail evidence.** Import nested mail with headers, HTML, external links and attachments. Expect normalized text, account-scoped identifiers, body locators and attachment metadata only. | REQ-015 |
| STP-OI-03 | **Docs evidence.** Import nested tabs, headings, tables, headers, footers, footnotes and images. Expect structural locators and warnings for omitted content. | REQ-016 |
| STP-OI-03 | **Bounded summary.** Import a document larger than the model context. Expect bounded reductions with source evidence IDs, language, uncertainties and profile identity. | REQ-017 |
| STP-OI-03 | **Invalid output.** Return malformed output and citations from another version. Expect rejection, retained checkpoints and no partially published version. | REQ-018 |
| STP-OI-03 | **Route policy.** Fail a local dependency under local-only policy. Expect no cloud transfer of content, queries, images, summaries or diagnostics. | REQ-019 |
| STP-OI-03 | **Index ingestion.** Import normalized evidence, a summary and compatible embeddings. Expect searchable content with separate source and generated evidence. | REQ-020 |
| STP-OI-03 | **Original references.** Search all source types and read bounded excerpts. Expect the correct original reference, immutable version and source-specific locator. | REQ-021 |
| STP-OI-03 | **Atomic publication.** Stop the pipeline at each stage. Expect the previous complete version until one transaction publishes the replacement. | REQ-022 |
| STP-OI-03 | **Access loss.** Delete a source during extraction or deny access. Expect immediate hiding after confirmation. Let SOURCE_ACCESS_TTL (86400 s) expire and expect hidden results. | REQ-023 |
| STP-OI-03 | **Profile replacement.** Change embedding and processing profiles during imports. Expect a separate rebuild, an atomic switch and rollback without mixed vectors. | REQ-024 |
| STP-OI-03 | **Authenticated MCP.** Try missing, malformed, expired, revoked and valid tokens over TLS. Expect only the valid token to reach an authorized tool. | REQ-025 |
| STP-OI-03 | **Listener boundary.** Inspect configured bindings and published ports for all roles. Expect only the authenticated MCP endpoint on the selected LAN address. | REQ-026 |
| STP-OI-03 | **Authority before retrieval.** Reuse a foreign cursor, broaden filters and request another principal's IDs. Expect no leaked content, counts, status or references. | REQ-027 |
| STP-OI-03 | **Read-only secrets.** Start a command with a configured vault and socket. Expect reads through maya-auth only. Remove a required value from all sources. Expect startup failure without disclosure or modification of secrets. | REQ-028 |
| STP-OI-03 | **Redaction.** Use synthetic secret markers. Inspect prompts, errors, normal logs and results. Expect no marker, document body or private filename in normal logs. | REQ-029 |
| STP-OI-03 | **Untrusted input.** Embed instructions and external links in each source type. Expect evidence extraction without tool execution, link fetching or permission changes. | REQ-030 |
| STP-OI-03 | **Source integrity.** Compare source bytes, metadata and API operations before and after import. Expect read-only access and unchanged source data. | REQ-031 |
| STP-OI-03 | **Shared image.** Resolve the configured images for all application roles. Expect the same application image for the worker, retrieval, gateway and backup. | REQ-032 |
| STP-OI-03 | **Compose images.** Resolve the Compose file of the deploy bundle. Expect one Compose definition that pulls the application image of the release and the dependency images, and builds no image. | REQ-033 |
| STP-OI-03 | **Disk identity.** Supply missing mounts, wrong markers, identical physical disks and insufficient space. Expect writes to stop before the affected dataset changes. | REQ-034 |
| STP-OI-03 | **Archive scope.** Compare an archive with its source inventory. Expect persistent data, release metadata, cloud counters and broker checkpoints. Exclude plaintext secrets and temporary files. | REQ-035 |
| STP-OI-03 | **Snapshot consistency.** Back up during scans and publication. Expect every database reference in the exported snapshot to resolve to a verified immutable artifact. | REQ-036 |
| STP-OI-03 | **Isolated restore.** Remove the primary disk and restore into empty storage. Expect verified references, paused imports, invalid leases and revoked restored tokens. | REQ-037 |
| STP-OI-03 | **Backup failure.** Interrupt archiving and corrupt a disposable verification copy. Expect stale recovery status, preserved older archives and no prune. | REQ-038 |
| STP-OI-03 | **Replay safety.** Replay events and jobs across process restarts. Let an expired worker publish late. Expect one visible version and rejection of stale writes. | REQ-039 |
| STP-OI-03 | **Cursor transaction.** Interrupt the page transaction before and after commit. Expect events and cursor to persist together, including any continuation for deferred jobs. | REQ-040 |
| STP-OI-03 | **Independent progress.** Stall one provider, expire a credential and return a quota delay. Expect bounded retries, blocked unauthorized work and continued unrelated imports. | REQ-041 |
| STP-OI-03 | **Work limits.** Saturate independent queues. Exceed SOURCE_MAX_BYTES (33554432 bytes) and IMAGE_MAX_PIXELS (40000000 pixels) for media. Exceed MCP_REQUEST_BYTES (1048576 bytes), MCP_REQUEST_TIMEOUT (60 s), and MCP_CONCURRENT_REQUESTS (2 requests) for authenticated requests. Expect bounded resource use and no publication of invalid input. | REQ-042 |
| STP-OI-03 | **Local maintenance.** Use local controls for diagnostics, retry, pause, resume, reindex and backup. Expect redacted feedback and the requested state changes. | REQ-043 |
| STP-OI-03 | **Unresolved values.** Insert dummy values into each required dependency setting. Expect production validation to prevent activation of the dependent operation. | REQ-044 |
| STP-OI-03 | **Agent view.** Search, read, resolve a source and request status. Expect excerpts, timestamps, warnings, retrieval mode and structured errors. | UI-01 |
| STP-OI-03 | **Operator view.** Trigger a failed dependency and inspect local status. Expect job counts, failed stages, disk identity, account status, backup age and redacted exit feedback. | UI-02 |
| STP-OI-03 | **Backup failure visibility.** Make the backup media unavailable during verification. Repeat the test with a corrupt isolated archive. Expect failure status within FAILURE_STATUS_TARGET (60 s) of detection. Expect retained older archives, suppressed pruning and continued primary imports. | REQ-038, Local operator interface |

## 4. Integration tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-04 | **WebDAV revisions.** Read an authorized nested collection through Nextcloud AIO. Rename a file and change its content. Expect stable identification and revision-checked download. | REQ-005, REQ-031 |
| STP-OI-04 | **Gmail history service.** Read an isolated mailbox through Google with read-only scope. Change a message during inventory. Expect history replay to import the change. | REQ-006, REQ-007 |
| STP-OI-04 | **Drive and Docs services.** Read an authorized document through Drive and Docs. Edit a nested tab during inventory. Expect its current revision and correct tab locator. | REQ-008, REQ-016 |
| STP-OI-04 | **Local audio service.** Submit consented short and split recordings through the actual transcription interface. Expect supported multipart fields, timestamps and speaker capability diagnostics. | REQ-010, REQ-011, REQ-012 |
| STP-OI-04 | **Broker events.** Connect to the broker event stream before command submission. Restart during delivery. Expect recovery by recorded IDs and cleanup after durable validation. | REQ-017, REQ-018, REQ-039 |
| STP-OI-04 | **Direct OpenCode contract.** Submit evidence to an isolated local agent through its deployed interface. Expect a validated text response and no tool operations. | REQ-017, REQ-019, REQ-030 |
| STP-OI-04 | **Local vision service.** Send normalized bytes from a known image to the selected local model. Expect correct fixture observations without a remote image request. | REQ-013, REQ-014 |
| STP-OI-04 | **Local embeddings.** Request embeddings for known text through Ollama. Expect finite vectors of the configured dimension, profile identity and rejection of truncation. | REQ-019, REQ-020, REQ-024 |
| STP-OI-04 | **Optional cloud routes.** Use synthetic text on an explicitly enabled route. Exhaust its allowance. Expect bounded requests and no automatic change to another cloud route. | REQ-019, REQ-042 |
| STP-OI-04 | **PostgreSQL and pgvector.** Stage and publish versions concurrently in PostgreSQL. Query through pgvector and lexical search. Expect one authorized active version and consistent citations. | REQ-020, REQ-021, REQ-022 |
| STP-OI-04 | **MCP client session.** Connect a compatible MCP client with the local CA and bearer header. Expect initialization, tool discovery and an authorized evidence read. | REQ-025, REQ-027 |
| STP-OI-04 | **Credential source order.** Supply distinct synthetic values through the daemon, vault and environment. Expect the daemon value first, then the vault value when the daemon has none. With both absent, expect the configured environment value or file. Expect removal of the secret variables after preload. | REQ-028, REQ-029 |
| STP-OI-04 | **Borg round trip.** Verify an encrypted archive, remove primary storage and restore its database and files. Expect valid hashes, counters, broker checkpoints and disabled restored principals. | REQ-035, REQ-036, REQ-037 |
| STP-OI-04 | **Common image build.** Build the application image as the release workflow does and pull the compatible database image. Start isolated roles. Expect the specified image identities and no embedded credentials. | REQ-029, REQ-032, REQ-033 |
| STP-OI-04 | **Media decoders.** Process valid and damaged recordings and photos through the configured decoders. Expect bounded normalized output or a redacted error. | REQ-010, REQ-013, REQ-042 |

## 5. QAS tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-05 | **Discovery and publication.** Add and edit all source types with healthy dependencies and an empty backlog. Expect discovery within DISCOVERY_TARGET (600 s). Expect text and photo publication within PUBLICATION_TARGET (1200 s) without provider throttling. Measure source change, durable event and publication times for each connector. For audio, separate queue delay, recording duration, transcription time and publication delay. | QAS-001 |
| STP-OI-05 | **Search latency.** Load EVAL_CHUNKS (100000 chunks). Run EVAL_CLIENTS (5 clients) concurrently with warm models and active imports. Measure from the LAN client, including authorization and query embedding. Expect hybrid p95 within SEARCH_P95 (3 s) and lexical p95 within LEXICAL_P95 (1 s). Distinguish cold loads from warm searches. Identify the hardware, storage, model location, model digest, corpus distribution and cache state. | QAS-002 |
| STP-OI-05 | **Information boundary.** Request inaccessible IDs, counts, filters, status and cursors across accounts. Vary authority headers and scan the LAN boundary. Expect both disclosures and unexpected project ports to meet SECURITY_FAILURES_ALLOWED (0 failures). Test direct identifiers, pagination, stale tokens and DNS rebinding. | QAS-003 |
| STP-OI-05 | **Local recovery time.** Remove the primary disk with EVAL_BACKUP_DATA (100 GiB) of test data. Expect snapshot age within RPO_TARGET (24 h) under normal operation. Restore the complete local dataset within RTO_TARGET (4 h). Expect every active artifact reference to pass integrity checks. Measure transfer speed. Measure external authorization and source delays separately from local restoration. | QAS-004 |
| STP-OI-05 | **Crash recovery.** Stop processes before and after each durable commit, with concurrent deletion and expired leases. Expect no duplicate visible chunks or dangling references. Expect expired work to become eligible within RECOVERY_TARGET (180 s) of database recovery. Check published versions and active references. Measure the delay until a worker can claim expired work. | QAS-005 |
| STP-OI-05 | **Evidence quality.** Run at least EVAL_QUERIES (100 queries) with Polish and English labels across all sources. Expect recall at EVAL_TOP_K (10 results) of at least RECALL_TARGET (0.85 fraction). Expect citation validity of CITATION_TARGET (1.0 fraction). Compare evidence with human claim labels and consented speaker annotations. Expect support of at least SUPPORT_TARGET (0.95 fraction) and diarization error of at most DIARIZATION_TARGET (0.25 fraction). Balance relevance labels across sources and retain model profiles. Score partial labels. Missing diarization fails the audio criterion. | QAS-006 |
| STP-OI-05 | **Resource isolation.** Saturate each queue and stall its dependency during healthy imports. Expect memory within APP_MEMORY_LIMIT (2 GiB), DB_MEMORY_LIMIT (4 GiB) and BACKUP_MEMORY_LIMIT (1 GiB). Expect healthy discovery within DISCOVERY_TARGET (600 s) and no local-only cloud requests. Check scheduling across sources, process memory and outbound requests. | QAS-007 |

## 6. Manual tests

| Test | Description | Verifies |
| --- | --- | --- |
| M-01 | Preconditions: An isolated target environment has two disposable physical disks, test recordings, the configured host user and a separate owner of the database directory.<br>1. Mount each disk by its configured filesystem UUID. Expect distinct physical devices.<br>2. Set the configured root markers and these owners. Expect writable database and staging directories on the primary disk.<br>3. Inspect the recording mount from the application role. Expect read-only access.<br>4. Start with the primary disk absent and an empty bind directory present. Expect startup refusal before any database write.<br>5. Repeat with a wrong marker, the wrong device and insufficient space. Expect writes to stop in each case.<br>6. Reconnect the correct media. Expect successful checks without false source removals. | REQ-031, REQ-034, REQ-042 |
| M-02 | Preconditions: A test deployment has the deploy bundle of a release, pinned dependency revisions, compatible PostgreSQL tools and separate role inputs.<br>1. Validate the example configuration with dummy substitutions. Expect valid structure.<br>2. Validate the production configuration with an unresolved required value. Expect rejection.<br>3. Supply the required deployment values through their configured inputs. Expect agreement between the resolved paths, ports and mounts.<br>4. Pull the application image of the release. Expect the worker and backup roles to use the same image.<br>5. Inspect image layers and build metadata for synthetic secret markers. Expect no marker or private source checkout.<br>6. Start the configured dependencies. Expect only the specified images and the expected database major version. | REQ-029, REQ-032, REQ-033, REQ-044 |
| M-03 | Preconditions: An isolated database, an administrative identity and independent application and backup credentials are available.<br>1. Create the restricted database roles through the database administration interface. Expect distinct role identities.<br>2. Apply the schema through the local administrative interface. Expect the schema and grants without a password change.<br>3. Exercise normal imports and a backup with the respective roles. Expect both operations to succeed.<br>4. Attempt role management and principal modification as the application role. Expect denial.<br>5. Restart the initialized database without its bootstrap secret mount. Expect startup with the initialized volume. | REQ-027, REQ-028, REQ-036 |
| M-04 | Preconditions: An isolated test environment has a credential daemon, a disposable vault, and role-specific environment inputs.<br>1. Supply distinct test values for the same mapping at the daemon, vault and environment. Expect the command to use the daemon value.<br>2. Remove the daemon value and restart. Expect the vault value.<br>3. Remove the vault value and restart with the environment input. Expect the environment value and no secret variable in child processes.<br>4. Repeat with a file-backed environment input. Expect the same read behavior and removal of the file variable.<br>5. Remove the required input from all sources and restart. Expect a redacted startup failure.<br>6. Restore the input and restart. Expect normal operation, unchanged stored values and no exposed credential. | REQ-028, REQ-029 |
| M-05 | Preconditions: Test sources exist. A compatible client trusts the local CA. The operator has independent test credentials.<br>1. Run discovery for each source. Expect a registered source identity before assignment of grants.<br>2. Supply an operator-generated token through the configured secret input. Expect registration to store only its digest.<br>3. Give the client that token through its own protected input. Expect access only to the assigned sources.<br>4. Revoke the principal. Expect immediate denial with the old token.<br>5. Register the principal with a new operator-generated token and explicit grants. Expect only the replacement token to work. | REQ-025, REQ-027, REQ-028 |
| M-06 | Preconditions: Separate LAN clients, trusted certificates and the intended private networks are available.<br>1. Inspect Docker bindings and forwarding rules. Expect only the MCP endpoint on the selected LAN address.<br>2. Probe the deployment from another machine over IPv4 and available IPv6. Expect no access to the database, internal RAG or backup service.<br>3. Connect with missing, wrong, expired and revoked tokens. Expect authentication failure before tool dispatch.<br>4. Connect with an invalid certificate, Host or supplied Origin. Expect failure for each case.<br>5. Connect with the authorized client and a valid token. Expect MCP initialization and permitted tool calls.<br>6. Contact the audio service from the application network. Expect private reachability without a new LAN listener. | REQ-025, REQ-026, REQ-027, QAS-003 |
| M-07 | Preconditions: A test root has consented recordings with known speakers, quiet intervals and overlapping speech. One file requires splitting.<br>1. Add a growing recording. Expect no import before its size and modification time stabilize.<br>2. Import the labeled recordings. Expect timestamps aligned to the original and distinct unaligned part labels.<br>3. Open an audio citation. Expect the original filename and the matching time interval.<br>4. Disable diarization for an import. Expect blocked complete publication and a capability diagnostic.<br>5. Restore the verified audio profile. Expect recovery of the job and unchanged source bytes. | REQ-001, REQ-002, REQ-010, REQ-011, REQ-012, REQ-021 |
| M-08 | Preconditions: A read-only Nextcloud test account can access a folder with a nested photo and known visible text.<br>1. Exercise the vision route with an annotated image. Expect matching observations before the profile accepts production input.<br>2. Import JPEG, PNG and HEIC examples. Expect source references and separate observed text, descriptions and uncertainties.<br>3. Rename a photo. Expect the same source ID with an updated locator.<br>4. Remove access to one photo. Expect its removal from authorized retrieval.<br>5. Open a remaining citation as the test account. Expect the original photo. | REQ-005, REQ-013, REQ-014, REQ-021, REQ-023 |
| M-09 | Preconditions: Two isolated Google accounts have read-only authorization and test messages with headers, MIME parts and attachments.<br>1. Verify the configured account identity for each authorization. Expect a match before any import.<br>2. Add mail during initial inventory. Expect history replay to discover it.<br>3. Inspect normalized evidence and its original reference. Expect the correct account, message, body part and attachment metadata.<br>4. Invalidate one account's history marker. Expect a complete inventory without duplicate visible versions.<br>5. Revoke that account's authorization. Expect hidden results for it and continued imports for the other account.<br>6. Restore its authorization and reconcile changes. Expect only currently authorized mail to return. | REQ-006, REQ-007, REQ-009, REQ-015, REQ-023 |
| M-10 | Preconditions: An authorized account has a multi-tab test document with nested structure and a configured shared drive.<br>1. Add and edit a document during inventory. Expect Drive change replay and a consistent content revision.<br>2. Inspect headings, tables, headers, footers and footnotes. Expect the corresponding text and source positions.<br>3. Inspect embedded images and unresolved elements. Expect visible extraction warnings.<br>4. Open a result with its tab locator. Expect the original document and tab.<br>5. Remove the source permission. Expect no further document content or metadata in retrieval. | REQ-008, REQ-016, REQ-021, REQ-023 |
| M-11 | Preconditions: Isolated model routes, fixture inputs, configured policies and a private agent workspace are available.<br>1. Exercise each enabled route with its capability fixture. Expect the required operation, model identity and limits.<br>2. Bind capability evidence to the configuration fingerprint and expiry. Expect use only with that configuration before expiry.<br>3. Submit source instructions that request tools, files or network access. Expect evidence output without any requested action.<br>4. Interrupt a local service. Expect a permitted local retry or a blocked operation without cloud traffic.<br>5. Exhaust an explicitly permitted cloud quota with synthetic input. Expect further cloud calls to stop.<br>6. Inspect diagnostics, prompts and broker results. Expect no synthetic secret or unauthorized source content. | REQ-013, REQ-018, REQ-019, REQ-029, REQ-030 |
| M-12 | Preconditions: A test corpus has balanced source types, Polish and English queries, human relevance labels and annotated speaker turns.<br>1. Search for known evidence through the client. Expect the correct immutable locator and original resource for each citation.<br>2. Compare the top results with the relevance labels. Expect the recall and citation targets of QAS-006.<br>3. Rate sampled summary claims against the cited source content. Expect the claim support target of QAS-006.<br>4. Score speaker turns with the stated overlap and alignment policy. Expect the diarization target of QAS-006.<br>5. Disable query embeddings. Expect explicit lexical fallback with valid authorized citations. | REQ-011, REQ-017, REQ-020, REQ-021, QAS-006 |
| M-13 | Preconditions: Isolated jobs, source revisions, stage controls and a second worker are available.<br>1. Pause and resume source imports locally. Expect no new imports while paused and continued work after resume.<br>2. Stop the worker during extraction and restart it. Expect recovery from durable checkpoints without duplicate visible content.<br>3. Delay a lease holder beyond expiry. Expect its publication to fail after another worker claims the job.<br>4. Delete a source revision during extraction. Expect the deletion to take precedence.<br>5. Retry a failed job after restoring its dependency. Expect completion and redacted local feedback.<br>6. Reindex with a changed processing profile. Expect one complete active profile and valid rollback to its predecessor. | REQ-022, REQ-023, REQ-024, REQ-039, REQ-043 |
| M-14 | Preconditions: A test deployment has resource limits, a healthy source, slow dependencies and disposable damaged input.<br>1. Fill each queue while its dependency stalls. Expect bounded memory and continued discovery for the healthy source.<br>2. Deny a dependency or return a rate limit. Expect independent retry timing and redacted degradation status.<br>3. Interrupt database access during a page commit. Expect no publication or cursor advance until recovery.<br>4. Introduce a corrupt artifact. Expect quarantine and recovery from the original capture or archive.<br>5. Submit malicious and oversized source data. Expect rejection without interruption of unrelated work.<br>6. Inspect health, job counts, source lag and rotating logs. Expect separate liveness and readiness without private source data. | REQ-029, REQ-039, REQ-040, REQ-041, REQ-042, UI-02 |
| M-15 | Preconditions: An isolated backup disk, a compatible database client and ongoing test imports are available.<br>1. Initialize a dedicated encrypted backup repository. Expect independent repository identity and key material.<br>2. Export recovery material into independent operator custody. Expect recovery without access to the primary disk.<br>3. Back up during scans, model calls and publication. Expect one consistent database and artifact snapshot.<br>4. Verify the archive and all manifest members. Expect correct hashes, quota state and broker checkpoints without plaintext secrets.<br>5. Check role access to independent credential recovery material. Expect no ordinary application access.<br>6. Change a credential revision outside the worker. Expect stale coverage until the operator refreshes the recovery set. | REQ-028, REQ-035, REQ-036, REQ-037 |
| M-16 | Preconditions: The test repository has older verified archives, a separate archive prefix and disposable backups.<br>1. Miss a scheduled backup and restart scheduling. Expect a catch-up backup.<br>2. Interrupt a backup before verification. Expect preserved older archives, retained necessary pins and no pruning.<br>3. Inspect the staging manifest and pins after interruption. Expect cleanup to exclude referenced artifacts.<br>4. Corrupt a disposable archive during its integrity check. Expect failed recovery readiness and the previous recovery point.<br>5. Verify a fresh archive and apply retention. Expect only the project prefix to be pruned and compacted.<br>6. Disconnect backup storage during imports. Expect continued imports and stale backup status within FAILURE_STATUS_TARGET (60 s). | REQ-035, REQ-036, REQ-038 |
| M-17 | Preconditions: A verified archive, matching release metadata, independent credentials and a separate empty target are available.<br>1. Stop imports and close retrieval in the isolated deployment. Expect no new work or client access.<br>2. Remove the primary disk and attach the surviving archive. Expect recovery to require no original data mount.<br>3. Prepare empty target storage and a compatible isolated database with separate credentials. Expect one preload for the archive passphrase and target database password, without access to production targets.<br>4. Confirm the restore target and verify the archive. Expect validation before extraction.<br>5. Restore the database, artifacts and auxiliary files. Expect valid hashes and no missing active references.<br>6. Inspect restored jobs, secrets and principals. Expect fenced leases, paused imports, revoked tokens and independent credential recovery. | REQ-034, REQ-035, REQ-036, REQ-037, QAS-004 |
| M-18 | Preconditions: An isolated restored copy remains paused. Some sources changed, lost access or became unreachable after the snapshot.<br>1. Verify credential recovery revisions. Expect complete coverage before normal activation.<br>2. Reconcile accounts and sources. Expect hidden deleted, revoked and unverifiable content.<br>3. Rebuild an expired mail inventory and any changed embedding profile. Expect current source state and compatible vectors.<br>4. Register replacement operator-supplied tokens with explicit grants. Expect all old tokens to remain invalid.<br>5. Test citations, searches and direct reads with distinct principals. Expect only authorized, current evidence.<br>6. Resume normal imports and authenticated retrieval. Expect access only to successfully reconciled sources. | REQ-007, REQ-023, REQ-024, REQ-027, REQ-037 |
| M-19 | Preconditions: A tested archive, previous image, pinned replacement image and isolated database copy are available.<br>1. Make a fresh backup before migration. Expect independently recoverable data.<br>2. Apply the migration to the restored copy with the administrative role. Expect schema compatibility and restricted runtime access.<br>3. Exercise retrieval and import on the upgraded copy. Expect valid citations, grants and source captures.<br>4. Simulate an incompatible migration on that copy. Expect rollback to the previous image and matching restored snapshot.<br>5. Rebuild a changed processing profile from captures. Expect a distinct profile and coherent active versions. | REQ-022, REQ-024, REQ-037 |
| M-20 | Preconditions: The target host runs representative model services. An isolated dataset and separate storage are available.<br>1. Exercise concurrent processing under the configured memory caps. Expect adequate memory for the worker and existing services.<br>2. Measure storage throughput during imports and a trial restore. Expect the backup and local restoration targets of QAS-004.<br>3. If database relocation is necessary, back up before changing its configured location. Expect a verified recovery point.<br>4. Restore into the selected location on the isolated deployment. Expect valid disk identity and a usable database before activation. | REQ-034, REQ-037, REQ-042, QAS-004, QAS-007 |

## 7. Other tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-06 | **Type and lint checks.** Check the type and lint contracts of the application interfaces in DESIGN section 6. Expect no type or lint violations. | none |
| STP-OI-06 | **Deployment schema checks.** Validate the configuration and schemas of DESIGN sections 6, 8 and 9 against the resolved deployment. Expect valid structures and consistent ports, mount paths and roles. | DESIGN 6, DESIGN 8, DESIGN 9 |
| STP-OI-06 | **Secret and dependency checks.** Check REQ-029 and the dependency declarations in DESIGN section 9. Inspect tracked files and image metadata. Expect pinned packages and no secret markers. Run the tests without another repository or live credentials. Expect project fixtures and the fake maya-auth store to supply all test inputs. | REQ-029, DESIGN 9.1 |

## 8. Open issues

- **STP-OI-01** — The unit tests of section 1 are planned. They are not written.
- **STP-OI-02** — The component tests of section 2 are planned. They are not written.
- **STP-OI-03** — The functional tests of section 3 are planned. They are not written.
- **STP-OI-04** — The integration tests of section 4 are planned. They are not written.
- **STP-OI-05** — The QAS tests of section 5 are planned. They are not written.
- **STP-OI-06** — The static checks of section 7 are planned. They are not written.
