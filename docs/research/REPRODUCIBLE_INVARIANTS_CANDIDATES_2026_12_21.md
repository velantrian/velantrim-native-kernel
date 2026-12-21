# 🌱 Reproducible Invariants — research candidates

**[English](./REPRODUCIBLE_INVARIANTS_CANDIDATES_2026_12_21.md) · [Русский](./REPRODUCIBLE_INVARIANTS_CANDIDATES_2026_12_21.ru.md)**

**Status:** `RESEARCH_CANDIDATE · PROVISIONAL · NON_CANONICAL · DOCS_ONLY`
**Date:** `2026-12-21`
**Runtime change:** `NONE`
**Canon promotion:** `NONE`
**A4 law change:** `NONE`

## 1. Purpose and boundary

This note collects substrate-neutral principles that recur across at least 3 independent sources or contexts, or across at least 2 contexts with a stated mechanism and a falsifier. It does not add A4 laws, change the 28 existing A4 laws, authorize runtime work, or promote any candidate into Canon. Implementation mechanisms, personal material and identity canon are excluded; local measurements are cited only as bounded evidence with numbers.

Admission gates used here: neutral formulation; at least 3 independent sources/contexts where possible; at least 2 contexts in every admitted case; explicit boundary; a test that can fail; provenance. Model agreement is recorded as review provenance, not as evidence. Folk or practical material is admitted only with a mechanism or repeated measurement.

## 2. Principles 1-10

### RI-01 — No improvement claim without a baseline and ablation

- **Statement:** An added component earns an improvement claim only against a named baseline and a removal/ablation comparison under the same conditions.
- **Evidence/contexts:** 3 contexts: retrieval with relations 80.6% vs 58.9% without and 98.0% vs 76.3%; model variants scored 60, 70, 72 and 63 of 480; controlled experiments separate treatment from background change.
- **Boundary:** A baseline can be weak or unrepresentative; the comparison proves only the declared scope, not universal value.
- **Falsifier/test:** Pre-register baseline, ablation and metric; if removal does not change the result beyond the declared margin, reject the improvement claim.
- **Provenance:** Operator research reports 2026-12-21; Fisher, The Design of Experiments (1935); controlled-trial practice.
- **Relation to A4:** Supports A4-L24, A4-L27; not a duplicate law.

### RI-02 — Questions drawn from the material do not prove understanding

- **Statement:** Performance on items derived from the same material used for construction or tuning does not by itself prove transfer; a frozen held-out or blind set is required.
- **Evidence/contexts:** 3 contexts: in-material retrieval reached 99.8%, while a blind set reached 541/1,000 = 54.1% at rank 1; clinical blinding and held-out evaluation separate memorization from transfer.
- **Boundary:** A held-out set can still share hidden templates or leakage; independence must be audited, not assumed.
- **Falsifier/test:** Freeze items and hashes before tuning ends; if blind performance falls below the declared gate, reject the transfer claim.
- **Provenance:** Operator research reports 2026-12-21; blinded-trial and held-out evaluation practice.
- **Relation to A4:** Supports A4-L03, A4-L04, A4-L24.

### RI-03 — Gates and criteria are fixed before the run

- **Statement:** Acceptance gates, metrics and stopping rules are declared before results are seen; changing them after inspection creates a new run, not a rescued pass.
- **Evidence/contexts:** 3 contexts: gates of 80% rank-1, 90% rank-3 and 95% honest-empty stopped promotion at 75.6% empty accuracy, later reaching 99.6% after a fix; preregistration and trial protocols use the same discipline.
- **Boundary:** Exploratory work may search freely, but its results remain exploratory until a confirmatory run uses fixed gates.
- **Falsifier/test:** Publish the gate record before execution; any post hoc gate change invalidates the claimed pass for that run.
- **Provenance:** Operator research reports 2026-12-21; preregistration and clinical-protocol practice.
- **Relation to A4:** Supports A4-L25, A4-L27.

### RI-04 — A result is bound to the identity of its inputs and state

- **Statement:** A reported result must name the versions or hashes of data, rules and parameters, and report materially different cache or state conditions separately.
- **Evidence/contexts:** 3 contexts: claimed 78.1%/89.5% results first failed reproduction and 3/3 reviewers found divergent code paths; after hash-bound caching, cold and warm runs matched; laboratory and software provenance use the same binding.
- **Boundary:** A hash identifies bytes or a declared state, not semantic identity or truth.
- **Falsifier/test:** Re-run from the named hashes in cold and warm states; unexplained divergence rejects the reproducibility claim.
- **Provenance:** Operator research reports 2026-12-21; laboratory notebook and reproducible-build practice.
- **Relation to A4:** Supports A4-L08, A4-L12, A4-L27.

### RI-05 — The status of a number is separate from the number

- **Statement:** Every reported quantity carries an evidence status such as reported, checked, reproduced or rejected; the digits alone do not carry that status.
- **Evidence/contexts:** 3 contexts: a test registry prevented 99.8% in-material accuracy from being presented as blind evidence; audit, science and accounting distinguish assertion, verification and posting.
- **Boundary:** Status labels can themselves be inflated; each status needs a named checker and evidence link.
- **Falsifier/test:** Sample reported numbers and trace each to its checker and evidence; untraceable status is downgraded to reported.
- **Provenance:** Operator research reports 2026-12-21; audit and evidence-status practice.
- **Relation to A4:** Supports A4-L03, A4-L05, A4-L25.

### RI-06 — Volume without source and checking scales the defect

- **Statement:** Increasing the amount of unsourced or unchecked material increases exposure to its defect; volume is not warrant.
- **Evidence/contexts:** 3 contexts: a registry reached 504,187 items while a checked sample had source 0/20,000 and 82.4% template text; repeating the same dialogues moved a score 73/480 to 70/480; copied reports remain 1 dependent lineage.
- **Boundary:** Volume helps when items are independent, sourced and sampled for defects; the principle targets unchecked accumulation.
- **Falsifier/test:** Audit a random sample before scaling; if source coverage or defect rate misses the gate, stop scaling and quarantine the batch.
- **Provenance:** Operator research reports 2026-12-21; sampling, audit and evidence-independence practice.
- **Relation to A4:** Supports A4-L04, A4-L08.

### RI-07 — An internal training metric is not external quality

- **Statement:** A metric optimized during construction, including loss or fit, does not by itself establish quality on independent tasks or in live use.
- **Evidence/contexts:** 3 contexts: lower training loss accompanied 63/480 external score versus 72/480 for another variant; proxy measures in organizations and regression to the mean show the same separation.
- **Boundary:** Internal metrics remain useful diagnostics when their correlation with the external target is measured and bounded.
- **Falsifier/test:** Declare the external target test before training; if internal gain does not predict external gain across at least 3 variants, reject it as a quality claim.
- **Provenance:** Operator research reports 2026-12-21; Galton (1886) on regression; proxy-measure practice.
- **Relation to A4:** Supports A4-L24, A4-L27.

### RI-08 — A wrapper or environment is not an improvement until it beats the bare system

- **Statement:** Added surroundings, tools or procedure must be compared with the bare system on the same tasks before benefit is claimed.
- **Evidence/contexts:** 3 contexts: a bare agent environment scored 8/8 versus 5-6/8 with added surroundings on a small set; A/B testing and placebo controls isolate wrapper effects.
- **Boundary:** Small samples cannot settle the claim either way; safety or usability benefits need their own declared metrics.
- **Falsifier/test:** Run the same frozen tasks bare and wrapped; if the wrapped form does not beat the bare form by the declared margin, reject the improvement claim.
- **Provenance:** Operator research reports 2026-12-21; controlled comparison and placebo-control practice.
- **Relation to A4:** Supports A4-L24, A4-L28.

### RI-09 — An entry point is not the answer

- **Statement:** The first located node, alias or starting point of a search must not be returned as the answer when the question asks for a related target.
- **Evidence/contexts:** 3 contexts: in 273/314 ranking losses the entry or alias stood first while the target was rank 2-3; demoting it raised a development score 52.8% to 75.3%; navigation and reference lookup separate starting point from destination.
- **Boundary:** When the question asks about the entry itself, returning it is correct; question intent decides.
- **Falsifier/test:** Build cases where entry and target differ; if the entry still wins above the declared error gate, reject the ranking rule.
- **Provenance:** Operator research reports 2026-12-21; navigation triangulation and reference-lookup practice.
- **Relation to A4:** Supports A4-L20, A4-L24.

### RI-10 — Typed relations are needed where the question requires a path

- **Statement:** When a question asks how items are related, relation type and path must be preserved; mere similarity of text or appearance is insufficient.
- **Evidence/contexts:** 3 contexts: path questions reached 300/300 with typed relations; in a blind set, path questions reached 392/398 in top 3 versus 346/398 by text search alone; genealogy, law and engineering diagrams preserve relation type.
- **Boundary:** For simple lookup or similarity tasks, typed paths may add cost without benefit; need is set by question form.
- **Falsifier/test:** Compare typed-path and similarity-only answers on frozen path questions; if typed paths do not improve by the declared margin, reject the requirement for that scope.
- **Provenance:** Operator research reports 2026-12-21; genealogy, legal and engineering relation practice.
- **Relation to A4:** Supports A4-L20.

## 3. Principles 11-20

### RI-11 — Insufficient context leads to clarification or unknown, not guessing

- **Statement:** When context cannot distinguish materially different answers, the honest outcomes are clarification, unknown or a bounded set of alternatives.
- **Evidence/contexts:** 3 contexts: 2-word exact search scored 52.0-54.0%, 4-word context 81.3%, with 69,597 duplicate short utterances; medicine and law separate insufficient evidence from a negative finding.
- **Boundary:** Low-stakes reversible choices may use a declared default; the default must be visible and correctable.
- **Falsifier/test:** Present ambiguous cases with known alternatives; confident single answers above the declared error gate reject the rule.
- **Provenance:** Operator research reports 2026-12-21; diagnostic and legal evidence practice.
- **Relation to A4:** Supports A4-L06, A4-L07.

### RI-12 — Creator and checker are separated

- **Statement:** The maker of a claim, record or system does not solely certify it; an independent checker first solves or inspects without inheriting the maker's conclusion.
- **Evidence/contexts:** 3 contexts: independent reviewers caught a code-path divergence missed by its authors; 3/3 model reviews stopped unsafe promotion; aviation uses 2 pilots and finance separates duties.
- **Boundary:** Separation fails under collusion or rubber-stamping; independence and competence must be evidenced.
- **Falsifier/test:** Seed known defects; if the checker misses them at the declared rate, reject the checking arrangement.
- **Provenance:** Operator research reports 2026-12-21; segregation-of-duties and aviation practice.
- **Relation to A4:** Supports A4-L09, A4-L25.

### RI-13 — The original is preserved; the checked version is added beside it

- **Statement:** Verification adds a sourced, status-bearing version beside the original; it does not silently replace or erase the original.
- **Evidence/contexts:** 3 contexts: research boards, registries and archives preserve originals beside checked versions; legal errata and version history use the same rule across centuries.
- **Boundary:** Privacy, safety or law may require restricted access or erasure; that exception needs its own authority and record.
- **Falsifier/test:** Audit a sample of checked items; any silent replacement without lineage rejects conformance for that collection.
- **Provenance:** Operator research reports 2026-12-21; archival, legal-errata and version-history practice.
- **Relation to A4:** Supports A4-L16, A4-L17, A4-L18.

### RI-14 — Negative feedback holds a goal; delay and bad sensing break it

- **Statement:** A system that measures deviation and corrects against it can hold a declared goal; positive feedback amplifies deviation toward a limit.
- **Evidence/contexts:** 3 contexts: body temperature regulation, thermostats and autopilots; Wiener (1948) and Cannon (1932) describe the same loop across biology and machines.
- **Boundary:** Delay causes oscillation, and a wrong sensor produces confident movement away from the goal.
- **Falsifier/test:** Perturb the controlled variable and measure return to the declared band; sustained oscillation or drift rejects the loop design.
- **Provenance:** Wiener, Cybernetics (1948); Cannon, The Wisdom of the Body (1932); operator registry 2026-12-21.
- **Relation to A4:** Candidate support for A4-L25; no existing law states the loop.

### RI-15 — Redundancy creates reliability only under independent failure

- **Statement:** Repeated channels, copies or checks improve reliability when their failures are sufficiently independent; a shared source is 1 witness, not many.
- **Evidence/contexts:** 3 contexts: DNA proofreading, error-correcting codes and navigation by independent signs; Hamming (1950) quantified code redundancy.
- **Boundary:** Redundancy costs volume and can faithfully multiply the same error when independence is false.
- **Falsifier/test:** Inject a shared-source error; if all channels repeat it while claiming independence, reject the reliability claim.
- **Provenance:** Hamming (1950); DNA-repair measurement; Polynesian navigation practice; operator registry 2026-12-21.
- **Relation to A4:** Supports A4-L04, A4-L08.

### RI-16 — Modularity with narrow interfaces allows replacement without collapse

- **Statement:** Parts joined by narrow declared interfaces can be repaired or replaced without rewriting the whole; local failure need not cascade.
- **Evidence/contexts:** 3 contexts: cells and organs, interchangeable machine parts and software modules; Simon (1962) described near-decomposable systems across biology and engineering.
- **Boundary:** Excessively fine splitting makes interface cost exceed benefit, and hidden coupling voids the promise.
- **Falsifier/test:** Replace 1 part through its declared interface and run the frozen conformance set; meaning change outside the declared loss rejects the boundary.
- **Provenance:** Simon, The Architecture of Complexity (1962); interchangeable-parts practice; operator registry 2026-12-21.
- **Relation to A4:** Supports A4-L28.

### RI-17 — Prior frequency and evidence strength jointly set warrant

- **Statement:** A conclusion combines how common the case was before inspection with how strongly the new evidence discriminates; rare claims need stronger evidence.
- **Evidence/contexts:** 3 contexts: medical diagnosis, weather forecasting and forensic evaluation; Bayes (1763) gives the update rule and base-rate neglect is measured in diagnosis.
- **Boundary:** A manipulated prior or dependent evidence treated as independent produces false confidence.
- **Falsifier/test:** Score forecasts on frozen cases with declared priors; calibration worse than the declared gate rejects the warrant model.
- **Provenance:** Bayes (1763); diagnostic base-rate studies; operator registry 2026-12-21.
- **Relation to A4:** Supports A4-L05, A4-L22.

### RI-18 — Double entry makes imbalance visible

- **Statement:** Recording where a quantity left and where it arrived makes creation, loss and many errors appear as imbalance rather than silent change.
- **Evidence/contexts:** 3 contexts: merchant accounting described by Pacioli (1494), modern banking audit and physical conservation balances; the rule has 500+ years of continuous use.
- **Boundary:** Collusion or forged entries on both sides can balance while remaining false; external checking remains necessary.
- **Falsifier/test:** Audit a sample of transfers end to end; unexplained imbalance above 0 for the declared scope rejects the ledger claim.
- **Provenance:** Pacioli (1494); banking-audit practice; conservation accounting; operator registry 2026-12-21.
- **Relation to A4:** Supports A4-L08, A4-L25.

### RI-19 — A catalogue is separate from the thing stored

- **Statement:** Description and finding aids live separately from the stored object; search uses the description while preservation follows the object's own requirements.
- **Evidence/contexts:** 3 contexts: library catalogues from antiquity to Dewey (1876), archival finding aids and file-system directories separate name and description from content.
- **Boundary:** A catalogue that is not reconciled with holdings becomes a confident false map.
- **Falsifier/test:** Sample catalogue entries and retrieve the objects; missing or mismatched objects above the declared gate reject catalogue trust.
- **Provenance:** Dewey (1876); archival finding-aid practice; operator registry 2026-12-21.
- **Relation to A4:** Supports A4-L11, A4-L23.

### RI-20 — Order has a maintenance price

- **Statement:** Without work, checking or renewal, stored order degrades through decay, drift and context change; maintenance is a budgeted cost, not an afterthought.
- **Evidence/contexts:** 3 contexts: thermodynamics and heat engines, biological metabolism and bit rot in stored media; Clausius (1865) and Landauer (1961) bound the physical side.
- **Boundary:** Local order can grow by importing work from the surroundings; the principle does not say every local change is decay.
- **Falsifier/test:** Measure defect or drift rate over a declared interval with and without maintenance; no difference rejects the maintenance claim for that scope.
- **Provenance:** Clausius (1865); Landauer (1961); media-decay measurement; operator registry 2026-12-21.
- **Relation to A4:** Candidate support for A4-L13, A4-L28.

## 4. HOLD — not admitted

- Internal representation versus external memory as a universal division of labour: plausible, but no bounded cross-context test yet.
- A relation graph as a predictor of later reasoning quality: useful as an audit stand, not established as a forecast.
- A universal answer/clarify/search/unknown router: shown in bounded retrieval, not established across decision domains.
- Fresh executor plus best artifact beats a long session: external reports exist, local controlled measurement does not.
- Integration never transfers authority as an operating mechanism: the norm is recorded, but a technical stop with acknowledgement is not yet demonstrated.
- Declared loss during substrate transfer: no native cross-substrate prototype measurement yet.
- Scale laws, dose-response, thresholds, buffers, standards and checklists remain a second registry layer until each is bound to a Native Kernel conformance test without duplicating A4.

## 5. Non-claims

```text
RESEARCH CANDIDATE != A4 LAW
REPRODUCED IN NAMED CONTEXTS != TRUE ALWAYS
MODEL AGREEMENT != EVIDENCE
OPERATOR APPROVAL != INDEPENDENT VALIDATION
THIS NOTE != CANON
THIS NOTE != RUNTIME AUTHORIZATION
```

Promotion requires a separate operator decision, deduplication against A4-L01 to A4-L28, primary-source checking for the selected principle, and a conformance test that can fail.
