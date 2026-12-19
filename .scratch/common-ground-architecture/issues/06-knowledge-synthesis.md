# Knowledge synthesis: governed record kinds and derivation

Type: grilling
Status: resolved
Blocked by: 03
Bears on day one: R, S

## Question

Which governed knowledge record kinds does employer work need (for example observation, lesson, decision), what PKC-subset front matter does each carry, how does a record cite the raw evidence it derives from, and does Current state become a view assembled on request rather than a stored file?

## Answer

Resolved 2026-12-18 by grilling with Peter. Recorded in the consolidated ADR written after Record store (04), retitled "Record store and record formats".

- **Kinds:** `fact` (Peter's approved reading of evidence, employer rules included), `decision`, `observation`. `procedure`, `preference` and `policy` are unused until a trigger: a procedure versioned outside the Kit, a preference the Project instructions can't hold. Actions and commitments live in the CRM and are cited by Pointer; when the Working Project can't read the CRM (the rehearsal included), commitments become `fact` records with `expires_at` as the due date.
- **Change:** a changed claim is a new record with `supersedes`; statements are never edited. Lifecycle changes edit `status` in place and set `approval_ref`; the store's version history keeps the before and after. No `revision`, no hash chain.
- **Authority:** every record enters `proposed`; Peter's batch approval makes it `active`, with `approval_ref` naming the batch. PKC Rule B (`owner_synthesis_run`) is not used.
- **Front matter:** `id` (format from 04), `kind`, `statement` (one sentence), `subject`, `scope`, `evidence`, `status`, `approval_ref`, `recorded_at`, `supersedes`, `audience`; optional `effective_from` (defaults to approval date), `expires_at` (required on commitment facts), `related`, `synthetic: true` (required in rehearsal folders). The body holds reasoning and limits, never the claim. Dropped from PKC: `contract_version`, `canonicalization_version`, `revision`, `owner`, `authority`, `policy_id`, `integrity`. A format-version marker is left to 11.
- **Audience:** defaults to the narrowest audience among the record's evidence; only Peter widens it, naming the audience. What a widening must check belongs to 09.
- **Citation:** `evidence` lists snapshot, Pointer or Tombstone ids, each with an optional `locator` (heading, timestamp, CRM field), never a quote. Records built on go in `related`. Facts must cite raw evidence; what Peter states in session is captured as a snapshot with `source_type: peter-note`, `captured_via: working-project`. A decision or observation resting on Peter's judgment alone may cite `owner-stated`. At least one entry always.
- **Tombstoned evidence:** no automatic status change; retrieval labels the record "evidence deleted". Peter reviews at the next batch: keep, re-cite, retire or delete. When the Tombstone's reason is retention, legal or customer request, records repeating the deleted content are deleted or rewritten in the same batch. A deleted record leaves its own Tombstone.
- **Rejected, retired, expired:** rejected Proposed records are deleted without a Tombstone; retired and superseded records stay; expiry is read at retrieval with no write, and a lapsed commitment appears in Current state as "lapsed: confirm or retire".
- **Lessons:** a Lesson is an Active observation; a Transferable lesson is one cleared beyond `peter-only`, with evidence spanning at least two accounts before team clearance. Lessons.md becomes one observation record per file.
- **Current state:** a view assembled on request in the template's shape. My number from facts, Account changes from CRM Pointers, cited-field snapshots, facts and decisions, Learning from Lessons, This week built fresh and never stored. Fallback, triggered when the Working Project can't read the store in chat: an approved Current state saved to project knowledge and replaced in place. Either way it is a convenience copy, never a record or evidence.
- **Measurements:** prep, correction and upkeep minutes are not governed records; the rehearsal (10) owns them. Conclusions drawn from them may become observations citing the log.

Day one: S (Kit instructions, field list, validator), R (three kinds, commitment fallback, peter-note capture, view assembly timed against the stored file, one deletion scenario), F (employer retention reason categories; connectors in classic Project chats), L (consolidated ADR).
