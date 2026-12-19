# Map: Common Ground architecture for employer work

Label: wayfinder:map

## Destination

**Day one ready** (narrowed 2026-12-18, see Decisions so far). Reached when, on the start date:

1. **(S) Setup.** Peter can stand up the Working Project in whatever employer-approved Claude workspace exists, using the existing Kit and no software built on company time.
2. **(R) Rehearsal.** The existing Kit has been rehearsed in a personal Project on synthetic information (ticket 10), every recurring manual action is listed, and the time each takes is measured.
3. **(F) Facts.** [Questions for the employer](employer-facts.md) exists, each naming the parked ticket its answer unblocks.
4. **(L) Later.** Each parked ticket names the employer facts it waits on.

**After day one:** the full architecture (accepted ADRs covering the record store, ingestion, retrieval, write-back, permission preservation and model portability) is still the long-term destination. Charting resumes once the employer's answers are in, starting from the parked tickets below.

Every ticket states which of S, R, F and L it bears on.

## Notes

- **Scope:** public sector AE responsibilities, including individual quota attainment and practice development.
- **Vocabulary:** use `GLOSSARY.md`. ae-kit's glossary governs this work and takes precedence over the vendored upstream glossary. common-ground stays upstream; a term that proves general goes upstream only by Peter's own manual, employer-free edit to common-ground, followed by a re-pin. Ingestion, retrieval, knowledge synthesis, write-back and permission enforcement are distinct architectural questions; keep them in separate tickets.
- **Cross-cutting requirements:** every decision must preserve source permissions (ticket 09 informs ingestion, retrieval and write-back before they are accepted) and must let an authorized alternative model consume the same knowledge without reconstruction or migration (ticket 11).
- **Evidence labels:** mark every capability claim as verified (primary documentation), observed (seen in use), inferred or unresolved. Never present a sampled or synthetic result as a guarantee or commercial proof.
- **Constraints:** prefer existing capabilities over custom development; minimize maintenance and admin work; don't promote dormant PKC components without demonstrated need; don't assume the employer's CRM, suite, connectors or admin permissions; no software development on company time.
- **Outbound actions:** writing into any external system, Peter's own Drive included, needs Peter's approval at the prompt (anti-goal 4).
- **Documentation:** consolidate related decisions into ADRs; no documentation for its own sake.
- **Prose:** common-ground's rules apply: no em-dashes, no B2B cliches, answer first.
- **Skills:** grilling tickets call `grilling` and `domain-modeling`; research tickets call `research` and fire only with Peter's approval.
- **Sources:** the primary sources are listed in a private handoff kept outside this repo.

## Decisions so far

- **Settled before charting** (in a private handoff kept outside this repo): The employer is an employer, not a client; ae-kit is its own repo with a pinned one-way dependency on common-ground; no employer-owned information in ae-kit; real employer information stays in employer-controlled environments; template renamed `Current-state-template.md`; scope while waiting is rehearsal plus day-one checklist; rehearse in a private personal Project; software limited to harness, quota calculator and leak check; upstream `--repo` option independent; memory off for controlled rehearsals and never authoritative; Active and Cleared independent; four evidence classes never merged; earlier approvals (sync script, harness parameters, ADRs 0001 and 0002); Current state replaced in place is superseded by ticket 06 as its fallback; data arrives through APIs, MCP connectors or dropped .md files; lessons carry across conversations without native memory; comparative experiment with a frozen rubric.
- **Settled while charting** (destination naming, 2026-12-17):
  - Raw evidence is replicated into the record store as Markdown by default, with exceptions; Architecture A's source-system-only default is rejected. The A-versus-alternatives choice is split across tickets 03 to 09.
  - The wiki README's "not raw sources" is read as governing the governed-knowledge layer, not the record store; recorded in the record-store ADR (ticket 04).
  - Raw evidence is an immutable dated snapshot, created only when meaningful source content changes; it keeps source identity, revision metadata, capture date and effective date; retrieval distinguishes currency from authority; immutability yields to retention, deletion and access requirements.
  - Model portability is a design requirement; the second-assistant experiment is deferred.
  - Peter builds from ae-kit and its glossary governs employer work; common-ground stays upstream (decision 2 unchanged), and general terms move upstream only by Peter's manual, employer-free edit (2026-12-18).
- [Verified Claude and connector capabilities for the employer's possible plans](issues/01-verified-capabilities.md): SharePoint/OneDrive has documented full write paths given owner enablement and admin consent; Google Drive writes only files Claude created; Claude can't write classic project knowledge; project memory is off per chat only; five facts unresolved.
- [Raw evidence: provenance, restrictions, snapshots and exceptions](issues/03-raw-evidence.md): one source item per immutable snapshot with eight provenance fields; verbatim source restrictions plus an audience defaulting to peter-only; Pointers for prohibited, impractical or unnecessary replication; CRM as Pointers plus cited-field snapshots; Tombstones on deletion; ADR deferred to 04.
- [Knowledge synthesis: governed record kinds and derivation](issues/06-knowledge-synthesis.md): fact, decision and observation kinds; a PKC subset with no revision and no Rule B; batch approval to Active; evidence cited by id with locators, never quotes; Tombstoned evidence flagged for review; Current state a view, with a stored copy as fallback; ADR folded into 04's.
- **Scope cut** (2026-12-18, Peter): the remaining architecture tickets mostly design for an employer environment Peter hasn't seen, so they are parked until the employer's answers arrive. Day one now needs only the existing Kit, a rehearsal of it, and the [questions for the employer](employer-facts.md). 01, 03 and 06 stand as settled. Their ADR waits for 04.

- **Public repo, one-way into the employer** (2026-12-19, Peter): ae-kit becomes public. Peter brings it onto his employer machine by a pull-only clone or a tagged `git archive` release, with no push credentials on that machine. At the employer he uses the Kit and tunes it (instructions, templates, records) as part of his daily work, without setting aside development time. That tuning stays in the employer's environment, so the the employer copy is expected to drift. A tweak that proves general is remade in the public repo by Peter, on his own time and machine, with no employer detail, which is the same rule as for upstream terms. Changes to the three tools beyond small fixes are done on the public side.

## Parked until employer facts

Status `needs-info`. Each resumes when the facts it names are answered.

| Ticket | Waits on |
|--------|----------|
| [04 Record store](issues/04-record-store.md) | F2, F3, F5 |
| [05 Ingestion](issues/05-ingestion.md) | F3, F7, F8, plus 04 and 09 |
| [07 Retrieval](issues/07-retrieval.md) | F8, plus 09 |
| [08 Write-back](issues/08-write-back.md) | F7, F9, plus 04 and 09 |
| [09 Permission preservation](issues/09-permission-preservation.md) | F3, F10, F11 |
| [11 Model portability](issues/11-model-portability.md) | F4, plus 04 and 07 |

## Not yet specified

- Retrieval once the corpus grows large: selection and ranking beyond the basic read order.
- How the harness and the comparative experiment change once records replace uploaded files.
- The second-assistant portability experiment (the requirement itself is ticket 11).

## Out of scope

- Common-ground's pre-commit hook hardcoding a path to another local repo: belongs in common-ground's own tracker.
- The upstream `--repo` option for check-clean.sh: independently testable, ruled separate before charting.
