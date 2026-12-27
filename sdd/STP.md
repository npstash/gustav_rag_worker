# Software Test Plan (STP) — gustav_rag_worker

**SDD template version:** 2

## Terms

None.

## Test environment

No test is written. DESIGN and this plan state these properties of the planned tests:

- **Test doubles:** The tests of section 1 use a fake credential store of maya-auth.
- **Isolation:** Test output goes into the `.local_assets/` directory of the project.
- **Phases:** DESIGN 9.4 gives the folder of each test phase.
- **Test data:** None.

## 1. Automatic tests

- **Framework:** not known (STP-OI-03)
- **Command:** not known (STP-OI-03)
- **Marks:** none
- **Needs:** A private PostgreSQL with pgvector. The installed Borg executable, or a project-local distribution package of Borg. The tests need no live credentials and no checkout of another repository. Project fixtures and the fake credential store supply all test inputs.

| Item | Tests |
| --- | --- |
| REQ-001 | STP-OI-03 |
| REQ-002 | STP-OI-03 |
| REQ-003 | STP-OI-03 |
| REQ-004 | STP-OI-03 |
| REQ-005 | STP-OI-03 |
| REQ-006 | STP-OI-03 |
| REQ-007 | STP-OI-03 |
| REQ-008 | STP-OI-03 |
| REQ-009 | STP-OI-03 |
| REQ-010 | STP-OI-03 |
| REQ-011 | STP-OI-03 |
| REQ-012 | STP-OI-03 |
| REQ-013 | STP-OI-03 |
| REQ-014 | STP-OI-03 |
| REQ-015 | STP-OI-03 |
| REQ-016 | STP-OI-03 |
| REQ-017 | STP-OI-03 |
| REQ-018 | STP-OI-03 |
| REQ-019 | STP-OI-03 |
| REQ-020 | STP-OI-03 |
| REQ-021 | STP-OI-03 |
| REQ-022 | STP-OI-03 |
| REQ-023 | STP-OI-03 |
| REQ-024 | STP-OI-03 |
| REQ-025 | STP-OI-03 |
| REQ-026 | STP-OI-03 |
| REQ-027 | STP-OI-03 |
| REQ-028 | STP-OI-03 |
| REQ-029 | STP-OI-03, STP-OI-06 |
| REQ-030 | STP-OI-03 |
| REQ-031 | STP-OI-03 |
| REQ-032 | STP-OI-03 |
| REQ-033 | STP-OI-03 |
| REQ-034 | STP-OI-03 |
| REQ-035 | STP-OI-03 |
| REQ-036 | STP-OI-03 |
| REQ-037 | STP-OI-03 |
| REQ-038 | STP-OI-03 |
| REQ-039 | STP-OI-03 |
| REQ-040 | STP-OI-03 |
| REQ-041 | STP-OI-03 |
| REQ-042 | STP-OI-03 |
| REQ-043 | STP-OI-03 |
| REQ-044 | STP-OI-03 |
| UI-01 | STP-OI-03 |
| UI-02 | STP-OI-03 |
| DESIGN 6.1: MCP endpoint | STP-OI-02, STP-OI-06 |
| DESIGN 6.1: Internal RAG backend | STP-OI-01, STP-OI-02, STP-OI-06 |
| DESIGN 6.1: Local operator interface | STP-OI-02, STP-OI-03 |
| DESIGN 6.2 | STP-OI-02 |
| DESIGN 6.2: Source connector | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: Audio adapter | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: Model adapters | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: Credentials | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: Job and artifact repositories | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: RAG publisher | STP-OI-01, STP-OI-02 |
| DESIGN 6.2: Backup coordinator | STP-OI-01, STP-OI-02 |
| DESIGN 8.1 | STP-OI-07 |
| DESIGN 8.2 | STP-OI-02 |
| DESIGN 8.3 | STP-OI-01 |
| DESIGN 8.4 | STP-OI-01, STP-OI-02, STP-OI-06 |
| DESIGN 8.5 | STP-OI-02 |

## 2. Tests with the external services

- **Framework:** not known (STP-OI-04)
- **Command:** not known (STP-OI-04)
- **Marks:** none
- **Needs:** The services that the system uses: Nextcloud AIO, the Google accounts, the local audio service, the Agent Broker with OpenCode, LiteLLM, the local model services, an enabled cloud route, PostgreSQL with pgvector, a credential daemon with a vault, and Borg. An MCP client that trusts the local certificate authority. A build of the application image. The credentials of these services.

| Item | Tests |
| --- | --- |
| REQ-005 | STP-OI-04 |
| REQ-006 | STP-OI-04 |
| REQ-007 | STP-OI-04 |
| REQ-008 | STP-OI-04 |
| REQ-010 | STP-OI-04 |
| REQ-011 | STP-OI-04 |
| REQ-012 | STP-OI-04 |
| REQ-013 | STP-OI-04 |
| REQ-014 | STP-OI-04 |
| REQ-016 | STP-OI-04 |
| REQ-017 | STP-OI-04 |
| REQ-018 | STP-OI-04 |
| REQ-019 | STP-OI-04 |
| REQ-020 | STP-OI-04 |
| REQ-021 | STP-OI-04 |
| REQ-022 | STP-OI-04 |
| REQ-024 | STP-OI-04 |
| REQ-025 | STP-OI-04 |
| REQ-027 | STP-OI-04 |
| REQ-028 | STP-OI-04 |
| REQ-029 | STP-OI-04 |
| REQ-030 | STP-OI-04 |
| REQ-031 | STP-OI-04 |
| REQ-032 | STP-OI-04 |
| REQ-033 | STP-OI-04 |
| REQ-035 | STP-OI-04 |
| REQ-036 | STP-OI-04 |
| REQ-037 | STP-OI-04 |
| REQ-039 | STP-OI-04 |
| REQ-042 | STP-OI-04 |

## 3. Scenario tests

- **Framework:** not known (STP-OI-05)
- **Command:** not known (STP-OI-05)
- **Marks:** none
- **Needs:** A deployment with its dependencies and active imports. A LAN client. The evaluation corpus with its labels. A backup disk with the test data.

| Item | Tests |
| --- | --- |
| QAS-001 | STP-OI-05 |
| QAS-002 | STP-OI-05 |
| QAS-003 | STP-OI-05 |
| QAS-004 | STP-OI-05 |
| QAS-005 | STP-OI-05 |
| QAS-006 | STP-OI-05 |
| QAS-007 | STP-OI-05 |

## 4. Manual tests

- **Framework:** manual
- **Needs:** The preconditions of each test give its needs.

### M-01 — Disks and mounts

Preconditions: An isolated target environment has two disposable physical disks, test recordings, the configured host user and a separate owner of the database directory.

1. Mount each disk by its configured filesystem UUID. Expect distinct physical devices.
2. Set the configured root markers and these owners. Expect writable database and staging directories on the primary disk.
3. Inspect the recording mount from the application role. Expect read-only access.
4. Start with the primary disk absent and an empty bind directory present. Expect startup refusal before any database write.
5. Repeat with a wrong marker, the wrong device and insufficient space. Expect writes to stop in each case.
6. Reconnect the correct media. Expect successful checks without false source removals.

### M-02 — Configuration and images

Preconditions: A test deployment has the deploy bundle of a release, pinned dependency revisions, compatible PostgreSQL tools and separate role inputs.

1. Validate the example configuration with dummy substitutions. Expect valid structure.
2. Validate the production configuration with an unresolved required value. Expect rejection.
3. Supply the required deployment values through their configured inputs. Expect agreement between the resolved paths, ports and mounts.
4. Pull the application image of the release. Expect the worker and backup roles to use the same image.
5. Inspect image layers and build metadata for synthetic secret markers. Expect no marker or private source checkout.
6. Start the configured dependencies. Expect only the specified images and the expected database major version.

### M-03 — Database roles

Preconditions: An isolated database, an administrative identity and independent application and backup credentials are available.

1. Create the restricted database roles through the database administration interface. Expect distinct role identities.
2. Apply the schema through the local administrative interface. Expect the schema and grants without a password change.
3. Exercise normal imports and a backup with the respective roles. Expect both operations to succeed.
4. Attempt role management and principal modification as the application role. Expect denial.
5. Restart the initialized database without its bootstrap secret mount. Expect startup with the initialized volume.

### M-04 — Credential sources

Preconditions: An isolated test environment has a credential daemon, a disposable vault, and role-specific environment inputs.

1. Supply distinct test values for the same mapping at the daemon, vault and environment. Expect the command to use the daemon value.
2. Remove the daemon value and restart. Expect the vault value.
3. Remove the vault value and restart with the environment input. Expect the environment value and no secret variable in child processes.
4. Repeat with a file-backed environment input. Expect the same read behavior and removal of the file variable.
5. Remove the required input from all sources and restart. Expect a redacted startup failure.
6. Restore the input and restart. Expect normal operation, unchanged stored values and no exposed credential.

### M-05 — Principal registration

Preconditions: Test sources exist. A compatible client trusts the local CA. The operator has independent test credentials.

1. Run discovery for each source. Expect a registered source identity before assignment of grants.
2. Supply an operator-generated token through the configured secret input. Expect registration to store only its digest.
3. Give the client that token through its own protected input. Expect access only to the assigned sources.
4. Revoke the principal. Expect immediate denial with the old token.
5. Register the principal with a new operator-generated token and explicit grants. Expect only the replacement token to work.

### M-06 — Network boundary

Preconditions: Separate LAN clients, trusted certificates and the intended private networks are available.

1. Inspect Docker bindings and forwarding rules. Expect only the MCP endpoint on the selected LAN address.
2. Probe the deployment from another machine over IPv4 and available IPv6. Expect no access to the database, internal RAG or backup service.
3. Connect with missing, wrong, expired and revoked tokens. Expect authentication failure before tool dispatch.
4. Connect with an invalid certificate, Host or supplied Origin. Expect failure for each case.
5. Connect with the authorized client and a valid token. Expect MCP initialization and permitted tool calls.
6. Contact the audio service from the application network. Expect private reachability without a new LAN listener.

### M-07 — Recordings

Preconditions: A test root has consented recordings with known speakers, quiet intervals and overlapping speech. One file requires splitting.

1. Add a growing recording. Expect no import before its size and modification time stabilize.
2. Import the labeled recordings. Expect timestamps aligned to the original and distinct unaligned part labels.
3. Open an audio citation. Expect the original filename and the matching time interval.
4. Disable diarization for an import. Expect blocked complete publication and a capability diagnostic.
5. Restore the verified audio profile. Expect recovery of the job and unchanged source bytes.

### M-08 — Photos

Preconditions: A read-only Nextcloud test account can access a folder with a nested photo and known visible text.

1. Exercise the vision route with an annotated image. Expect matching observations before the profile accepts production input.
2. Import JPEG, PNG and HEIC examples. Expect source references and separate observed text, descriptions and uncertainties.
3. Rename a photo. Expect the same source ID with an updated locator.
4. Remove access to one photo. Expect its removal from authorized retrieval.
5. Open a remaining citation as the test account. Expect the original photo.

### M-09 — Mail

Preconditions: Two isolated Google accounts have read-only authorization and test messages with headers, MIME parts and attachments.

1. Verify the configured account identity for each authorization. Expect a match before any import.
2. Add mail during initial inventory. Expect history replay to discover it.
3. Inspect normalized evidence and its original reference. Expect the correct account, message, body part and attachment metadata.
4. Invalidate one account's history marker. Expect a complete inventory without duplicate visible versions.
5. Revoke that account's authorization. Expect hidden results for it and continued imports for the other account.
6. Restore its authorization and reconcile changes. Expect only currently authorized mail to return.

### M-10 — Google Docs

Preconditions: An authorized account has a multi-tab test document with nested structure and a configured shared drive.

1. Add and edit a document during inventory. Expect Drive change replay and a consistent content revision.
2. Inspect headings, tables, headers, footers and footnotes. Expect the corresponding text and source positions.
3. Inspect embedded images and unresolved elements. Expect visible extraction warnings.
4. Open a result with its tab locator. Expect the original document and tab.
5. Remove the source permission. Expect no further document content or metadata in retrieval.

### M-11 — Model routes

Preconditions: Isolated model routes, fixture inputs, configured policies and a private agent workspace are available.

1. Exercise each enabled route with its capability fixture. Expect the required operation, model identity and limits.
2. Bind capability evidence to the configuration fingerprint and expiry. Expect use only with that configuration before expiry.
3. Submit source instructions that request tools, files or network access. Expect evidence output without any requested action.
4. Interrupt a local service. Expect a permitted local retry or a blocked operation without cloud traffic.
5. Exhaust an explicitly permitted cloud quota with synthetic input. Expect further cloud calls to stop.
6. Inspect diagnostics, prompts and broker results. Expect no synthetic secret or unauthorized source content.

### M-12 — Evidence quality

Preconditions: A test corpus has balanced source types, Polish and English queries, human relevance labels and annotated speaker turns.

1. Search for known evidence through the client. Expect the correct immutable locator and original resource for each citation.
2. Compare the top results with the relevance labels. Expect the recall and citation targets of QAS-006.
3. Rate sampled summary claims against the cited source content. Expect the claim support target of QAS-006.
4. Score speaker turns with the stated overlap and alignment policy. Expect the diarization target of QAS-006.
5. Disable query embeddings. Expect explicit lexical fallback with valid authorized citations.

### M-13 — Job control and recovery

Preconditions: Isolated jobs, source revisions, stage controls and a second stage executor are available.

1. Pause and resume source imports locally. Expect no new imports while paused and continued work after resume.
2. Stop the worker during extraction and restart it. Expect recovery from durable checkpoints without duplicate visible content.
3. Delay a lease holder beyond expiry. Expect its publication to fail after another stage executor claims the job.
4. Delete a source revision during extraction. Expect the deletion to take precedence.
5. Retry a failed job after restoring its dependency. Expect completion and redacted local feedback.
6. Reindex with a changed processing profile. Expect one complete active profile and valid rollback to its predecessor.

### M-14 — Load and failures

Preconditions: A test deployment has resource limits, a healthy source, slow dependencies and disposable damaged input.

1. Fill each queue while its dependency stalls. Expect bounded memory and continued discovery for the healthy source.
2. Deny a dependency or return a rate limit. Expect independent retry timing and redacted degradation status.
3. Interrupt database access during a page commit. Expect no publication or cursor advance until recovery.
4. Introduce a corrupt artifact. Expect quarantine and recovery from the original capture or archive.
5. Submit malicious and oversized source data. Expect rejection without interruption of unrelated work.
6. Inspect health, job counts, source lag and rotating logs. Expect separate liveness and readiness without private source data.

### M-15 — Backup

Preconditions: An isolated backup disk, a compatible database client and ongoing test imports are available.

1. Initialize a dedicated encrypted backup repository. Expect independent repository identity and key material.
2. Export recovery material into independent operator custody. Expect recovery without access to the primary disk.
3. Back up during scans, model calls and publication. Expect one consistent database and artifact snapshot.
4. Verify the archive and all manifest members. Expect correct hashes, quota state and broker checkpoints without plaintext secrets.
5. Check role access to independent credential recovery material. Expect no ordinary application access.
6. Change a credential revision outside the system. Expect stale coverage until the operator refreshes the recovery set.

### M-16 — Backup failures and retention

Preconditions: The test repository has older verified archives, a separate archive prefix and disposable backups.

1. Miss a scheduled backup and restart scheduling. Expect a catch-up backup.
2. Interrupt a backup before verification. Expect preserved older archives, retained necessary pins and no pruning.
3. Inspect the staging manifest and pins after interruption. Expect cleanup to exclude referenced artifacts.
4. Corrupt a disposable archive during its integrity check. Expect failed recovery readiness and the previous recovery point.
5. Verify a fresh archive and apply retention. Expect only the project prefix to be pruned and compacted.
6. Disconnect backup storage during imports. Expect continued imports and stale backup status within FAILURE_STATUS_TARGET (60 s).

### M-17 — Isolated restore

Preconditions: A verified archive, matching release metadata, independent credentials and a separate empty target are available.

1. Stop imports and close retrieval in the isolated deployment. Expect no new work or client access.
2. Remove the primary disk and attach the surviving archive. Expect recovery to require no original data mount.
3. Prepare empty target storage and a compatible isolated database with separate credentials. Expect one preload for the archive passphrase and target database password, without access to production targets.
4. Confirm the restore target and verify the archive. Expect validation before extraction.
5. Restore the database, artifacts and auxiliary files. Expect valid hashes and no missing active references.
6. Inspect restored jobs, secrets and principals. Expect fenced leases, paused imports, revoked tokens and independent credential recovery.

### M-18 — Activation after a restore

Preconditions: An isolated restored copy remains paused. Some sources changed, lost access or became unreachable after the snapshot.

1. Verify credential recovery revisions. Expect complete coverage before normal activation.
2. Reconcile accounts and sources. Expect hidden deleted, revoked and unverifiable content.
3. Rebuild an expired mail inventory and any changed embedding profile. Expect current source state and compatible vectors.
4. Register replacement operator-supplied tokens with explicit grants. Expect all old tokens to remain invalid.
5. Test citations, searches and direct reads with distinct principals. Expect only authorized, current evidence.
6. Resume normal imports and authenticated retrieval. Expect access only to successfully reconciled sources.

### M-19 — Migration

Preconditions: A tested archive, previous image, pinned replacement image and isolated database copy are available.

1. Make a fresh backup before migration. Expect independently recoverable data.
2. Apply the migration to the restored copy with the administrative role. Expect schema compatibility and restricted runtime access.
3. Exercise retrieval and import on the upgraded copy. Expect valid citations, grants and source captures.
4. Simulate an incompatible migration on that copy. Expect rollback to the previous image and matching restored snapshot.
5. Rebuild a changed processing profile from captures. Expect a distinct profile and coherent active versions.

### M-20 — Capacity of the target host

Preconditions: The target host runs representative model services. An isolated dataset and separate storage are available.

1. Exercise concurrent processing under the configured memory caps. Expect adequate memory for the system and existing services.
2. Measure storage throughput during imports and a trial restore. Expect the backup and local restoration targets of QAS-004.
3. If database relocation is necessary, back up before changing its configured location. Expect a verified recovery point.
4. Restore into the selected location on the isolated deployment. Expect valid disk identity and a usable database before activation.

| Item | Tests |
| --- | --- |
| REQ-001 | M-07 |
| REQ-002 | M-07 |
| REQ-005 | M-08 |
| REQ-006 | M-09 |
| REQ-007 | M-09, M-18 |
| REQ-008 | M-10 |
| REQ-009 | M-09 |
| REQ-010 | M-07 |
| REQ-011 | M-07, M-12 |
| REQ-012 | M-07 |
| REQ-013 | M-08, M-11 |
| REQ-014 | M-08 |
| REQ-015 | M-09 |
| REQ-016 | M-10 |
| REQ-017 | M-12 |
| REQ-018 | M-11 |
| REQ-019 | M-11 |
| REQ-020 | M-12 |
| REQ-021 | M-07, M-08, M-10, M-12 |
| REQ-022 | M-13, M-19 |
| REQ-023 | M-08, M-09, M-10, M-13, M-18 |
| REQ-024 | M-13, M-18, M-19 |
| REQ-025 | M-05, M-06 |
| REQ-026 | M-06 |
| REQ-027 | M-03, M-05, M-06, M-18 |
| REQ-028 | M-03, M-04, M-05, M-15 |
| REQ-029 | M-02, M-04, M-11, M-14 |
| REQ-030 | M-11 |
| REQ-031 | M-01 |
| REQ-032 | M-02 |
| REQ-033 | M-02 |
| REQ-034 | M-01, M-17, M-20 |
| REQ-035 | M-15, M-16, M-17 |
| REQ-036 | M-03, M-15, M-16, M-17 |
| REQ-037 | M-15, M-17, M-18, M-19, M-20 |
| REQ-038 | M-16 |
| REQ-039 | M-13, M-14 |
| REQ-040 | M-14 |
| REQ-041 | M-14 |
| REQ-042 | M-01, M-14, M-20 |
| REQ-043 | M-13 |
| REQ-044 | M-02 |
| UI-02 | M-14 |
| QAS-003 | M-06 |
| QAS-004 | M-17, M-20 |
| QAS-006 | M-12 |
| QAS-007 | M-20 |

## Open issues

- **STP-OI-01** — [#29](https://github.com/npstash/gustav_rag_worker/issues/29): The tests of the unit phase for the DESIGN items of section 1 are planned. They are not written.
- **STP-OI-02** — [#30](https://github.com/npstash/gustav_rag_worker/issues/30): The tests of single containers and single components for the DESIGN items of section 1 are planned. They are not written.
- **STP-OI-03** — [#31](https://github.com/npstash/gustav_rag_worker/issues/31): The tests of the functional phase for the requirements and the UI entries of section 1 are planned. They are not written. The framework and the command of section 1 are not known.
- **STP-OI-04** — [#32](https://github.com/npstash/gustav_rag_worker/issues/32): The tests of section 2 are planned. They are not written. The framework and the command of section 2 are not known.
- **STP-OI-05** — [#33](https://github.com/npstash/gustav_rag_worker/issues/33): The tests of section 3 are planned. They are not written. The framework and the command of section 3 are not known.
- **STP-OI-06** — [#34](https://github.com/npstash/gustav_rag_worker/issues/34): The checks of the static phase for the items of section 1 are planned. They are not written.
- **STP-OI-07** — [#46](https://github.com/npstash/gustav_rag_worker/issues/46): The tests of the relational state of section 1 are planned. They are not written.
