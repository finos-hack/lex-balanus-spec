# Rulebook Consolidation Instruction Set — v1 (Refactor Edition)

| | |
|---|---|
| **Status** | Draft 0.1 — for iteration; nothing below is frozen |
| **Owner** | Mike Hsu |
| **Scope of v1** | Distill (①) → Refactor (②a) → Align (③) → Reform support (④). Redesign (②b) is deliberately excluded; see §14 |
| **Posture** | Assistive workbench: AI surfaces, drafts, and cross-checks at scale; named humans make every judgment call, on the record |
| **First intended use** | Internal pilot on the liquidity regime; written to public-grade standards from day one |
| **Companion documents** | `scoping-protocol-v0.2.md` (Phase 0 in full detail) · `statutedistill-prd-v0.2.md` (the underlying engine and transformation calculus) |

---

## 1. In plain English

Every regulated industry lives under a body of rules that no one designed as a whole. Statutes get amended piecemeal. Regulations layer on top of statutes. Agencies add guidance, reporting instructions, examination manuals, FAQs — and enforcement actions imply expectations that appear nowhere in writing. After a few decades the result is what we call a **Legacy Rulebook**: thousands of provisions that each made sense when written but that collectively contain duplications, contradictions, dead references, and requirements scattered across so many documents that no one can find them all. Everyone senses the mess; no one can see it whole.

Think of it as a building assembled over a century by different crews, with no master drawing on file. Before renovating, a sensible owner would first draw the building *as it actually stands* — crooked hallways included. That is step one, **Distill**: AI reads the entire Legacy Rulebook and produces the **Derived Blueprint**, a faithful, higher-level picture of the operating logic actually in force — what the regime is trying to accomplish, who must do what, and how the pieces interact. Faithful means faithful: where the rulebook contradicts itself, the blueprint records the contradiction rather than quietly fixing it. For the first time, the forest is visible, not just the trees.

Step two is where human attention concentrates, and it fixes the *drawing*, not the bricks: **Refactor**. Working from the blueprint's recorded flaws, we clean it up — merge duplicates, give each term a single definition, retire dead rules, resolve contradictions. Cleanup only. This version of the process never changes what the law substantively requires. Every proposed fix is labeled with its effect — restates the law, clarifies an ambiguity, fills a gap, or *changes* the law — and anything in the last category is not acted on: it is set aside on an explicit list for a later, openly policy-focused effort. The output is the **Target Blueprint**: the same regime, stated coherently.

Step three, **Align**, redrafts the operative materials to match the cleaned blueprint. The result is the **Consolidated Rulebook**: every provision connects to a visible purpose in the blueprint, and a complete crosswalk shows where every old provision went — merged, repealed, or retained, each with reasons. Nothing disappears silently. Actual reform — the moment old materials are repealed and new ones take effect — is not a separate shortcut around this process; it happens only *through* it, executed by the authority that owns the rules, with these materials as the working papers.

Two disciplines make the exercise trustworthy. First, the separation between cleanup and policy change is absolute in v1: that separation is what keeps the work legally safe and politically neutral, and it is enforced by rule, not by good intentions. Second, the paper trail: every statement in every blueprint traces to the specific statute, regulation, or guidance document it came from, and every human judgment is recorded with who decided, what they decided, and why. Anyone — a colleague today, the public later — can check the work.

The rest of this document is the recipe: numbered, precise instructions, so that different teams applying it to different regimes produce comparable and auditable results.

---

## 2. How to read this instruction set

- **MUST / MUST NOT** are hard requirements. A phase gate containing a MUST cannot be passed while it is unmet, except by a written waiver from the Program Owner recorded in the **Decision Log**.
- **SHOULD** is the default; deviation is permitted but MUST be logged with a reason.
- **MAY** is discretionary.
- Instructions are numbered `P<phase>.<step>` (e.g., P2.4) and are intended to be executed in order within a phase unless marked parallelizable.
- Named artifacts appear in **bold** at first definition and are indexed in §12.
- **⚖** marks a decision point that only the named human role may take. AI output at a ⚖ point is a *proposal*, never a disposition.
- Each phase specifies: *Purpose · Entry criteria · Inputs · Instructions · Outputs · Exit gate · Decision points.*

---

## 3. Definitions

| Term | Definition |
|---|---|
| **Legacy Rulebook** | The complete in-scope stock of operative materials at the pinned snapshot date: statutes, regulations, reporting instructions, guidance, handbooks/manuals, and (as evidence only) enforcement actions. |
| **Derived Blueprint** | The as-built specification distilled from the Legacy Rulebook: regime objectives, actors, obligations, definitions, and interactions — *including* its recorded inconsistencies. Descriptive, never aspirational. |
| **Target Blueprint** | The Derived Blueprint after refactoring: same substantive content, contradictions resolved, one definition per term, dead rules retired. The reference object all downstream drafting must connect to. |
| **Consolidated Rulebook** | Redrafted operative materials organized by, and traceable to, the Target Blueprint. |
| **Defect** | A typed, cited flaw recorded during distillation (see taxonomy, P2.5). |
| **Effect class** | The label attached to every refactoring move: `codify` (restates what the law already requires) · `clarify` (resolves ambiguity without changing substance) · `fill_gap` (states explicitly what was implied but nowhere stated) · `change` (alters what the law requires). |
| **Redesign Backlog** | The parked list of everything v1 refuses to do: all `change`-class findings, held for a future redesign (v2) effort. |
| **Crosswalk** | The two-way provision-level mapping: every legacy provision → its disposition (subsumed / repealed / retained-with-reasons); every consolidated provision → its sources and its Target Blueprint element. |
| **Scope Contract** | The frozen, versioned statement of what is in and out: purpose, actors × obligations, jurisdictions, snapshot date, evidence policy, boundaries (per `scoping-protocol-v0.2.md`). |
| **Frozen Manifest** | The deterministic, hashed list of every document in the Legacy Rulebook, with per-item status and evidence-role metadata. |
| **Normative flag / disposition** | Per PRD §9: a typed marker (`policy_choice`, `doctrinal_ambiguity`, `institutional_discretion`, …) on any finding requiring human judgment, plus a routing state (`needs_review` → `reviewer_accepted / rejected / modified`) with reviewer, timestamp, and rationale. |
| **Decision Log** | The append-only record of every ⚖ decision, waiver, and scope change across all phases. |

---

## 4. Roles

| Role | Responsibility | Notes |
|---|---|---|
| **Program Owner** | Owns the program; grants waivers; ratifies the Target Blueprint; final ⚖ authority | One named person |
| **Scope Owner** | Owns the Scope Contract and the scope-change queue | May be same person as Program Owner in a pilot |
| **Distillation Lead** | Runs Phases 1–2; accountable for fidelity of the Derived Blueprint | |
| **Policy Reviewer(s)** | Disposition `clarify` and `fill_gap` findings; adjudicate fidelity samples | Domain experts; ≥1 independent of the Distillation Lead |
| **Corpus Steward** | Maintains the domain catalog and manifest post-freeze; runs status monitors | Per `scoping-protocol-v0.2.md` §8 |
| **Authority / Client** | The body with legal power over the instruments; executes Phase 5 | The consolidation team's posture is advisory: it produces the working papers, not the legal acts |

One person MAY hold several roles in a pilot, except: the Policy Reviewer adjudicating a fidelity sample MUST NOT be the person who produced the sampled distillation.

---

## 5. Operating rules (cross-cutting; apply in every phase)

- **OR-1 — Refactor only.** v1 MUST NOT finalize any move whose effect class is `change`. Such findings are recorded in full (operation, evidence, citations) and parked in the **Redesign Backlog**. Effect-class routing is specified at P3.4.
- **OR-2 — Single path to reform.** No consolidated text may be drafted except from the ratified Target Blueprint. The diagram's arrow ④ (Reform) is the *output* of ① + ②a + ③, never an independent workstream. Direct legacy-provision editing is prohibited.
- **OR-3 — Full traceability.** Every blueprint statement, defect, refactoring move, and drafted provision MUST carry citations to documents in the Frozen Manifest, at claim level (per PRD §10) — not merely "a citation exists."
- **OR-4 — Humans decide.** Every finding carrying a normative flag reaches `final` only through a recorded human disposition. No exceptions, including in pilots.
- **OR-5 — Nothing disappears silently.** Every legacy provision must appear in the Crosswalk with exactly one disposition. An unexplained absence is a gate-blocking error.
- **OR-6 — Public-grade by default.** Outputs are internal for now but MUST be produced to a standard that survives later publication without rework: complete citations, logged decisions, reproducible runs stamped with Scope Contract version + manifest hash.
- **OR-7 — Frozen scope.** After manifest freeze, newly discovered materials enter the scope-change queue and take effect only via a new manifest version. They MUST NOT be silently added to a run in progress.

---

## 6. Phase 0 — Scope the regime

**Purpose.** Elect the target regime and freeze what "the whole rulebook" means, so completeness is measurable rather than rhetorical.
**Entry criteria.** A candidate regime (e.g., liquidity) and a Program Owner.
**Inputs.** Domain knowledge; any existing domain catalog.

**Instructions.** Phase 0 executes the scoping turns T0–T8 of `scoping-protocol-v0.2.md`, which governs in full. The load-bearing steps, restated so this document stands alone:

- **P0.1** ⚖ (Program Owner) Elect the regime and the purpose. For v1 the purpose MUST be *consolidation/refactor* — this election drives dead-stock policy, the role of enforcement materials, and the completeness standard.
- **P0.2** Write the one-sentence scope: *"Distill ⟨obligation family⟩ for ⟨actors & activities⟩ under ⟨jurisdictions & authorities⟩ at ⟨snapshot date⟩ to produce ⟨outputs⟩, using ⟨permitted source roles⟩, treating ⟨adjacent regimes⟩ as boundaries."* If it takes two sentences, it is two projects; split now.
- **P0.3** Fix the time-and-status policy: the pinned snapshot date; explicit treatment of proposed, delayed, stayed, vacated, withdrawn, and superseded material.
- **P0.4** Classify anticipated source families into amendability tiers: **mutable core** (what the Authority can amend — the only tier Phase 3–4 operations may target) · **fixed constraints** (e.g., statutes, absent legislation — distilled as invariants) · **coordination layer** · **evidence layer**. A scope whose mutable core is empty is dead on arrival; stop and re-scope.
- **P0.5** Build the actors × obligations matrix; mark each cell core / boundary / excluded.
- **P0.6** Set the legal perimeter (issuers via delegation sweep, jurisdictions, SROs, adjacent regimes) and the closure policy (which citation edges expand scope).
- **P0.7** Set the evidence policy: per source family, its legal role, its evidentiary ceiling (notably: enforcement actions evidence applied expectations but MUST NOT independently establish an operative duty; proposed rules MUST NOT anchor current-law claims), and its disposition.
- **P0.8** Run the adversarial kill tests (protocol Tier 1) on the elected scope before proceeding.

**Outputs.** **Scope Contract** v1.0 (versioned); consumer roster; amendability-tier table; opening entries in the **Decision Log** (scope elections carry `institutional_discretion` flags).
**Exit gate.** Scope Contract approved by Scope Owner ⚖; kill tests passed; every Tier-1 question answered in writing.

---

## 7. Phase 1 — Assemble the Legacy Rulebook

**Purpose.** Turn the Scope Contract into a complete, deduplicated, citable corpus with a frozen manifest.
**Entry criteria.** Phase 0 gate passed.
**Inputs.** Scope Contract; domain catalog (create or extend it if absent).

**Instructions.**

- **P1.1** Census every in-scope source family against its declared completeness class (`census` · `official_index_census` · `curated_set` · `sample`), each with a written acceptance criterion. Record per item: identifier, title, issuer, date, status, URL/locator, family, applicability (actor / activity / effective interval).
- **P1.2** Resolve status: mark superseded, rescinded, expired, stayed, and vacated items per the P0.3 policy. Capture archived copies of anything at risk of deletion at the source.
- **P1.3** Deduplicate: detect exact and near-duplicate instruments; merge with a logged merge report.
- **P1.4** Apply the evidence policy (P0.7) as per-family defaults; log per-item overrides individually.
- **P1.5** Run adversarial completeness checks: **(a)** consumer question banks (~20 canonical questions per declared consumer; each must be answerable from the corpus or produce a scope amendment / explicit boundary); **(b)** an independent second census by a different model, team, or method, diffed against the first — MANDATORY for a domain's first contract. Every diff line is adjudicated ⚖ (Distillation Lead), not averaged.
- **P1.6** Record unresolved gaps in a **Gap Register** with acceptance tests and a named owner.
- **P1.7** Freeze: emit the **Frozen Manifest** with content hash. Stamp all downstream artifacts with Scope Contract version + manifest hash.

**Outputs.** Frozen Manifest; Gap Register; census diff report; catalog updates.
**Exit gate.** Both adversarial checks run and adjudicated; every family meets its acceptance criterion or has a Gap Register entry; manifest hash recorded.

---

## 8. Phase 2 — ① Distill: Legacy Rulebook → Derived Blueprint

**Purpose.** Recover the as-built operating logic at forest level, faithfully — flaws included.
**Entry criteria.** Phase 1 gate passed.
**Inputs.** Frozen Manifest corpus; actors × obligations matrix.

**Instructions.**

- **P2.1** Partition the regime into **obligation families** (e.g., for liquidity: quantitative ratio requirements; internal risk-management requirements; reporting; disclosure; supervisory expectations). The partition is a proposal ratified ⚖ by the Distillation Lead and becomes the blueprint's spine.
- **P2.2** For each family, extract into the canonical schema:
  - *stated objective(s)* — quoted where the sources state them; where only inferable, marked `inferred` with the inference's basis cited;
  - *actors and applicability* — who is covered, with thresholds and effective intervals;
  - *obligations as element tables* — who / must do what / when / at what threshold / with what exceptions / evidenced how;
  - *definitions* — every defined term, every definition of it, and every material undefined term;
  - *interactions* — cross-references, delegation chains, and dependencies between families.
- **P2.3** **Fidelity rule (cardinal).** Where sources conflict, record *both sides verbatim with citations*. The Derived Blueprint MUST NOT resolve, harmonize, or paper over anything. A "clean-looking" Derived Blueprint is a defect in the distillation, not a virtue of the regime.
- **P2.4** Emit claim-level verification records for every extracted statement (claim, source span, quoted vs. paraphrased, authority type, as-of validity, verifier status per PRD §10). `contradicted` or `unverified` above threshold blocks the gate.
- **P2.5** Populate the **Defect Register**. Fixed taxonomy (extend only by logged amendment to this instruction set):

  | Code | Defect type |
  |---|---|
  | D1 | Conflicting requirements (two sources impose incompatible duties) |
  | D2 | Divergent definitions (one term, multiple materially different definitions) |
  | D3 | Duplicate provisions (same duty stated in multiple instruments) |
  | D4 | Undefined material term |
  | D5 | Dead or dangling reference |
  | D6 | Superseded-in-substance but never revoked |
  | D7 | Scattered requirement (one obligation assembled only by reading N instruments) |
  | D8 | Obsolete/archaic provision (references extinct entities, products, technology) |
  | D9 | Gap (obligation implied by structure or enforcement but stated nowhere) |
  | D10 | Applicability inconsistency (scope/threshold mismatch across instruments) |

  Each entry: code, location(s), verbatim excerpts, citations, and *no proposed fix* — fixes belong to Phase 3.
- **P2.6** Fidelity audit: draw a random sample of blueprint statements (sampling rate: **open parameter**, §15) for independent adjudication by Policy Reviewers against the sources. Compute precision/recall on extracted elements; thresholds (**open parameter**) block the gate. Disagreements are logged, not silently corrected.

**Outputs.** **Derived Blueprint** (versioned; structured store is the source of truth, human-readable rendering derived from it); **Defect Register**; verification records; fidelity audit report.
**Exit gate.** Audit thresholds met; zero uncited blueprint statements; every D-entry cited; Distillation Lead attests fidelity ⚖.

---

## 9. Phase 3 — ②a Refactor: Derived Blueprint → Target Blueprint

**Purpose.** Fix the drawing, not the bricks: resolve the Defect Register at blueprint level without changing what the law requires. This is where human attention concentrates.
**Entry criteria.** Phase 2 gate passed.
**Inputs.** Derived Blueprint; Defect Register.

**Instructions.**

- **P3.1** **Operation whitelist (v1).** Every refactoring move MUST be expressed as one of, or a composition of: `MERGE` · `SPLIT` · `REPEAL` · `RELOCATE` · `CANONICALIZE-DEFINITION` · `DEFINE-TERM` · `SUBSTITUTE-TERM` (strictly meaning-preserving) · `FACTOR-EXCEPTION` · `ELEVATE-GENERAL-RULE` · `RESOLVE-CROSS-REFERENCE`. Free-form edits are prohibited: if a needed move cannot be expressed in the whitelist, that is a finding about the calculus — log it and propose an amendment to this instruction set.
- **P3.2** Work the Defect Register in order of blast radius (definitions before obligations before cross-references SHOULD be the default order). For each defect, propose candidate operation(s), each carrying: operands, evidence, citations, and effect class.
- **P3.3** **Effect classification.** Classify each operation by diffing its output against the Derived Blueprint: `codify` / `clarify` / `fill_gap` / `change`. The same operation type can carry different classes in different contexts; classification is per-instance, never per-type.
- **P3.4** **Routing table (the enforcement of OR-1):**

  | Effect class | v1 handling |
  |---|---|
  | `codify` | Eligible to finalize; sampled human review (rate: open parameter) |
  | `clarify` | `needs_review` — Policy Reviewer disposition required per instance ⚖ |
  | `fill_gap` | `needs_review` — finalizable only with a written rationale that no substantive choice is embedded; otherwise park ⚖ |
  | `change` | MUST NOT finalize. Auto-park to Redesign Backlog, fully documented |

- **P3.5** Conflict-resolution rule: where two live sources conflict (D1/D2), newest-wins applies only where supersession is *explicit* in the sources. Otherwise the conflict is not resolvable by refactoring — classify any proposed resolution honestly (usually `change`) and route accordingly.
- **P3.6** Record every disposition in the Decision Log: reviewer, timestamp, accepted / rejected / modified, rationale.
- **P3.7** Run structural invariants on the emerging Target Blueprint: referential integrity (no dangling refs) · definitional uniqueness (one canonical definition per term) · no orphan obligations (every obligation connects to a stated or inferred objective) · applicability consistency. Violations block ratification absent a logged exception.
- **P3.8** ⚖ (Program Owner) Ratify the **Target Blueprint**; version it; freeze.

**Outputs.** **Target Blueprint** (ratified, versioned); **Redesign Backlog**; complete operation log with effect classes and dispositions.
**Exit gate.** Every Defect Register entry is resolved-by-operation or parked — none silently dropped; zero open `needs_review` states; invariants pass; ratification recorded.

---

## 10. Phase 4 — ③ Align: Target Blueprint → Consolidated Rulebook drafts

**Purpose.** Redraft the operative materials so they implement the Target Blueprint, with total provision-level accountability.
**Entry criteria.** Phase 3 gate passed (ratified Target Blueprint).
**Inputs.** Target Blueprint; Frozen Manifest; amendability tiers (P0.4).

**Instructions.**

- **P4.1** Plan the consolidated instrument set: organized by the Target Blueprint's structure (obligation families), not by historical accretion or issuing-agency convenience. Drafting targets only the **mutable core** tier; fixed-constraint materials are implemented as invariants the drafts must satisfy, never as text to rewrite.
- **P4.2** Draft each consolidated instrument. Every provision MUST carry a **blueprint hook** — the Target Blueprint element it implements. A provision with no hook is a deviation (P4.4).
- **P4.3** Build the **Crosswalk** as drafting proceeds, not after: legacy → consolidated (each legacy provision: `subsumed` at ⟨destination⟩ / `repealed` with reason / `retained` with reason — large `retained` buckets SHOULD be challenged as triage avoidance) and consolidated → legacy (each drafted provision: its source provisions and blueprint hook).
- **P4.4** Maintain a **Deviation Register**: any drafted text not derivable from the Target Blueprint, and any blueprint element not implemented in the drafts. Deviations are permitted only with a logged ⚖ disposition; the register ships with the drafts — deviations are *visible by construction*.
- **P4.5** Run drafting invariants: no dangling cross-references; one defined term, one definition, used consistently; every legacy provision appears in the Crosswalk exactly once (OR-5); effect-class audit — a diff of drafts against the Derived Blueprint MUST surface no unlogged `change`-class content (the check that cleanup claims are true).
- **P4.6** Completeness-and-accuracy review: independent reviewers answer one question — *"was anything substantive lost or distorted?"* — using the consumer question banks from P1.5 against the drafts. (This same scoped question becomes the public-consultation template when the work goes public; policy merits are explicitly out of scope for this review.)

**Outputs.** **Consolidated Rulebook drafts**; **Crosswalk**; Deviation Register; review report.
**Exit gate.** Crosswalk complete both directions; Deviation Register fully dispositioned; invariants and effect-class audit pass; review findings resolved or logged.

---

## 11. Phase 5 — ④ Reform: cutover support

**Purpose.** Enable the Authority to retire the Legacy Rulebook and adopt the Consolidated Rulebook — and to keep it clean afterward. The consolidation team's role here is advisory: it produces the working papers; the Authority performs the legal acts.
**Entry criteria.** Phase 4 gate passed; an engaged Authority (or a working-group decision to package for advocacy).
**Inputs.** All Phase 4 outputs; amendability tiers.

**Instructions.**

- **P5.1** Map the legal vehicle per instrument tier: what the Authority can repeal/reissue administratively (guidance, manuals), what requires rulemaking (regulations), what requires legislation (statutes). Flag every item needing counsel's review — this instruction set is not legal advice.
- **P5.2** Propose a tranche plan: early, visible quick wins (repeal of plainly dead stock — D6/D8 items with `codify`-safe repeals) before the main simultaneous issue-and-repeal, to build momentum and trust.
- **P5.3** Assemble the **Cutover Package**: issue-and-repeal schedule; published Crosswalk; Redesign Backlog (published as the honest list of policy questions deliberately not decided here); consultation notice scoped to completeness/accuracy; FAQ.
- **P5.4** Specify the **maintenance regime** (the "no new sludge" rules): amendments are made in place to consolidated instruments, never as standalone circulars; every new instrument states its objective and its blueprint hook; the Target Blueprint is maintained as the living spec, under a named steward, with a periodic review cycle; a single repository with version history.
- **P5.5** Hand over catalog stewardship (P1 assets) with monitors for status changes (rescissions, vacaturs, new issuances) feeding the scope-change queue.

**Outputs.** Cutover Package; maintenance-regime specification; stewardship handover.
**Exit gate.** Package delivered; the Authority's adoption, adaptation, or declination of the maintenance regime recorded in the Decision Log.

---

## 12. Artifact registry

| Artifact | Produced in | Consumed by | Notes |
|---|---|---|---|
| Scope Contract | P0 | all phases | Versioned; changes only via scope-change queue |
| Frozen Manifest (+hash) | P1 | P2–P5 | Stamps every run |
| Gap Register | P1 | P2, P5 | Open items carry acceptance tests |
| Derived Blueprint | P2 | P3; effect-class diffs in P3–P4 | Descriptive; never edited after gate — refactoring produces a *new* object |
| Defect Register | P2 | P3 | Fix-free by rule |
| Verification records | P2–P4 | gates | Claim-level, per PRD §10 |
| Target Blueprint | P3 | P4–P5; future v2 | Ratified + frozen; the living spec post-cutover |
| Redesign Backlog | P3 | future v2 | The seed of the redesign effort |
| Consolidated Rulebook drafts | P4 | P5 | Blueprint hooks mandatory |
| Crosswalk | P4 | P5; public | Two-way; complete |
| Deviation Register | P4 | P5 | Visible by construction |
| Cutover Package | P5 | Authority | Advisory deliverable |
| Decision Log | all | audit | Append-only |

---

## 13. Program metrics

Reported at every gate; the program is auditable or it is nothing:

- instrument and provision counts, before → after; % of stock repealed / subsumed / retained;
- Defect Register: entries found, resolved, parked, by type;
- fidelity: precision/recall from P2.6; citation-integrity rate; zero-tolerance count of unlogged `change`-class content found at P4.5;
- coverage: % of provisions with blueprint hooks (target: 100%); Crosswalk completeness (target: 100%);
- usability: time-to-find on the consumer question banks, Legacy vs. Consolidated;
- process: open `needs_review` age; Decision Log completeness.

---

## 14. What v2 (Redesign, ②b) adds — and why it is excluded here

v2 operates only on a ratified Target Blueprint — never on the raw legacy stock — and begins from the Redesign Backlog. It answers "what are we for?": objectives are elicited from principals rather than distilled from sources, `change`-class operations become permitted under explicit political governance, and consultation widens from accuracy to merits. Excluding it from v1 is deliberate: mixing reform into consolidation is the classic failure mode of rulebook cleanups, and refactor-first is what makes v1 fast, checkable, and safe to run. The clean blueprint is the asset that makes a later redesign tractable.

---

## 15. Open parameters (to set during iteration / at pilot kickoff)

1. P2.6 fidelity sampling rate and precision/recall gate thresholds.
2. P3.4 sampled-review rate for `codify`-class moves.
3. The `fill_gap` finalization standard — current draft allows finalization with written rationale; alternative: park all `fill_gap` alongside `change`.
4. Obligation-family partition granularity for liquidity (P2.1) — set when the pilot scope is elected.
5. Whether the second census (P1.5b) is mandatory for every contract or only a domain's first.
6. Names against roles (§4) for the pilot.
7. Rendering formats: whether blueprints get an Allium view from day one or after the pilot.

