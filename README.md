# Free PDF Tools: File Privacy & Security Comparison

**Research date:** 2026-12-02  
**Scope:** Publicly accessible online PDF services with free functionality, including limited free tiers and trials, plus clearly labeled self-hosted alternatives.  
**Status:** Preliminary policy-based directory and AI-conducted source-code review of PDFMasterIsHere; no independent runtime or infrastructure audit has been performed. Competitor entries are provisional: their linked first-party documents and quoted retention periods require individual re-verification before being treated as established findings.

## Why this directory exists

PDFs often contain passports, tax returns, employment contracts, bank details, medical records, business secrets and signatures. A free online tool may upload a document to a processing server, keep it temporarily, or perform the entire operation locally. These architectures have materially different confidentiality properties.

This directory compares what each service publicly says about handling documents. Uploading a document is not evidence that a provider is malicious, and local processing does not prove that a website is free of vulnerabilities. Price, popularity, HTTPS and a short deletion window are not substitutes for understanding the complete file lifecycle.

**Disclosure:** This repository is maintained by the operator of [PDFMasterIsHere](https://pdfmasterishere.com/), a service included in the comparison. The same evidence standard applies to it and all other providers. No commercial relationship with the other providers is asserted. Corrections supported by primary sources are welcome.

## 1. How to read the comparison

| Classification | Meaning |
| --- | --- |
| Local (claimed) | The provider states that the relevant operations run on the user's device without uploading document content. Not independently tested. |
| Server | The provider documents uploads or remote document processing. |
| Mixed | Both local and server processing are documented, depending on tool or mode. |
| Hosted / self-hosted | Processing depends on deployment; a private deployment is not the same as a public hosted service. |
| Unverified | Available evidence is insufficient to classify the operation or its retention reliably. |

Retention refers to the provider's stated document retention, not its retention of IP addresses, file names, account records, logs or analytics. Deletion triggers differ, and a stated download-link expiry is not necessarily physical deletion. "N/A" for local processing means there should be no server-side document copy in the stated local workflow; it does not mean that the browser retains no data. HTTPS protects data in transit, not from the recipient server.

### Evidence levels

- **P:** First-party policy, official FAQ or official tool documentation; statements are provider claims, not independently verified facts about production infrastructure.
- **O:** Operator statement without independently accessible supporting evidence.
- **T (future):** Reproducible browser network observation, scoped to an exact tool, configuration and date.
- **A (future):** Independently audited implementation or infrastructure evidence. No provider has been awarded T or A in this initial report.

## 2. Comparison directory

The rows describe ordinary document workflows where evidence was available. Cloud saves, sharing, AI, account history and different processing modes may change the result. Free availability is not a guarantee of unlimited use; exact quotas and subscription terms must be checked before use.

| Service | Processing model | Stated document retention | Free access / material caveat | Evidence |
| --- | --- | --- | --- | --- |
| [Adobe Acrobat Online](https://www.adobe.com/acrobat/online.html) | Server | Anonymous files deleted after a short, unspecified interval; signing in can save files to Adobe cloud storage | Limited free transactions; account storage differs | P · [Official FAQ](https://helpx.adobe.com/ph_fil/document-cloud/faq/try-acrobat-online-services.html) |
| [AvePDF](https://avepdf.com/) | Server (documented tools) | Files accessible for up to 30 minutes from upload; manual clearing available; physical deletion deadline not established here | Free online functionality; quotas not verified | P · [Annotator](https://avepdf.com/pdf-annotator), [Word to PDF](https://avepdf.com/word-to-pdf) |
| [BentoPDF](https://www.bentopdf.com/) | Local (claimed) | N/A for local operations | Free, open-source; self-hosting available; verify optional URL/import features separately | P · [Privacy](https://www.bentopdf.com/privacy), [Documentation](https://www.bentopdf.com/docs/getting-started), [Source](https://github.com/alam00000/bentopdf) |
| [CleverPDF](https://www.cleverpdf.com/) | Server | Input and output deleted 30 minutes after processing under its policy; manual deletion available | Online tools described as free | P · [Privacy](https://www.cleverpdf.com/privacy), [FAQ](https://www.cleverpdf.com/help) |
| [CloudConvert](https://cloudconvert.com/) | Server | Security page states files are removed after processing; manual deletion available; check export mode and policy for exact lifetime | Limited free conversions; exact quota not checked | P · [Security](https://cloudconvert.com/security), [Privacy](https://cloudconvert.com/privacy) |
| [Convertio](https://convertio.co/) | Server | Input deleted after conversion; output retained up to 24 hours unless manually deleted sooner | Limited free conversions; exact quota not checked | P · [Privacy](https://convertio.co/privacy/), [Retention FAQ](https://support.convertio.co/hc/en-us/articles/360004419173-File-retention-policy-and-privacy-concerns) |
| [DocFly](https://www.docfly.com/) | Server | Guest files: up to 24 hours on its form-filler page; account storage differs; manual deletion available | Limited free usage; files stored in cloud object storage | P · [Security](https://www.docfly.com/security), [Form filler](https://www.docfly.com/pdf-form-filler) |
| [DoYourPDF](https://www.doyourpdf.com/) | Local (claimed) | N/A for local operations | Free browser tools; most reportedly work offline after engine loading | P · [Official site](https://www.doyourpdf.com/) |
| [FreePDFConvert](https://www.freepdfconvert.com/) | Server | Automatic deletion after 3 hours; manual deletion available | Free trial/limited use, membership for expanded access | P · [Official site and security FAQ](https://www.freepdfconvert.com/) |
| [HiPDF](https://www.hipdf.com/) | Server (documented tools) | Within 60 minutes after processing according to provider support | Free functionality; limits vary | P · [Wondershare support](https://support.wondershare.com/how-tos/hipdf/is-hipdf-safe-to-use.html), [Protect PDF](https://www.hipdf.com/protect-pdf) |
| [iLovePDF](https://www.ilovepdf.com/) | Server (standard online tools) | Within 2 hours; immediate manual deletion offered | Limited free use; specialized workflows may differ | P · [Security](https://www.ilovepdf.com/help/security) |
| [LightPDF](https://lightpdf.com/) | Server (documented workflows) | Temporary retention and periodic deletion stated; precise standard deadline not established here | Free functionality; AI/cloud workflows require separate review | P · [Web documentation](https://lightpdf.com/help-documentation.html), [Privacy](https://lightpdf.com/privacy) |
| [Local PDF](https://www.localpdf.net/) | Local (claimed) | N/A for local operations | Browser toolkit; quotas not independently checked | P · [Privacy](https://www.localpdf.net/privacy) |
| [Online2PDF](https://online2pdf.com/) | Server | Provider states deletion immediately following conversion | Free online conversion subject to limits | P · [Security](https://online2pdf.com/security), [FAQ](https://online2pdf.com/en/faq) |
| [PDF Candy](https://pdfcandy.com/) | Server | Up to 2 hours for normal input/output; optional share links have separate lifetime | Free hourly limits; optional sharing can extend exposure | P · [Pricing](https://pdfcandy.com/pricing.html), [Help](https://static.pdfcandy.com/help.html), [Share-link example](https://static.pdfcandy.com/protect-pdf.html) |
| [PDF24 Tools](https://tools.pdf24.org/en/) | Mixed | Uploaded files normally removed within 1 hour; manual deletion possible | Free; selected compare/analyze operations are local, while OCR/protection/extraction use servers | P · [FAQ](https://tools.pdf24.org/en/faq), [Privacy](https://www.pdf24.org/en/privacy-policy.html), [Compare](https://tools.pdf24.org/en/compare-pdf), [OCR](https://tools.pdf24.org/en/ocr) |
| [PDF2Go](https://www.pdf2go.com/) | Server (conversions) | Section 12: access blocked after 24 hours; physical deletion within 72 hours; separately saved account files differ | Limited free access; policy names EU storage processors | P · [Privacy, section 12](https://www.pdf2go.com/privacy), [Security](https://www.pdf2go.com/security) |
| [pdfcosmos](https://pdfcosmos.com/) | Local (claimed) | N/A for local operations | Free browser toolkit; quotas not independently checked | P · [Official site](https://pdfcosmos.com/) |
| [PDFescape](https://www.pdfescape.com/) | Server storage documented | Recent Files automatically retained for 7 days; physical deletion deadline not established here | Free online editor with restrictions; longer account storage may differ | P · [Saving files](https://support.pdfescape.com/hc/en-us/articles/360030634351-Saving-a-PDF-file) |
| [PDFgear](https://www.pdfgear.com/) | Mixed | Local tool suite: N/A; online compression server mode states deletion immediately after download, abandoned-session deadline unclear | Free tools; verify exact compression mode and AI separately | P · [Local tool suite](https://www.pdfgear.com/secure-pdf-tools/), [Compress](https://www.pdfgear.com/compress-pdf/), [Privacy](https://www.pdfgear.com/privacy/) |
| [PDFMasterIsHere](https://pdfmasterishere.com/) | Mixed: browser-only tools; temporary server processing for other tools | Free: inputs removed after successful processing; results transferred to browser and server job deleted, with a default 5-minute post-job cleanup deadline; failed jobs may retain inputs briefly for retry. Explicit share links: 30 minutes Free / 4 days Pro by default. Pro processing: 24-hour default retention. | Free workspaces retain file contents in the browser, not in ongoing server-side workspace storage; optional sharing and Pro differ | AI-conducted source-code review · [Audit report](PDFMASTERISHERE-AUDIT.md) · [Privacy policy](https://pdfmasterishere.com/privacy) |
| [PDFQuartz](https://pdfquartz.com/) | Local (claimed) | N/A for local operations | Free tools; independent tests pending | P · [About](https://pdfquartz.com/about) |
| [Plume](https://www.plumedocs.com/) | Local (claimed) | N/A for local operations | Core tools described as free, without daily limits | P · [Official site](https://www.plumedocs.com/) |
| [Sejda Web](https://www.sejda.com/) | Server (documented web tools) | 2 hours | Example split tool: 200 pages or 50 MB and 3 tasks per hour; desktop edition is a separate local option | P · [Split PDF](https://www.sejda.com/en/split-pdf) |
| [Smallpdf](https://smallpdf.com/) | Server (standard online workflows) | 1 hour after processing for ordinary tools; saved account files differ | Limited free use; provider describes encryption and account storage separately | P · [Security explanation](https://smallpdf.com/blog/is-smallpdf-safe) |
| [Soda PDF](https://www.sodapdf.com/) | Server (converter) | Within 24 hours for online converter | Free functionality; account/AI workflow retention not assessed | P · [Converter](https://www.sodapdf.com/pdf-tools/pdf-converter/) |
| [Stirling PDF](https://www.stirling.com/) | Hosted / self-hosted | Hosted content follows configured retention; account termination rules differ; private self-hosting keeps file content in the user's environment unless optional external features are enabled | Free self-hosted options; hosted plan limits not verified | P · [Terms](https://www.stirling.com/terms-conditions), [Privacy](https://www.stirling.com/privacy-policy) |
| [TinyWow](https://tinywow.com/) | Server | Uploaded and generated files deleted after 1 hour per provider | Free PDF tools; AI and other functions separate | P · [Your data](https://tinywow.com/your-data), [PDF tools](https://tinywow.com/tools/pdf) |
| [UnboundPDF](https://unboundpdf.com/) | Local (claimed) | N/A for local operations | Free browser tools; provider states there is no document-upload API for its tools | P · [Official site](https://unboundpdf.com/) |
| [Xodo](https://xodo.com/) | Mixed | Approximately 1 hour for tools requiring upload; local tools N/A | Limited free use; merge/split listed local, compression/OCR/AskPDF listed remote | P · [Tool-by-tool privacy matrix](https://xodo.com/tool-privacy) |

## 3. What the evidence tells us

### Local processing versus temporary server processing

Local processing avoids transferring document contents to a remote processing provider when implemented as described. This reduces exposure to server-side access, accidental public links, storage compromise, remote backups and retention mistakes. It does not prevent malicious JavaScript, a compromised software supply chain, browser extensions, shared-device exposure or unsafe output.

For remote processing, deletion immediately after processing, after download or after an interval are different guarantees. A server may handle plaintext before deletion even if the transfer uses TLS. Encryption at rest and role-based access are useful safeguards but cannot establish no-upload behavior.

### Selected examples of published controls

- iLovePDF documents HTTPS transport, automatic deletion and an option for immediate removal; its security page also states its position on document use for AI and third-party sale.
- PDF24 describes encrypted transfers, EU processing infrastructure and temporary retention. Its compare and analyze tool pages explicitly describe local processing, while its OCR and protect pages describe remote processing.
- PDF2Go describes cloud storage recipients and distinguishes conversion-file deletion from database backup retention. Its privacy policy is more precise about access expiry versus physical removal than many tool landing pages.
- DocFly's security documentation identifies Amazon S3 and describes restricted administrative access and manual deletion.
- BentoPDF's public source allows inspection in principle; source availability alone does not establish that the deployed build matches that source.
- Xodo provides an unusually useful per-operation list; check it before selecting a tool.
- [PDFMasterIsHere](https://pdfmasterishere.com/) implements browser-retained Free workspaces, browser-only operations for designated tools, and temporary server processing for other tools. The reviewed source includes input cleanup after successful processing, browser retrieval of results followed by a server deletion request, and a default five-minute post-job fallback expiry. Explicit sharing has separate retention defaults (30 minutes on Free and four days on Pro); ordinary Pro processing defaults to 24 hours. The checked-in deployment configuration includes HTTPS and HSTS. See the [AI-conducted source-code audit](PDFMASTERISHERE-AUDIT.md) for supporting evidence, limitations and unresolved findings; production behavior has not been independently verified.
- For providers not explicitly discussed in this section, transport encryption, encryption at rest, employee access, subprocessors, tracking and AI training practices were not systematically assessed. An omitted control is unknown, not absent.

Sources: [iLovePDF security](https://www.ilovepdf.com/help/security), [PDF24 privacy](https://www.pdf24.org/en/privacy-policy.html), [PDF24 analyze](https://tools.pdf24.org/en/analyze-pdf), [PDF24 protect](https://tools.pdf24.org/en/protect-pdf), [PDF2Go privacy](https://www.pdf2go.com/privacy), [DocFly security](https://www.docfly.com/security), [BentoPDF privacy](https://www.bentopdf.com/privacy), [Xodo tool privacy](https://xodo.com/tool-privacy), [PDFMasterIsHere privacy policy](https://pdfmasterishere.com/privacy), [PDFMasterIsHere source-code audit](PDFMASTERISHERE-AUDIT.md).

## 4. [PDFMasterIsHere](https://pdfmasterishere.com/): scope of the operator's privacy claim

For the separate source-code review, see the [PDFMasterIsHere privacy and file-lifecycle audit](PDFMASTERISHERE-AUDIT.md).

The AI-conducted source-code review of the Free processing and workspace lifecycle confirms that ordinary workspace documents and completed results are kept in the user's browser, including local browser storage for restored workspaces. Free is not a hosted document-storage service. Tools explicitly marked browser-only do not use the server processing endpoint; other tools upload inputs to temporary server job directories for processing.

On successful Free jobs, input and asset directories are removed; the browser retrieves completed results and available previews and requests deletion of the server job. The default fallback cleanup deadline is five minutes after the job ends, with failed-job inputs briefly available for retry. This is a configured expiry target, not a measured physical erasure guarantee. Queueing and processing time precede the handoff window. Explicit share links keep a selected copy on the server by user choice (default 30 minutes on Free, four days on Pro; early revocation is supported). Pro jobs have a separate default 24-hour retention. Account metadata, cloud saves and other optional workflows are distinct.

The relevant distinction is **browser-retained Free workspaces with transient server processing, not ongoing server-side document storage for ordinary Free workspaces**. This must not be interpreted as a universal no-upload or zero-temporary-storage claim. The review was performed against the maintainer's source, not a verified production deployment or independent network audit. The public privacy page could not be retrieved during this follow-up. Actual runtime behavior and configuration remain to be tested. The service receives no preferential classification because its operator maintains this directory.

## 5. Choosing a tool for sensitive documents

| Document type | Lower-exposure approach |
| --- | --- |
| Public brochures, public reports | Standard online processing may be reasonable after checking terms and tool-specific controls. |
| Personal CVs and ordinary correspondence | Minimize uploads and remove unnecessary personal data; prefer local operations where suitable. |
| Passports, immigration records, bank statements, tax returns, medical records | Prefer trusted offline tools or approved local processing; avoid unapproved document uploads. |
| Confidential contracts, source code and corporate documents | Follow organizational data-handling rules; use an approved private deployment or vetted processor with appropriate contractual controls. |
| Documents that must be redacted | Verify permanent removal of underlying text, image content, attachments and metadata, not just visual concealment. |
| Digitally signed PDFs | Check whether editing invalidates signatures and verify the resulting document independently. |

A provider's GDPR statement or ISO certification is not blanket approval for all sensitive documents. Assess the exact workflow, applicable organizational rules, contractual protections and the scope of any certification.

## 6. Reproducible verification protocol (planned, not executed)

1. Create synthetic PDFs containing unique, non-sensitive marker strings, images, metadata and an optional scanned page. Record fixture SHA-256 and size.
2. Use a clean browser profile with extensions disabled. Record date, URL, browser version, account tier, region, consent settings, selected operation and mode.
3. Open DevTools Network before selecting a file. Preserve the log and observe fetch/XHR, WebSocket, beacon, form submissions, workers and third-party requests from selection through download.
4. Distinguish application assets, model downloads, telemetry and document-content traffic. Look for fixture markers, multipart data, binary bodies, chunks, derived text and encoded payloads; a byte-count comparison alone is insufficient.
5. Where permitted, repeat after loading required assets and disabling the network. A successful offline run supports local execution for that operation, but cannot prove no transmission in normal online mode.
6. Test each supported tool individually: merge, split, compression modes, rotate, crop, OCR, PDF-to-Word, Word-to-PDF, image conversion, edit, sign, redact, protect and unlock (with a known password). Separately assess cloud saves, sharing, AI and login modes.
7. For remote workflows, use only one's own synthetic files and supported download/deletion controls to evaluate link availability. Do not attempt to access anyone else's files or bypass controls. Loss of access does not prove physical deletion from disks or backups.
8. Save sanitized network evidence, removing session tokens, cookies, personal identifiers and any document data. Record failures, redirects, rate limits and untested features rather than treating them as passes. Respect provider terms and applicable laws.

### Evidence record template

| Field | Example / required information |
| --- | --- |
| Service / operation | Exact tool URL and mode |
| Date and test environment | ISO timestamp, browser, region, account tier |
| Fixture | Synthetic file identifier, byte count and hash |
| Document transfer | Observed / not observed / inconclusive |
| Destination | Domain and request type, if applicable |
| Offline result | Pass / fail / not tested |
| Published retention | Exact scope, trigger and official source |
| Deletion observation | Own link accessibility only |
| Limitations | Unobserved channels, exceptions and errors |
| Evidence | Sanitized network artifact or reproducible notes |

No traffic captures, vulnerability tests, infrastructure inspection or deletion verification were performed for this version.

## 7. Coverage, limitations and contributions

This initial directory contains **30 services**, including PDFMasterIsHere. It is a broad discovery sample, not a census of every free PDF website or every individual operation. Pricing, policies and implementations can change; the linked competitor sources require individual re-verification. For some services the free quota, subprocessors, security controls or precise physical deletion deadlines are unknown. No universal safety score or allegation of unsafe behavior is assigned.

Additional candidates such as PDFSimpli, Foxit online, PDF Bob and other regional tools should be added when their free access and document-handling evidence can be established. Please submit a correction or new entry with a primary source, date, exact workflow and any reproducible evidence. Use the same criteria for all providers, including the repository owner's service.

**Revision history:** 2026-12-02 — Initial directory and proposed verification methodology; corrected PDFMasterIsHere entry following AI-conducted source-code review.
