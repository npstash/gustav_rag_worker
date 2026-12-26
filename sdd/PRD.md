# Product Requirements Document (PRD) — gustav_rag_worker

**SDD template version:** 2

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
- One application image and a separate PostgreSQL container on the target host.
- Ubuntu Server and Docker on the target host (PRD-OI-02).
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

## 7. Constraints

- **C-01** — Model processing stays local unless the operator explicitly permits a cloud route.
- **C-02** — The worker uses one application image, configurable primary storage, and a separate backup disk.

## 8. Open issues

- **PRD-OI-01** — [#2](https://github.com/npstash/gustav_rag_worker/issues/2): The source locations and the accounts that the operator may process.
- **PRD-OI-02** — [#21](https://github.com/npstash/gustav_rag_worker/issues/21): Confirmation that the target host runs Ubuntu Server and supports Docker.
