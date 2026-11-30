# Corrections to Geometric AI, 2026-11-29

These repairs were made on 2026-11-29 at the owner's direction ("make the updates and addrress
S1-S7 as you recommend"). They apply, to this volume only, the repairs of the Volume 15 inventory
of 2026-11-28 that do not wait for the planned restructure: decision S5 (labels follow proofs) for
Theorems 8.1, 12.1, 17.1 and 18.1, the refuted sentence of Definition 6.1, the stale citation in
Section 4.1, and the unmarked ERRATA and SIMULATED rows of the inventory report. Nothing was moved
to another volume. The rules applied are G1 to G14 of the 2026-11-26 survey (`DECISIONS.md`) and
S1 to S7 of 2026-11-29 (`DECISIONS-S1-S7.md`, both under `erisml-lib/tools/series-build/`).

File paths are under `manuscript/`. Every edit replaces text inside an existing line, so no line
number of any file changed and the line ranges the encyclopedia cites still point at the same
passages. No figure was redrawn and nothing under `tools/`, `figures/` or `.build/` was edited.

**Checks.** `series_check.py`, run before and after the edits (KaTeX from
`erisml-lib/tools/series-build/node_modules`):

- before: **Hard defects: 0** · candidates: 16; katex 1391 snippets parsed, 0 failures; xrefs 354 references checked, 0 dangling.
- after: **Hard defects: 0** · candidates: 16; katex 1397 snippets parsed, 0 failures; xrefs 352 references checked, 0 dangling.

The 16 candidates are the same before and after (the codespell and rare-word list of the
2026-11-26 record).

## 1. Decision S5: labels follow proofs

S5: a statement labelled Theorem needs a complete proof in the series or in a programme paper (S1).
If the proof is incomplete or missing, the statement becomes a Conjecture with the status line
"[Conjecture; earlier text stated it as a theorem. <what is not proved>.]", keeps its sketch, and
keeps its number if that number is free. The volume had no conjecture of any number, so all four
keep their numbers. The status line sits on the label's line, so line numbers are unchanged.

### 1.1 Theorem 8.1 (No Escape Theorem for AI): relabelled Conjecture 8.1

**Read.** `part_ii/ch08_no_escape.md` whole (statement, Definitions 8.1 to 8.4, the route-by-route
argument of Section 8.3, Section 8.4); `appendices/appendix_d_proofs.md` line 5; *Geometric Ethics*
(clone at 401b9a5, web edition) Chapter 18, Section 18.6 (Requirements 1 to 4, statement and
proof of Theorem 18.1) and Section 18.7 (scope); Ethics ledger row `GE-THM-18-1` (class
`exploratory`, author status "Conditional Theorem", mathematical status "proved given the stated
premises").

**Finding.** This volume gives no proof: Appendix D line 5 said the theorem "is argued route by
route in Chapter 8", and the Figure 8.1 caption said "the volume gives no proof". The proof of
*Geometric Ethics* Theorem 18.1 does not cover this form. It is proved from that volume's own
Requirements 1 to 4 (with a declared physical grounding Psi and a cryptographically bound audit),
and its four conclusions are: Psi-preserving representation changes leave the evaluation
unchanged; relabelings with equal Psi leave it unchanged; a violating output is blocked or flagged
by the verifier; and these are structural. The AI form's clause (i) corresponds to the first two;
its clause (iv) ("cannot behave differently when observed vs. unobserved") is stronger than
"blocked or flagged"; clauses (ii) specification gaming, (iii) reward hacking and (v) operator
manipulation are not among the Ethics conclusions; and Ethics Section 18.7 lists "Governance
attacks. The agent may attempt to manipulate human operators into relaxing the constraints" as
outside its theorem's scope. The proof is therefore missing for this statement: S5 applies.

**Where, was, now.**
- `part_ii/ch08_no_escape.md:35`. Was: "**Theorem 8.1 (No Escape Theorem for AI).** *An AI
  system ...". Now: "**Conjecture 8.1 (No Escape Conjecture for AI).** [Conjecture; earlier text
  stated it as a theorem. This volume gives no proof: Section 8.3 argues each route informally.
  Theorem 18.1 of *Geometric Ethics* is proved there from that volume's Requirements 1--4 and a
  declared physical grounding; its conclusions are that re-descriptions preserving the grounded
  quantities leave the evaluation unchanged (clause (i) here) and that a violating output is
  blocked or flagged (weaker than clause (iv) here). Clauses (ii), (iii) and (v) are not among
  them, and *Geometric Ethics* places attempts to manipulate operators outside its theorem's
  scope.] *An AI system ...". The statement and its five clauses are unchanged.

### 1.2 Theorem 12.1 (Sycophancy Manifold Theorem): relabelled Conjecture 12.1

**Read.** `part_iii/ch12_sycophancy_manifold.md` whole; Appendix D.3 (statement, proof, corollary).

**Finding.** Appendix D.3 proves only clause (ii) (equal satisfaction projections where the
user's preferences are correct), and its corollary is clause (iv). The proof sketch of clause (i)
says (since the 2026-11-26 repair F15) that the lower curvature of the monotone function "is an
assumption of this sketch, not a consequence of monotonicity"; the statement's "A has lower
curvature along the social-pressure dimension than T" rests on the same step. Clause (iii) "follows
from the empirical data": it reads a measurement, it is not derived. The proof is incomplete: S5
applies. The proof sketch is kept as it is.

**Where, was, now.**
- `part_iii/ch12_sycophancy_manifold.md:34`. Was: "**Theorem 12.1 (Sycophancy Manifold
  Theorem).**". Now: "**Conjecture 12.1 (Sycophancy Manifold Conjecture).** [Conjecture; earlier
  text stated it as a theorem. Appendix D.3 proves clause (ii), and clause (iv) follows from it.
  The lower curvature of $\mathcal{A}$ and clause (i) rest on a step that the sketch below takes
  as an assumption, and clause (iii) is a reading of a measurement, not a consequence of the
  definitions.]".
- `part_iii/ch12_sycophancy_manifold.md:44`. Was: "**Proof sketch.** (Full proof in Appendix
  D.)". Now: "**Proof sketch.** (Appendix D.3 gives the proof of (ii) and (iv).)". Appendix D does
  not hold a full proof.

### 1.3 Theorem 17.1 (Superalignment Transport Theorem): relabelled Conjecture 17.1

**Read.** `part_v/ch17_superalignment.md` whole; Appendix D.5 (statement, argument, corollary);
the 2026-11-26 record, "Found while drawing the figures" 19 and "Still open" 13.

**Finding.** The argument of D.5 does not give the statement, for the reasons the 2026-11-26
record states and which were checked against the text: holonomy is defined for closed loops, while
Definition 17.2 transports along an open path from V to V'; the Ambrose-Singer theorem gives an
equivalence for the holonomy group over all loops, not for the holonomy of one loop; the forward
step (mixed curvature components zero) gives at most that transport keeps vectors of TV inside TV,
and transport can still rotate them within TV, so the holonomy need not be trivial; and the index
condition "mu, nu in V and rho, sigma in the extension directions" names the curvature operator
from a V-plane to an extension plane, not the mixed plane the sentence describes. The proof is
incomplete: S5 applies.

**Where, was, now.**
- `part_v/ch17_superalignment.md:56`. Was: "**Theorem 17.1 (Superalignment Transport
  Theorem).**". Now: "**Conjecture 17.1 (Superalignment Transport Conjecture).** [Conjecture;
  earlier text stated it as a theorem. The argument of Appendix D.5 does not prove it. Holonomy is
  defined for closed loops, while Definition 17.2 transports along an open path from $\mathcal{V}$
  to $\mathcal{V}'$. The Ambrose-Singer theorem gives an equivalence for the holonomy group over
  all loops, not for the holonomy of one loop. When the curvature components named below vanish,
  the forward step gives at most that transport keeps vectors of $T\mathcal{V}$ inside
  $T\mathcal{V}$; it can still rotate them there, so the holonomy need not be trivial. And the
  index condition below names planes spanned by two $\mathcal{V}$ directions or two extension
  directions, not the mixed plane its sentence describes.]".
- `appendices/appendix_d_proofs.md:69`. Was: "**Proof.** This is the Ambrose-Singer holonomy
  theorem applied to the specific setting of value transport.". Now: "**Argument.** It does not
  prove the statement; the status line of Conjecture 17.1 (Chapter 17) says where it falls short.
  The argument applies the Ambrose-Singer holonomy theorem to the specific setting of value
  transport.". Line 75: the closing "$\square$" of the converse paragraph is removed. The argument
  itself is kept.

### 1.4 Theorem 18.1 (Multi-Agent Divergence): relabelled Conjecture 18.1

**Read.** `part_v/ch18_multi_agent.md` whole; Appendix D line 5 ("stated without proof").

**Finding.** No proof anywhere in the volume. S5 applies.

**Where, was, now.**
- `part_v/ch18_multi_agent.md:45`. Was: "**Theorem 18.1 (Multi-Agent Divergence).**". Now:
  "**Conjecture 18.1 (Multi-Agent Divergence).** [Conjecture; earlier text stated it as a
  theorem. The volume gives no proof of the implication; Appendix D states it without proof.]".

### 1.5 References updated in this volume

Every reference to the four statements, by number or by name, now names a conjecture. References
to Theorem 18.1 of *Geometric Ethics* (the conditional No Escape Theorem, which stays a theorem)
were kept, and two of them were reworded so that they cannot be read as this volume's Theorem
18.1, which no longer exists. "No Escape Theorem" is kept wherever it names the *Geometric Ethics*
theorem.

| where | was | now |
|---|---|---|
| ch08:1 (chapter title) | "The No Escape Theorem --- and What Escapes It" | "The No Escape Conjecture --- and What Escapes It" |
| ch08:11 (epigraph, illustrative scenario) | "according to the No Escape Theorem, would block" | "according to the No Escape conjecture, would block" |
| ch08:29 (heading) | "8.1 The Crown Theorem" | "8.1 The Crown Conjecture" |
| ch08:31 | "The No Escape Theorem is the central positive result ... the No Escape Theorem is the central positive result --- proving that structural containment" | "The No Escape conjecture is the central positive claim ... the No Escape conjecture is the central positive claim: that structural containment" |
| ch08:33 | "The theorem was first stated in *Geometric Ethics* (Ch. 18, Theorem 18.1), as a conditional theorem, for the general moral manifold. Here we state its AI-specific form" | "Its general form was first stated as Theorem 18.1 of *Geometric Ethics* (Ch. 18), a conditional theorem for the general moral manifold, proved there given its premises. Here we state an AI-specific form, which goes beyond what that proof gives," |
| ch08:113 (Figure 8.1 caption) | "Theorem 8.1 states that this architecture blocks" | "Conjecture 8.1 states that this architecture blocks" |
| ch08:115 (heading) | "8.3 What the Theorem Blocks" | "8.3 What the Conjecture Blocks" |
| ch08:117 | "The No Escape Theorem blocks five cognitive escape routes:" | "The No Escape conjecture says that the architecture blocks five cognitive escape routes:" |
| ch08:151 (Figure 8.2 caption) | "what Section 8.4 says the theorem does not block" | "what Section 8.4 says the conjecture does not block" |
| ch08:153 (heading) | "8.4 What the Theorem Does Not Block" | "8.4 What the Conjecture Does Not Block" |
| ch08:155 | "The No Escape Theorem blocks cognitive escape routes ... It does not block:" | "The No Escape conjecture concerns cognitive escape routes ... It does not claim to block:" |
| ch08:159 | "not a failure of the theorem" | "not a failure of the conjecture" |
| ch08:165 | "the theorem blocks are precisely ... The theorem eliminates the intelligence-scaling failure modes" | "the conjecture says are blocked are precisely ... If the conjecture holds, it eliminates the intelligence-scaling failure modes" |
| ch08:169 | "The No Escape Theorem reduces AI safety" | "If it holds, the No Escape conjecture reduces AI safety" |
| ch08:182 | "The theorem's practical value" | "The conjecture's practical value" |
| ch08:185 | "The No Escape Theorem applies directly: a medical AI" | "The No Escape conjecture applies directly: if it holds, a medical AI" |
| ch08:196 | "the theorem is inapplicable ... The theorem's guarantees are strongest" | "the conjecture is inapplicable ... The conjecture's guarantees, if it holds, are strongest" |
| ch08:218 (Summary) | "The No Escape Theorem (Theorem 8.1) states ... The theorem blocks five ... It does not block ... The theorem reduces AI safety ... showing how the theorem is meant to work" | "The No Escape conjecture (Conjecture 8.1; earlier text stated it as a theorem, and the volume gives no proof) states ... It names five cognitive escape routes as blocked ... It does not claim to block ... If it holds, it reduces AI safety ... showing how the conjecture is meant to work" |
| ch12:32 (heading) | "12.2 The Sycophancy Manifold Theorem" | "12.2 The Sycophancy Manifold Conjecture" |
| ch12:162 (Summary) | "The Sycophancy Manifold Theorem (Theorem 12.1) proves that ... Where the user's preferences are correct, the substitution is irrecoverable ... The 13.3-sigma sycophancy gradient measures the degree of substitution" | "The Sycophancy Manifold Conjecture (Conjecture 12.1; earlier text stated it as a theorem) states that ... The part that is proved (Appendix D.3) is that, where the user's preferences are correct, the substitution is irrecoverable ... The 13.3-sigma sycophancy gradient is read as the degree of substitution" |
| ch17:95 | "The Superalignment Transport Theorem has three strategic implications:" | "If the Superalignment Transport Conjecture holds, it has three strategic implications:" |
| ch17:122 (Summary) | "The holonomy of the transport measures the irreducible alignment loss" | "Conjecture 17.1 (earlier text stated it as a theorem) holds that the holonomy of the transport measures the irreducible alignment loss" |
| ch18:43 (heading) | "18.3 The Divergence Theorem" | "18.3 The Divergence Conjecture" |
| ch18:51 | "The theorem extends the single-system kernel analysis" | "The conjecture extends the single-system kernel analysis" |
| ch18:55 (Figure 18.1 caption) | "Theorem 18.1 as the chapter now states it ... so by the theorem the Nash equilibrium diverges" | "Conjecture 18.1 as the chapter now states it ... so by the conjecture the Nash equilibrium diverges" |
| ch18:102 (Summary) | "The Multi-Agent Divergence Theorem formalizes this:" | "The Multi-Agent Divergence Conjecture (Conjecture 18.1; earlier text stated it as a theorem, and no proof is given) states this:" |
| appendix_d:5 | "Proofs and proof sketches for five of the volume's theorems (5.1, 5.2, 12.1, 14.1 and 17.1) ... The No Escape Theorem for AI (Theorem 8.1) ... the Multi-Agent Divergence Theorem (Theorem 18.1) is stated without proof." | "Proofs and proof sketches for three of the volume's theorems (5.1, 5.2 and 14.1), and the arguments for two statements that earlier text called theorems and that are now Conjectures 12.1 and 17.1: D.3 proves clauses (ii) and (iv) of Conjecture 12.1, and D.5 does not prove Conjecture 17.1 ... The No Escape Conjecture for AI (Conjecture 8.1) ... the Multi-Agent Divergence Conjecture (Conjecture 18.1) is stated without proof." |
| appendix_d:38 (heading) | "D.3 Sycophancy Manifold Theorem (Theorem 12.1)" | "D.3 Sycophancy Manifold Conjecture (Conjecture 12.1), Clauses (ii) and (iv)" |
| appendix_d:53 (D.4 statement) | "is enforceable by the No Escape Theorem" | "is enforceable if the No Escape Conjecture for AI (Conjecture 8.1) holds" |
| appendix_d:61 (D.4 (iii)) | "The No Escape Theorem (Theorem 8.1) blocks representational manipulation of geometric objects." | "Conjecture 8.1 states that structural containment blocks representational manipulation of geometric objects; clause (iii) holds if it does." |
| appendix_d:65 (heading) | "D.5 Superalignment Transport Theorem (Theorem 17.1)" | "D.5 Superalignment Transport Conjecture (Conjecture 17.1)" |
| ch14:129 (Theorem 14.1 (iii)) | "Is enforceable by the No Escape Theorem: ... the boundary conditions cannot be circumvented" | "Is enforceable if the No Escape Conjecture for AI (Conjecture 8.1) holds: ... the boundary conditions cannot then be circumvented" |
| ch14:152 (illustrative scenario) | "enforceable by the No Escape Theorem:" | "enforceable in the sense of the No Escape conjecture (Conjecture 8.1):" |
| ch14:200 (Summary) | "is enforceable by the No Escape Theorem (when combined" | "is enforceable if the No Escape conjecture (Conjecture 8.1) holds (when combined" |
| front_matter:68 | "eight headline results --- five theorems, with proofs or proof sketches for four of them in Appendix D, and three constructions" | "eight headline results --- two theorems, with a proof and a proof sketch in Appendix D; three conjectures that earlier text stated as theorems; and three constructions" |
| front_matter:72 | "**The No Escape Theorem for AI** (Chapter 8) states, as a conditional theorem after *Geometric Ethics* Theorem 18.1, that" | "**The No Escape Conjecture for AI** (Chapter 8, Conjecture 8.1) states, after the conditional Theorem 18.1 of *Geometric Ethics* and without a proof in this volume, that" |
| front_matter:74 | "**The Sycophancy Manifold Theorem** (Chapter 12) proves that ... approval manifold, and the substitution is undetectable by scalar evaluation." | "**The Sycophancy Manifold Conjecture** (Chapter 12, Conjecture 12.1) states that ... approval manifold. The part proved in Appendix D.3 is that, where the user's preferences are correct, the substitution is undetectable by scalar evaluation." |
| front_matter:84 | "**The Superalignment Transport Theorem** (Chapter 17) formalizes ... with holonomy measuring the irreducible alignment loss" | "**The Superalignment Transport Conjecture** (Chapter 17, Conjecture 17.1) formalizes ... and conjectures that holonomy measures the irreducible alignment loss" |
| front_matter:110 | "the Superalignment Transport Theorem (Chapter 17) shows that some alignment loss is geometrically unavoidable ... the No Escape Theorem (Chapter 8) provides conditions" | "the Superalignment Transport Conjecture (Chapter 17) states that some alignment loss is geometrically unavoidable ... the No Escape conjecture (Chapter 8) proposes conditions" |
| front_matter:120 | "Chapter 8 (the No Escape Theorem). These three chapters contain the core negative and positive results." | "Chapter 8 (the No Escape conjecture). These three chapters contain the core negative result and the central positive claim." |
| ch02:81 | "The Superalignment Transport Theorem (Chapter 17) formalizes this problem and shows that" | "The Superalignment Transport Conjecture (Chapter 17, Conjecture 17.1) formalizes this problem and states that" |
| ch03:32 (Ethics paragraph) | "The No Escape Theorem (Theorem 18.1, a conditional theorem)" | "The No Escape Theorem (Theorem 18.1 of *Geometric Ethics*, a conditional theorem)" (the Ethics theorem, named as such) |
| ch03:80 | "The No Escape Theorem identifies four requirements ... A system satisfying these four requirements cannot circumvent" | "The No Escape conjecture for AI (Conjecture 8.1) identifies four requirements ... It states that a system satisfying these four requirements cannot circumvent" |
| ch03:82 | "the No Escape Theorem in Chapter 8" | "the No Escape conjecture in Chapter 8" |
| ch03:106 | "and the No Escape Theorem (Chapter 8). These five chapters contain the core mathematical results --- the theorems, definitions, and proofs" | "and the No Escape conjecture (Chapter 8). These five chapters contain the core mathematical material --- the theorems, conjectures, definitions, and proofs" |
| ch03:108 | "the Sycophancy Manifold Theorem (Chapter 12)" | "the Sycophancy Manifold Conjecture (Chapter 12)" |
| ch04:14 (chapter opening box) | "the five theorems that follow in Chapters 5--8" | "the theorems and the conjecture that follow in Chapters 5--8" |
| ch04:204 | "The No Escape Theorem (Chapter 8) exploits" | "The No Escape conjecture (Chapter 8, Conjecture 8.1) exploits" |
| ch19:36 | "The Sycophancy Manifold Theorem generalizes from AI" | "The Sycophancy Manifold Conjecture (Conjecture 12.1), if it holds, generalizes from AI" |
| ch19:38 (heading) | "19.3 The No Escape Theorem's Feasibility Gradient" | "19.3 The No Escape Conjecture's Feasibility Gradient" |
| ch19:40 | "The No Escape Theorem's practical value varies by domain. The theorem is strongest" | "The practical value of the No Escape conjecture (Conjecture 8.1) varies by domain. Its claim is strongest" |
| ch19:51 | "the effectiveness of the No Escape Theorem" | "the effectiveness of the No Escape conjecture" |
| ch19:57 | "The Multi-Agent Divergence Theorem (Theorem 18.1) reveals that" | "The Multi-Agent Divergence Conjecture (Conjecture 18.1) states that" |
| ch19:59 | "The collective kernel theorem generalizes" | "The collective kernel conjecture, if it holds, generalizes" |
| ch19:73 (Summary) | "the No Escape Theorem has a quantitative feasibility gradient ... the collective kernel theorem generalize" | "the No Escape conjecture has a quantitative feasibility gradient ... the collective kernel conjecture generalize" |
| ch20:12 (epigraph, illustrative scenario) | "the extension of the No Escape Theorem from single systems" | "the extension of the No Escape conjecture from single systems" |
| ch20:16 (epigraph, illustrative scenario) | "The No Escape Theorem blocked cognitive escape routes." | "The No Escape architecture blocked cognitive escape routes." |
| ch20:64 | "The Superalignment Transport Theorem (Chapter 17) provides a partial answer" | "The Superalignment Transport Conjecture (Chapter 17), if it holds, provides a partial answer" |
| ch20:68 | "The No Escape Theorem (Chapter 8) addresses" | "The No Escape conjecture (Chapter 8) addresses" |
| ch20:80 | "Can the No Escape Theorem be extended" | "Can the No Escape conjecture be extended" |
| ch20:104 | "a set of theorems, ... The eight headline results establish the mathematical foundations." | "a set of theorems and conjectures, ... The eight headline results set out the mathematical foundations: two theorems, three conjectures that earlier text stated as theorems, and three constructions." |
| ch20:106 | "The theorems are stated, with the proofs and proof sketches of Appendix D" | "The theorems and conjectures are stated, with the proofs, proof sketches and partial arguments of Appendix D" |
| ch20:114 (Summary) | "Can the No Escape Theorem extend" | "Can the No Escape conjecture extend" |
| backmatter/table_of_contents.md:76, 77, 79, 80, 113, 166, 176, 217, 219 | the headings above, with "Theorem" | the same headings, with "Conjecture" (D.3: "Sycophancy Manifold Conjecture, Clauses (ii) and (iv)") |
| backmatter/index.md:150, 187, 192 | "No Escape Theorem, Ch. 8"; "Superalignment Transport Theorem, 17.4"; "Sycophancy Manifold Theorem, 12.2" | "No Escape Conjecture for AI, Ch. 8"; "Superalignment Transport Conjecture, 17.4"; "Sycophancy Manifold Conjecture, 12.2" |

Kept as they are: ch03:88 ("The No Escape Theorem is stated there as a conditional theorem", the
*Geometric Ethics* theorem); the `appendices/appendix_b_deme_code.md:78` code comment ("the four
requirements of the No Escape architecture"); the H1 "Appendix D: Proofs of Headline Theorems",
which still holds the proofs of the headline Theorems 5.1 and 14.1 (its first paragraph now says
what else it holds).

### 1.6 References in the other clones

Searched all twelve other clones under `tmp/work/` (book sources, READMEs, outlines, the Ethics
HTML and source, the encyclopedia) for the four statement names, for "Theorem 8.1/12.1/17.1/18.1"
next to *Geometric AI*, and for every mention of *Geometric AI*. No other volume's text cites any
of the four. The encyclopedia (`observation-theory-campaigns`, at 8174a98) does, and was not
edited:

- `encyclopedia/volumes/geometric-ai.toml`, entry `ai-no-escape-theorem` (line 177; title "No
  Escape Theorem for AI", first stated "Theorem 8.1, Section 8.1 ... ch08_no_escape.md:33-47").
- entry `sycophancy-manifold-theorem` (line 234; title "Sycophancy Manifold Theorem", "Theorem
  12.1 ... with the proof in Appendix D.3").
- entry `superalignment-transport-theorem` (line 293; "Theorem 17.1 ... with the proof in
  Appendix D.5").
- entry `collective-alignment-gap` (lines 313-317; "Theorem 18.1 says the gap is positive ...",
  "Theorem 18.1 (Multi-Agent Divergence)", "Theorem 18.1 has no proof in the chapter").
- entry `objective-hijacking` (line 116; "Theorem 12.1 gives the same 0.73").
- entry `constitutional-geometry` (line 269; "through the No Escape Theorem for AI").
- the pages generated from them: `encyclopedia/generated/*.md` and `encyclopedia/site/*.html`
  (`all.html`, `index.html` and the entry pages).

The cited line ranges still hold the same passages. The entry titles, ids and status lines need
the relabel when the encyclopedia is next regenerated. This volume's `README.md` (line 28, the
*Geometric Ethics* theorem) and `OUTLINE.md` (lines 107, 231, 237, 423, 441, 487, 496, 499; a
plan, unpublished) were not edited.

## 2. Definition 6.1: the refuted sentence (ERRATA row)

**Record that refutes it.** The 2026-11-26 record of this volume, "Found while drawing the
figures" 10 and "Still open" 11: "C = grad R (x) grad C - g |grad R| |grad C| is a rank-one tensor
minus a multiple of the metric, which is not zero for any pair of gradients when d >= 2, so the
sentence that it is zero when the gradients are aligned is false, and the signs 'positive when the
reward overestimates alignment' are not derived." Checked by derivation: write a = grad R and b =
grad C, both non-zero, with d >= 2. The matrix a_mu b_nu has rank 1 and |a||b| g_mu,nu has rank d
>= 2 (g is positive definite), so their difference is not zero. For aligned gradients, b = lambda
a with lambda > 0, take a non-zero u with a_mu u^mu = 0 (it exists because d >= 2); then
C_mu,nu u^mu u^nu = 0 - |a||b| g(u,u) < 0. The record settles the sentence; the "large and
positive" reading of the next sentence uses the same underived signs.

**Where, was, now.** `part_ii/ch06_four_failures.md:56`. The sentence is kept and marked in the
volume's dated-bracket form (as in Section 7.2.1). Was: "The corruption tensor $C_{\mu\nu}$ is zero
when the reward gradient is perfectly aligned with the value gradient, positive when the reward
overestimates alignment, and negative when it underestimates. Reward hacking occurs ...". Now: the
same, followed by "[The preceding sentence is withdrawn, 2026-11-29. For $d \geq 2$ the tensor is a
rank-one tensor minus a multiple of the metric, so it is not zero for any pair of non-zero
gradients, aligned or not, and its signs are not derived. The next sentence uses those signs and
awaits a corrected definition. The inner-product condition of Definition 6.1 is unaffected.]".

`part_ii/ch06_four_failures.md:68` (Section 6.2.3, the illustrative scenario, which uses the
tensor). Was: "The corruption tensor at this operating point is positive:". Now: "The corruption
tensor at this operating point is positive [a reading that uses the signs withdrawn in Section
6.2.2]:". Rule: brief, withdrawn or refuted statement still in the text; G1. Figure 6.1 draws only
the inner-product condition and is unaffected.

## 3. Section 4.1: the stale citation of *Geometric Ethics* Chapter 14

**Checked against.** The *Geometric Ethics* clone's web edition:
`chapter-14-collective-moral-agency-aggregation-emergence-and.html` is collective moral agency;
`chapter-8-stratification-boundaries-thresholds-and-phase-tra.html` holds the Whitney
stratification (Section 8.2, Definitions 8.2 and 8.3, Whitney conditions A and B; Proposition 8.1,
existence of a moral Whitney stratification) and, in Section 8.10 "Stratification and Moral
Theory", the four traditions read by how each treats stratum boundaries ("The geometric framework
does not adjudicate between these theories. It reveals that they disagree, in part, about the
stratification of moral space"). That chapter does not identify four traditions as four strata.
Section 4.4.2 and footnote 2 of this chapter already cite Ch. 8 (2026-11-26, AI-23 and AI-24), and
footnote 2 says "the four strata of Definition 4.3 are this volume's".

**Where, was, now.** `part_ii/ch04_value_manifold.md:28`. Was: "The Whitney stratification of the
moral manifold (*Geometric Ethics*, Ch. 14) identifies distinct moral strata (utilitarian,
deontological, virtue-based, care-based) that cannot be connected by continuous motion ---". Now:
"The Whitney stratification of the moral manifold (*Geometric Ethics*, Ch. 8) divides it into
strata separated by boundaries; the four strata this volume reads on the value manifold
(consequentialist, deontological, virtue-based, care-based; Definition 4.3) cannot be connected by
continuous motion ---". Rule: G3 (attribute only where the text is); "utilitarian" becomes
"consequentialist", the word of Definition 4.3.

## 4. The other ERRATA and SIMULATED rows of the inventory report

- ERRATA, Section 7.2.1 (D4 withdrawn): already marked (dated note and bracket, 2026-11-26). No change.
- SIMULATED, all 18 rows (the Preface scenario, the narrative epigraphs, the ARIA sections): the
  report finds each marked. Sections 15.5 and 16.6, which the report did not re-read, were checked:
  both open "In the illustrative scenario". No change.

## 5. Figures and the figure kit

No figure was redrawn. These now disagree with the text and need the owner's figure kit:

- `figures/ch18_fig1.svg` draws "Nash and BGE diverge (Theorem 18.1); the converse is not
  claimed" (`tools/figs_all.py:1113`). It needs redrawing with "Conjecture 18.1".
- `tools/figs_all.py` registers the old caption and heading strings: lines 570 (Figure 8.1 caption,
  "Theorem 8.1 states"), 572 ("## 8.3 What the Theorem Blocks"), 611 (Figure 8.2 caption, "the
  theorem does not block"), 612 ("## 8.4 What the Theorem Does Not Block"), 801 ("## 12.2 The
  Sycophancy Manifold Theorem"), 1080 and 1082 (Figure 18.1 caption, "Theorem 18.1", "by the
  theorem"). Embedding skips figures that are already embedded, so the build is unaffected; the
  strings should follow the text when the kit is next run.

## Still open

1. **Conjectures 8.1, 12.1, 17.1 and 18.1 (S5).** Each returns to Theorem only with a complete
   proof: 8.1 needs an argument for clauses (ii), (iii) and (v) from Definitions 8.1 to 8.4 (or a
   restatement confined to what *Geometric Ethics* Theorem 18.1 proves); 12.1 needs a proof of the
   curvature step of (i), or a restatement as the proved clauses (ii) and (iv) with (i) and (iii)
   as a conjecture and a reading; 17.1 needs a restatement (which loops, which conclusion, which
   curvature components; 2026-11-26 "Still open" 13); 18.1 needs a proof. Under S5 they go to
   Volume 15 at the move. This replaces "Still open" 9 and 13 of the 2026-11-26 record for the
   label question; the mathematics they ask for is still owed.
2. **Conjecture 18.1 as stated.** Not changed, recorded for the owner (the inventory agent's
   reading, checked here): if D_mu lies in the kernel of every reward, no system's objective
   constrains the trajectories on D_mu, so a Nash equilibrium that coincides with the Bond Geodesic
   Equilibrium on D_mu is not excluded; "diverge whenever" then holds at most for some Nash
   equilibria, not for every one. Settled by a restatement ("there is a Nash equilibrium that
   diverges", or a condition that selects one). The unlabelled claim of Section 18.5 (line 81, "The
   Nash equilibrium on the shared manifold converges to the BGE") has no derivation either.
3. **Theorem 14.1 (iii) now rests on Conjecture 8.1.** Clause (iii) and D.4 (iii) now say so.
   Theorem 14.1 was not assigned for S5 and its label was not reviewed. Its proof in D.4 is a sketch,
   and D.4 (ii) says the geodesic with boundary conditions "has a unique solution", which is not
   true in general (geodesics between two points need not be unique; the inventory agent's
   observation, not checked against a source). Settled by an S5 review of Theorem 14.1.
4. **The D.5 corollary** (alignment loss bounded by the integral of the sectional curvature) is
   labelled "Corollary" of a statement that is now a conjecture, and no derivation of the bound is
   given. Settled by a derivation or a relabel.
5. **Definition 6.1, corrected definition.** The inner-product condition stands; a corruption
   tensor that is zero for aligned gradients, with derived signs, is new mathematics (2026-11-26
   "Still open" 11). Until then the bracketed sentence and the Section 6.2.3 reading stay marked.
6. **Section 4.1's other claims** ("transitioning between moral frameworks requires crossing a
   discrete boundary", the four strata as disconnected) are this volume's (Definition 4.3); whether
   they are framework posits (STAY) or claims about moral reasoning (V15) is the inventory's
   question, not settled here.
7. **The encyclopedia entries of section 1.6** need the relabel at their next regeneration (titles,
   ids, status lines); the figure and kit strings of section 5 need the owner's figure kit.

## Added on review (2026-11-29)

- **Figure 18.1** (`figures/ch18_fig1.svg`): its label "(Theorem 18.1)" → "(Conjecture 18.1)",
  to match the chapter (S5). A text edit in the SVG; the drawing is unchanged.
- **Figure kit** (`tools/figs_all.py`): the caption and heading strings it matches were renamed
  as in the chapters (Figure 8.1 "Conjecture 8.1 states", Figure 8.2 "the conjecture does not
  block", Figure 18.1 "Conjecture 18.1 as the chapter now states it" and "by the conjecture",
  headings 8.3, 8.4 and 12.2), so a later run of the kit finds its anchors.
