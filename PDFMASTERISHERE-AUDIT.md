# PDFMasterIsHere — Privacy and File-Lifecycle Audit

**Website:** [PDFMasterIsHere](https://pdfmasterishere.com/)  
**Review date:** 2026-12-02  
**Source baseline:** PDFMaster main, commit `610a0cfd90515881063fa741c21e060082feff76`  
**Review type:** AI-conducted static source-code review  
**Status:** Preliminary; production configuration and behavior have not been independently verified.

## 1. Executive summary

PDFMasterIsHere implements two distinct processing models: browser-only operations and server-assisted operations. Ordinary Free workspaces retain document contents and completed results in the user's browser, rather than in ongoing server-hosted document storage. Server-assisted tools nevertheless upload inputs and use temporary server filesystem copies. Successful jobs trigger input removal, and the browser retrieves completed results and requests deletion of the server job. A default five-minute post-job handoff expiry provides fallback cleanup.

Explicit sharing is a separate, user-initiated workflow that creates a server-side copy of the selected file. Pro processing follows different retention rules. The distinction between processing, temporary storage and ongoing workspace storage is material to assessing confidentiality.

**Conclusion:** The reviewed code supports the intended browser-retained Free workspace architecture and contains controls designed to minimize server-side document retention. It does not support a universal zero-upload or zero-temporary-storage claim. The review also identifies areas requiring validation, notably deletion assurance, capability-link confidentiality, phone-signature persistence and consistency of privacy documentation. Overall application security and regulatory compliance are not established by this review.

**Review provenance:** ChatGPT conducted this static source-code review at the request of the operator of PDFMasterIsHere, who maintains this research repository. Findings are based on inspected source evidence, with limitations stated explicitly. The underlying application source repository is private at the review date. The source identifiers below support reproduction by authorized reviewers, but public readers cannot independently inspect every cited implementation. This is not a third-party certification, penetration test or assurance opinion. No numerical security score or guarantee of safety is assigned.

## 2. Scope and evidence standard

The review examined selected frontend and backend implementations of file ingress, job processing, handoff, workspace persistence, share expiry, job access, transport configuration, phone-signature transfer and related tests. Source was read at the identified baseline. No live security testing, network capture, production infrastructure inspection or execution of the test suite was performed. No customer documents or live credential values were accessed.

| Evidence status | Interpretation |
| --- | --- |
| Source-confirmed | The reviewed implementation contains the stated mechanism; runtime effectiveness is unverified. |
| Configuration-confirmed | A default or checked-in deployment setting was inspected; live overrides may differ. |
| Review finding | A limitation or discrepancy follows from the inspected source; actual production impact may remain unverified. |
| Not assessed | Insufficient evidence to reach a conclusion. |

A code comment or marketing statement alone is not proof of enforcement. The report distinguishes design intent, actual code, configuration defaults, and production behavior. Findings are not claims about competing services.

## 3. File-processing architecture

### 3.1 Browser-only operations

The tool catalog identifies browser-only operations. The backend rejects normal processing requests for tools with that designation. At the reviewed revision, the catalog lists nine browser-marked operations: Base64 to PDF, PDF to Base64, PDF Reader, EPUB Reader, PDF Flipbook, PDF to ZIP, JSON Formatter, JSON Compare and Text Compare.

This is source evidence of a routing restriction, not a complete audit of every browser implementation or optional feature. An explicit sharing or cloud action may introduce another transfer. No browser network tests were performed.

**Source:** `shared/tools.json`; `backend/app/main.py` lines 510–511, 740–741.

### 3.2 Ordinary Free server-assisted processing

1. A server-based tool accepts uploaded document bytes and writes working files inside a job directory.
2. Free plan jobs are marked with the server-keep flag disabled.
3. On successful job completion, the handoff code attempts to delete input and auxiliary asset directories. Failed jobs can retain inputs temporarily to support retry.
4. The frontend fetches result files and available Office previews into browser-held files, then requests deletion of the server job.
5. The backend sets a default five-minute post-job expiry and the worker periodically attempts to remove expired files and job records.

The five-minute deadline starts when the job ends, not when a user selects or uploads a file. Queueing and processing time precede it. The original job uses a general default 30-minute retention setting before handoff updates the expiry. The actual deletion time depends on successful filesystem operations and cleanup-worker availability. This is a configured expiry target, not a guaranteed maximum physical erasure time.

**Source:** `backend/app/main.py` 144–185, 564–641, 1346–1354; `backend/app/config.py` 79, 148–151, 238–251; `backend/app/worker.py` 399–431, 716–722; `backend/app/handoff.py` 18–30; `frontend/src/lib/held.ts` 104–153.

### 3.3 Browser-retained Free workspaces

The frontend stores open and kept workspace documents in IndexedDB and uses session-scoped identifiers to support restoration. The backend recognizes browser-local file references for Free kept workspaces. Server-side workspace records can still contain metadata, including file names and sizes. Free batch results are also designed to remain in browser storage across reloads.

Local cleanup runs on application-controlled expiry and discard paths. Closing a tab is not proof of immediate removal of IndexedDB contents. Shared devices, browser backups, malicious extensions and compromised same-origin scripts remain relevant. Clearing site data removes local site storage through browser controls; files downloaded outside the application have a separate lifecycle.

**Source:** `frontend/src/lib/tab-workspace.ts` 173–195, 220–244, 267–305; `frontend/src/lib/held.ts` 189–215; `backend/app/kept.py` 219, 252–264, 305–340; `backend/tests/test_kept.py` around 274–284.

### 3.4 Explicit share links

Sharing requires an account and creates a separate copy of the selected file on the server. The owner can manage and revoke links. Recipients use a bearer link, subject to expiry and download limits. Expiry is checked before serving a file, and the cleanup worker subsequently attempts deletion. Revocation checks ownership and attempts immediate directory removal. Neither expiry nor revocation can remove copies already downloaded by recipients.

| Setting | Free default | Pro default |
| --- | --- | --- |
| Link lifetime | 30 minutes | 4 days |
| Downloads | 3 per link | 20 per link per day |
| Combined live shared-file storage | 30 MiB | 200 MiB |
| Owner revocation | Supported | Supported |

These values are source configuration defaults, not measurements of the production service. Share links must be treated as confidential credentials.

**Source:** `backend/app/config.py` 152–161; `backend/app/main.py` 1123–1184, 1198–1204, 1226–1264; `backend/app/shares.py` 43–55, 145–178; `backend/app/worker.py` 434–449.

### 3.5 Pro, cloud workflows and other data

Pro job retention defaults to 24 hours from creation. The worker recognizes a bounded exception for pending Pro workspace auto-saves. Optional cloud saves, email delivery, account information, history, authentication tokens, operational logs and payment metadata have separate lifecycles and are not comprehensively audited here.

**Source:** `backend/app/config.py` 146, 216–237; `backend/app/main.py` 1318–1344; `backend/app/worker.py` 403–431; [privacy policy](https://pdfmasterishere.com/privacy) (public reference; live policy not independently fetched during this review).

## 4. Data-retention matrix

| Data or workflow | Location | Intended retention / deletion | Evidence |
| --- | --- | --- | --- |
| Browser-only tool documents | Browser | Operation/workspace-dependent; no ordinary remote processing job | Source-confirmed routing; end-to-end transfers not tested |
| Ordinary Free workspace | Browser memory / IndexedDB | Workspace expiry, discard or later local cleanup | Source-confirmed |
| Free processing inputs | Temporary server filesystem | Successful completion triggers removal; failed inputs may remain for retry | Source-confirmed |
| Free processing results | Server temporarily, then browser | Browser requests deletion after transfer; default five-minute post-job expiry and subsequent cleanup | Source and configuration-confirmed |
| Free kept workspace metadata | Server-side records | Workspace expiry; metadata rather than ordinary browser-local document bytes | Source-confirmed local-reference branch |
| Free shared file | Server | 30-minute default link life; owner revocation and expiry cleanup | Source and configuration-confirmed |
| Pro shared file | Server | Four-day default link life; owner revocation and expiry cleanup | Source and configuration-confirmed |
| Pro processing files | Server | 24-hour default, subject to bounded autosave exception | Source and configuration-confirmed |
| Phone signature transfer | Redis | 15-minute default logical lifetime or removal after retrieval; disk persistence requires verification | Review finding |
| Downloaded user/recipient copies | User or recipient device | Outside the application's cleanup control | Architectural limitation |
| Account records, logs, backups and cloud copies | Varies | Not comprehensively audited | Not assessed |

## 5. Security controls observed

| Control | Assessment | Source |
| --- | --- | --- |
| Free document data minimization | Browser retention and short-lived server handoff implemented | `held.ts`, `tab-workspace.ts`, `handoff.py` |
| Upload validation | File-type/content and size checks present; not a full malicious-file or parser audit | `main.py` 144–185 |
| Job and share identifiers | Cryptographically generated random identifiers used | `main.py` 564, 1180 |
| Download validation | Declared output membership and file existence checked | `main.py` 1092–1105 |
| Share management authorization | Session and owner checks present | `main.py` 1123–1128, 1198–1204; `shares.py` 170–178 |
| Kept workspace authorization | Account session and owner checks present | `kept.py` 252–264 |
| Expiry enforcement | Logical share expiry checks and periodic filesystem cleanup present | `shares.py` 43–55; `worker.py` 403–449 |
| Transport configuration | HTTPS site origin and HSTS in checked-in production configuration | `docker-compose.prod.yml` 66–71; `deploy/Caddyfile` 11, 50–51 |
| Encryption at rest | Not established; storage encryption settings were not audited | Not assessed |
| Parser isolation, supply-chain security, DDoS, XSS, CSRF, full authorization coverage | Not comprehensively reviewed | Not assessed |

The presence of a mechanism does not prove that it behaves correctly under all requests, failures and runtime configurations.

## 6. Findings and recommendations

Priority means recommended remediation or validation order, not a confirmed vulnerability severity or CVSS rating. No exploitability claim is made without supporting evidence.

### PM-01 — Distinguish temporary processing from workspace storage

**Priority:** Medium. **Status:** Source-confirmed architecture and documentation concern.

Remote operations write temporary files even though ordinary Free workspaces retain documents locally. An unqualified statement that files are never uploaded or never stored on a server would be inaccurate. Describe browser-only tools separately and explain temporary processing, retry, share and Pro exceptions. Avoid comparing a local-storage claim with a competitor's remote-processing claim as though they measured the same property.

### PM-02 — Cleanup deadlines and deletion assurance

**Priority:** High validation priority. **Status:** Review finding.

Several cleanup paths suppress filesystem deletion errors. The worker performs periodic cleanup and waits 30 seconds between loop iterations. A configured expiry is not a guarantee of physical removal at the exact deadline. Worker unavailability, failed filesystem operations and backup/snapshot retention have not been tested.

Recommended: check deletion outcomes, preserve retryable cleanup records, monitor overdue files, alert on failures, test restart recovery and document backup retention. Report measured expiry performance rather than claiming guaranteed physical erasure.

**Source:** `handoff.py` 18–30; `worker.py` 403–449, 716–722; `main.py` 1346–1354; `shares.py` 170–178.

### PM-03 — Confidentiality of job and share capabilities

**Priority:** High validation priority. **Status:** Access-control design review; no confirmed exploitation.

The reviewed job endpoints rely on capability-like job identifiers, while the share recipient workflow deliberately uses bearer links. Random identifiers are useful, but confidentiality depends on preventing disclosure and enforcing the intended authorization boundaries. The reviewed share-management handlers additionally check ownership.

Recommended: complete the authorization review across job, batch, preview, export and sharing workflows; verify cache controls, referrer policy, log redaction and token lifecycle; test cross-account isolation with synthetic files in an authorized staging environment. Do not equate random identifiers with comprehensive authorization assurance.

**Source:** `main.py` 1077–1105, 1123–1184, 1226–1264, 1346–1354.

### PM-04 — Phone-signature storage claim and Redis persistence

**Priority:** High validation priority. **Status:** Configuration discrepancy; live persistence unverified.

The phone-signature implementation stores the image as an encoded value in Redis and removes the session after retrieval, with a default 15-minute logical lifetime. Its comments describe memory-only storage. However, the checked-in production Compose file enables Redis append-only persistence on a named volume. If signature data uses that persistent Redis instance, it may be written to disk and may remain in persistence artifacts after logical deletion. The live Redis routing and physical storage were not verified.

Recommended: use a verified non-persistent store for ephemeral signature bytes or equivalent isolation, review backups, test using synthetic data, and align privacy documentation with the actual configuration. Verify concurrent retrieval and expiration before asserting strict one-time delivery.

**Source:** `backend/app/phone_sign.py` 1–17, 28–74; `docker-compose.prod.yml` 57–64.

### PM-05 — Browser-local copies have their own risks

**Priority:** Medium. **Status:** Source-confirmed design limitation.

IndexedDB persistence supports restoration but may leave local copies until a browser-side cleanup path executes. A browser-retained architecture reduces remote exposure without making shared computers, extensions, compromised scripts or browser backups safe by default.

Recommended: provide clear local-data removal controls and expiry disclosures; test discard, tab closure/reopening, storage-disabled environments and workspace expiry. Evaluate browser-origin script restrictions and dependency integrity separately.

**Source:** `frontend/src/lib/tab-workspace.ts` 173–195, 220–244, 267–305.

### PM-06 — Align privacy statements and configuration

**Priority:** Medium. **Status:** Source documentation inconsistency.

The privacy-policy source includes a 30-minute statement in its metadata and a historical 30-minute result-access description, while its ordinary Free processing section specifies a five-minute handoff. The checked-in configuration also distinguishes the workspace lifetime from the post-job handoff. These concepts should be explicitly labeled to avoid ambiguity. The phone-signature statement should also be reconciled with PM-04.

Recommended: maintain a single documented retention matrix, generate applicable policy values from reviewed configuration where practical, and include privacy documentation changes in the same review as changes to file-handling behavior.

**Source:** `frontend/src/app/[lang]/privacy/page.tsx`; `backend/app/config.py` 79, 146–161.

## 7. Existing tests and independent validation plan

The inspected test source includes cases for upload limits, output selection, password cleanup, deletion, job expiry and browser-local kept-workspace references. These tests are evidence that such cases were considered; they were not run during this review.

**Test source:** `backend/tests/test_api.py` 122–155, 231–294, 539–580; `backend/tests/test_kept.py` around 274–284.

The following validation is required before upgrading the report's assurance level. All tests must use synthetic non-sensitive documents and authorized environments.

| Validation | Acceptance criterion | Status |
| --- | --- | --- |
| Browser-only operations | Network observation finds no document-content transmission during each documented local operation | Not run |
| Free successful processing | Temporary inputs removed; result handoff succeeds; server copy removal confirmed | Not run |
| Failed or abandoned Free jobs | Retry behavior and eventual removal measured after expiry | Not run |
| Worker interruption and cleanup failure | Overdue files detected, recoverable cleanup verified, no unbounded retention | Not run |
| Free browser persistence | Workspace restoration and expiry/discard behavior confirmed across browsers | Not run |
| Share expiry, revocation and download limits | Authorized test links enforce configured policies, with server-copy cleanup verified separately | Not run |
| Pro retention and autosave exception | Effective retention matches documented settings and exception boundaries | Not run |
| Access-control isolation | Intended permissions enforced between test accounts and sessions | Not run |
| Phone-signature transfer | Logical expiry, retrieval behavior and non-persistence claims independently established | Not run |
| Infrastructure and dependencies | TLS, encryption at rest, backups, logs, worker isolation and software dependencies reviewed | Not run |

For each test, record the application commit/build, effective configuration, exact operation, date, synthetic fixture hash, observed network or storage behavior, expected result and limitations. Absence of a downloadable file does not establish physical deletion from disks or backups. Use sanitized evidence; never publish credentials, live capability tokens or customer data.

## 8. Suggested public privacy statement

> Ordinary Free workspaces keep their documents in your browser. Browser-only tools operate locally. Tools requiring server processing temporarily upload and process files; successful jobs are designed to remove inputs, return results to your browser and delete the server job, with a configured five-minute post-job fallback expiry. Explicit sharing stores a selected file on the server for the link's lifetime. Pro and optional integrations follow separate retention rules.

This statement describes the reviewed architecture and its configured intent, not an independently verified production guarantee.

## 9. Limitations and unresolved questions

- No production build-to-source attestation, network capture, executed tests or independent infrastructure inspection.
- Effective runtime retention settings, server encryption at rest, backup behavior and actual deletion timings are not established.
- The review is targeted to file privacy and lifecycle mechanisms; it is not an exhaustive audit of the application's source, dependencies, authentication, parsers or other features.
- The phone-signature persistence discrepancy requires further verification and remediation as appropriate.
- GDPR compliance, third-party access restrictions and absence of tracking or AI training have not been independently verified.
- A public comparison must apply the same evidence standard to all providers. Source access to one service does not justify stronger claims about competitors that cannot be inspected.

## 10. References and revision history

- [PDFMasterIsHere website](https://pdfmasterishere.com/)
- [Privacy policy](https://pdfmasterishere.com/privacy)
- [Free PDF tools privacy comparison](README.md)
- Application source baseline: private repository PDFMaster, commit `610a0cfd90515881063fa741c21e060082feff76`. Source paths and line ranges throughout this report refer to that revision.
- 2026-12-02: Initial static review, retention matrix, findings and unexecuted validation plan.

Corrections supported by verifiable evidence are welcome. Future revisions should identify resolved findings, new evidence, and any changes in the audited application version.
