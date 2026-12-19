# Raw evidence: provenance, restrictions, snapshots and exceptions

Type: grilling
Status: resolved
Blocked by: none
Bears on day one: R, S

## Question

What does a unit of raw evidence hold, and when is replication not the answer? Decide the provenance fields (source identity, revision metadata, capture date, effective date), how source restrictions are recorded, the rule for "meaningful change" that triggers a new snapshot, how a preserved original relates to its Markdown representation, and the exceptions where replication is prohibited, impractical or unnecessary (and what stands in for the evidence then).

## Answer

Resolved 2026-12-18 by grilling with Peter. The ADR is written after Record store (04), consolidated as "raw evidence and the record store", with employer-dependent parts as a table of fallbacks.

- **Unit:** one source item per snapshot file (one email thread, transcript, CRM opportunity or document).
- **Provenance front matter:** `id`, `source_type` (crm, email, transcript, document, web, dropped), `source_id`, `source_revision`, `captured_at`, `effective_at` (optional), `captured_via` (connector name or inbox), `supersedes`. Aligned with PKC `evidence.*` names.
- **Restrictions:** `source_restrictions` copies the source's label verbatim; `audience` defaults to `peter-only` and never widens beyond the source. Enforcement belongs to Permission preservation (09).
- **Meaningful change:** a new snapshot needs a changed `source_revision` and content that differs after ignoring whitespace, signatures, quoted-reply tails and source-added timestamps; without a revision, content alone decides. A change to `source_restrictions` always counts. Claude compares against the latest snapshot in session; no stored hashes.
- **Preserved originals:** kept when conversion loses meaning (formulas, tables, signatures, diagrams, slides, scans). The Markdown links the original by relative path and records `conversion_notes`. Retrieval reads the Markdown; the original wins in any dispute.
- **Exceptions:** prohibited, impractical or unnecessary replication gets a **Pointer** (provenance, restrictions, one-line description, no content). Governed records may cite Pointers. When in doubt, point.
- **CRM:** a Pointer per worked opportunity; a snapshot of only the cited fields when a governed record or decision cites them. The store never mirrors the pipeline.
- **Deletion:** remove the snapshot and preserved original; leave a **Tombstone** (`id`, `source_type`, deletion date, reason category, no content, `source_id` omitted if sensitive). Records citing it are flagged; their handling belongs to Knowledge synthesis (06).
- **Dropped files:** `source_type: dropped`, `source_id` is the filename, `captured_via: inbox`. Claude asks one origin-and-audience question per batch; files stay in the inbox, not raw evidence, until answered.
- **Synthetic marker:** rehearsal and experiment files carry `synthetic: true`; the leak check fails any file in rehearsal folders without it.

Left to other tickets: where originals, Pointers and Tombstones live and how files are named (04); who proposes an exception category at capture (05); records whose evidence was tombstoned (06); what audiences mean and how they're enforced (09).

Amended by Knowledge synthesis (06): source_type adds peter-note, for what Peter states in session (captured_via: working-project).
