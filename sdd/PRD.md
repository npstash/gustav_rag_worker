# Product Requirements Document (PRD) — gustav_rag_worker

**SDD template version:** 2

## Terms

- **worker:** The part of gustav_rag_worker that imports the sources: it discovers the objects, extracts the evidence and publishes it.
- **collection:** The documents of one account or of one source. A grant gives access to a collection.
- **document:** One imported object of a source: a recording, a photo, a mail message or a Google Doc.
- **document version:** The extracted content of one revision of a document, made with one processing profile. Retrieval shows one version of a document: the visible version.
- **evidence:** Text that the worker extracts from a document, with a locator to its place in the document. A generated summary is not evidence.
- **evidence chunk:** One part of the extracted text of a document version. It has an evidence locator and an original reference.
- **evidence locator:** The position of evidence in one document version, e.g. a time range of a recording or a tab of a Google Doc.
- **original reference:** The link or the filename that identifies the original resource of a result at its source.
- **model route:** A configured path to a model service for one kind of work, e.g. summaries or vision. A local route stays on the local network. A cloud route sends content to a cloud service.
- **processing profile:** The extractor version, the prompts and the models that make a document version. A change of one of them makes a new profile.
- **MCP endpoint:** The HTTP listener of the system for agents. It serves the retrieval tools over the Model Context Protocol (MCP).
- **credential store:** The interface of maya-auth through which a process reads its secrets.
- **evaluation corpus:** A curated set of documents and queries with known evidence, for the measurement of the retrieval quality.

## 1. Goal and context

- **Problem:** Recordings, photos, mail, and documents reside in separate stores. Agents need to find information across them.
- **Why now:** The operator needs agents to find new and changed content without manual imports.
- **Vision:** An authorized agent can retrieve local evidence and follow its citation to the original resource.

## 2. Target group

- **Main users:** The operator and authorized agents on the LAN.
- **Personas / segments:** The operator configures sources, model routes, storage, and backups. The maintainer diagnoses import failures locally.
- **Key needs:** Agents need access to evidence from authorized collections. The operator needs permission to process each source (PRD-OI-01).

## 3. Success criteria (metrics)

| Metric | Current state | Target |
| --- | --- | --- |
| Source coverage | — | The manual tests pass for recordings, photos, mail, and documents. |
| Evidence traceability | — | Each result includes an original reference and an evidence locator. |
| Isolation | — | Only the authenticated MCP endpoint accepts LAN connections. |
| Recovery | — | An isolated restore from the backup disk returns consistent data and authenticated retrieval. |
| Retrieval usefulness | — | Search and extraction return supported evidence with valid original references on the evaluation corpus. |
| Incremental imports | — | Repeated imports produce no duplicate visible versions. |

## 4. Scope

### In scope

- Scheduled imports from local recording folders and Nextcloud photo folders.
- Direct Google API access to each authorized Gmail and Google Docs account.
- Local transcription with speaker turns and explicit identification of incomplete transcripts.
- Photo descriptions from a verified local vision model.
- Summaries, evidence chunks, embeddings, and local hybrid search.
- Authenticated MCP access to authorized accounts, with original links and recording filenames.
- Secret access through the credential store of maya-auth.
- One application image and a separate PostgreSQL container on the target host (PRD-OI-02).
- Image releases, Compose deployment, operator instructions, monitoring, and encrypted Borg backups.

### Out of scope (non-goals)

- Changes to sources, outgoing mail, public sharing, and public internet listeners.
- A web dashboard, biometric speaker identification, and automatic face identification.
- Gmail attachments, Sheets, Slides, other Drive files, and Nextcloud videos.
- Automatic model downloads without an operator-selected model license and revision.
- Use of a generated summary as source evidence.
- High availability across hosts and automatic destructive recovery.

## 5. User stories

### S-01 — Import recordings with speaker turns

As an operator, I need to import recordings with speaker turns.

### S-02 — Find photographed information

As an agent, I need to find information in photos.

### S-03 — Search selected mail accounts

As an agent, I need to search selected mail accounts.

### S-04 — Search current Google Docs

As an agent, I need to search current Google Docs.

### S-05 — Retrieve reliable evidence

As an agent, I need reliable evidence and references to its source.

### S-06 — Protect accounts and credentials

As an operator, I need to protect accounts and credentials.

### S-07 — Recover after storage failure

As an operator, I need to recover data after a storage failure.

### S-08 — Operate without manual import work

As an operator, I need imports to run without manual intervention.

## 6. Drivers

- **D-01** — Agents need to find new and changed content without manual imports.
- **D-02** — Sources can contain sensitive data and instructions. Agents get evidence only from authorized collections.
- **D-03** — An agent must be able to follow each result to the original resource.
- **D-04** — The operator must be able to recover the data after a failure of the primary storage.
- **D-05** — Imports run without manual intervention. Repeated imports produce no duplicate visible versions.
- **D-06** — Agents search during imports and need the results in a short time.
- **D-07** — The service holds secrets of other systems. No image, repository file, log or client gets them.
- **D-08** — A fault in the service container must not give access to the host.
- **D-09** — The backup disk can leave the host.

## 7. Constraints

- **C-01** — Model processing stays local unless the operator explicitly permits a cloud route.
- **C-02** — The worker uses one application image, configurable primary storage, and a separate backup disk.

## 8. Open issues

- **PRD-OI-01** — [#2](https://github.com/npstash/gustav_rag_worker/issues/2): The source locations and the accounts that the operator may process.
- **PRD-OI-02** — [#21](https://github.com/npstash/gustav_rag_worker/issues/21): Confirmation that the target host runs Ubuntu Server and supports Docker.
