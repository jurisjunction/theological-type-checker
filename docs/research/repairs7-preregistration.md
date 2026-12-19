# TTC-REPAIRS7(7)

## NAME

**ttc-repairs7**: a law ceases with its last body; an executive act borrows
its force from a law it executes; teaching read as governance; predictions,
committed before encoding

## DESCRIPTION

Read as the rules stand at `0708b60` (TTC-MENDACIUM merged).

- **A law ceases when any one of its bodies is revoked.** `canon_law.l`
  (cc. 33-34): `law_ceased(L,T) :- enacted_by(B,L), abrogated_at(B,T).` An
  executive act ceases with the law it executes (cc. 33 §2, 34 §3), and the
  law is held to cease when any body it enacted is revoked. The Code of 1983
  enacts several bodies in the base; *Ad tuendam fidem* revokes one
  (`c1371_text_1983`), *Omnium in mentem* another (`c1117_text_1983`),
  *Pascite gregem Dei* a third (`book6_1983`). So any executive act entered
  as executing `code1983` is computed to have ceased with the Code once *Ad
  tuendam fidem* is in force. No case of the base enters such an act; the
  error reaches answers only through a case entered from outside.
- **An executive act is in force with no law to execute.** `exec_in_force/2`
  reads `executive_act/1`, `effective_from/2` and `exec_ceased/2`, never
  `executes/2`. But c. 34 §1 defines an instruction by the law whose
  prescripts it clarifies and whose execution it determines, and binds by it
  only those who see to the execution of laws; c. 31 §1 likewise defines a
  general executory decree by the law it applies. An act laying down
  prescripts for a community where no law stands behind them is not an
  executive act but a general decree (c. 29), which executive power alone
  cannot give (c. 30). The base computes such an act, entered as an
  instruction, as in force, its provisions in force. Redemptionis
  Sacramentum (`rs2004`) is entered with no `executes/2`.
- **The authority layer types governance read as teaching, not its
  converse.** `icon_authority.l`: a governance act's support of a doctrinal
  question raises `violation(governance_read_as_teaching(S,Q))`. A teaching
  act yields truth-claims with a grade of assent; an obligation comes from a
  law, or from a law that attaches one to what is taught (`binds/3`). A
  teaching act read as answering whether an obligation binds raises
  nothing: given a dicastery's instruction of force `truth` alone on such a
  question, the checker settles it as the instruction says.
- **How it was found.** In discussion, 4 December 2026, on the Congregation
  for the Doctrine of the Faith's Instruction *Ad resurgendum cum Christo*
  (15 August 2016, approved in audience, not in specific form). Its nn. 5-7
  forbid keeping ashes at home, dividing and scattering them, and reserve a
  permission to the Ordinary; no canon so provides, and it cites none for
  them (cc. 1176 §3, 1184 and 1205 are cited for nn. 3, 4 and 8). Run on the
  base: entered as an instruction, nn. 5-7 in force; typed by what they do,
  a general decree by executive power, `general_decree_without_power`; n. 8,
  which executes c. 1184, entered as executing the Code, ceased with it; the
  instruction as a teaching act on "may ashes be kept at home?", settled
  "forbidden" with no violation. A candidate for the third repair, run in a
  scratch personal layer, flagged the instruction and nothing else.

This file is committed and stamped before any of it is encoded. SCORING
will be appended below; nothing above it will be edited.

## THE DESIGN

### A law ceases with its last body (CE)

- `law_ceased(L,T)` holds where L enacted at least one body and every body
  it enacted is revoked at T (c. 20): a law whose bodies are partly revoked
  stands in what remains.
- `executes/2` may name a body as well as a law: an act given to execute one
  canon's text ceases when that text is revoked, whatever becomes of the
  rest of its law. `exec_ceased(A,T)` holds by either.
- `executes/2`'s description says so; nothing else changes.

### An executive act borrows its force (EX)

- `exec_in_force(A,T)` requires `executes(A,_)`: an instruction or a general
  executory decree is in force only by a law it executes (cc. 31 §1, 34
  §1). Its provisions follow it (`provision_in_force/2` unchanged).
- `info(executes_no_law(A))` for an executive act with no `executes/2`: the
  encoding lacks the law it executes, or there is none, and an act laying
  down prescripts for a community is then to be typed as a general decree
  (cc. 29-30). It is information, not a violation: the checker cannot tell
  which.
- `rs2004` gains `executes(rs2004,code1983)`: RS 21 states c. 838 §4. With CE,
  the Code does not cease, and RS 21's provision keeps the force it has.

### Teaching read as governance (TG)

- A new slot, `obligation_question/1`: the question asks whether an
  obligation binds (what one must, or may not, do), not what is taught.
- `teaching_act(S)`: a source of force `truth` at tier 3 or above (tiers 0
  to 3) that is not a governance act.
- `violation(teaching_read_as_governance(S,Q))` where a teaching act
  supports an obligation question: the converse of
  `governance_read_as_teaching`. Tier 4 and 5 sources, opinions, are not
  acts that bind, and are not reached; nor is a governance act.

### The case (AS)

- A case part, `ashes`: c. 1176 §3 and c. 1184 (the Code, governance);
  *Ad resurgendum cum Christo*, its nn. 5-7 entered as an instruction with no
  law to execute, n. 8 as executing the Code, and the document as a teaching
  act on the obligation question `q(ashes_at_home)`; the Dicastery's reply of
  9 December 2023 (ex audientia) on a common sacred place and a minimal part
  kept by permission. A switch, `ashes_as_general_decree`, types nn. 5-7 by
  what they do.

## PREDICTIONS

### CE

- **CE1.** In a HYPOTHETICAL part, an instruction executing `code1983`
  (effective 1990) is in force as of 10 October 2026, with no
  `ceased_with_law`. Before the repair, `ceased_with_law(…,code1983)`.
- **CE2.** In the same part, an instruction executing `c1371_text_1983` has
  ceased as of 10 October 2026, and one executing `c1117_text_1983` has
  ceased; the one executing `code1983` has not.
- **CE3.** GN4 (Universae Ecclesiae with Summorum Pontificum), GN5 and LW12
  keep their expectations: each law there enacts one body.

### EX

- **EX1.** In a HYPOTHETICAL part, an instruction with two provisions and no
  `executes/2` is not in force, its provisions not in force, and
  `info(executes_no_law(…))` holds. Before the repair, it and its
  provisions are in force.
- **EX2.** A general executory decree with no `executes/2` likewise.
- **EX3.** LW11, which reads RS 21's provision as a ground of c. 135 §2
  (`narrows_higher_choice(l_res,book_o,rs21)`), and the tests that print RS
  21 (`test_say.py`), keep their expectations once `rs2004` executes
  `code1983`. Without CE they would not: RS 21 would have ceased with the
  Code, and LW11 would lose its RS 21 ground.
- **EX4.** No other executive act of the base lacks `executes/2`: the
  information is raised for none outside the new parts.

### TG

- **TG1.** In a HYPOTHETICAL part, a tier-3 truth source supporting an
  obligation question raises `violation(teaching_read_as_governance(…))` in
  every branch; a governance source and a tier-5 truth source on the same
  question raise none.
- **TG2.** No scenario of the suite changes: no part declares
  `obligation_question/1`.

### AS

- **AS1.** With `ashes` as of 4 December 2026: nn. 5-7 not in force and
  `executes_no_law` for them; n. 8 in force; the Instruction raises
  `teaching_read_as_governance` on `q(ashes_at_home)`.
- **AS2.** With `ashes_as_general_decree`: `general_decree_without_power` for
  nn. 5-7.
- **AS3.** `q(ashes_at_home)` is not settled for "forbidden" by the
  Instruction alone in a branch free of violation: every branch that holds
  "forbidden" on its support holds the violation.

### The suite (SU)

- **SU1.** `pytest -q` passes; no expectation changes except as CE1, EX1,
  EX2, TG1 and AS1-AS3 say, and those only in new parts.
- **SU2.** Each new or changed rule has a test that fails without it; CL1 and
  PR4 stay clean.

## CAVEATS

What a text says the law requires is not checked against what the norms
derive, except for invalid absolutions and marriages (`asserts/3`). So a
chain of texts that each rest on another for a requirement no law states is
not yet seen: a conference's "the reverent disposition that the Church
requires" (1997), confirmed by the Holy See; an instruction that states the
norm universally (2016); a reply that calls the instruction's norm a
regulation that "still retains all its validity" (2023); a conference's
guide that states it as a norm on the instruction's authority (2022). Each
borrows force from another, and the force the chain ends with is more than
any link had: an escalation of privilege through a cycle, by the structure,
not by anyone's design. Entered as rules, such a loop grounds nothing (a
positive loop is unfounded in a stable model); entered as each text's
facts, as a case is usually entered, it grounds the requirement. Checking
each text's claim of a requirement against what the norms derive, and
reporting the texts a claim rests on when no norm derives it, is the next
step, not this one.

Whether an instruction binds the faithful at all, or only those who see to
the execution of laws (c. 34 §1), is not computed: the base has no
addressees. EX types force, not reach.

## SEE ALSO

[ttc-canon(5)](../canon-law-layer.md), [ttc-sources(7)](sources-preregistration.md)
(GN4-GN6), [ttc-liturgy(7)](liturgy-preregistration.md) (LW11, LW12),
[ttc-repairs6(7)](repairs6-preregistration.md)
