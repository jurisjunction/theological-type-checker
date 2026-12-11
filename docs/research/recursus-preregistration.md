# TTC-RECURSUS(7)

## NAME

**ttc-recursus**: the petition to the author of a decree and the hierarchical
recourse that follows it (cc. 1734-1737), the term a singular decree cannot
shorten (c. 38), the standing of the faithful (the responsum of 1987), and the
conditions for relegating a church (c. 1222 §2); predictions, committed
before encoding

## DESCRIPTION

Read as the rules stand at `0708b60` (TTC-MENDACIUM merged).

- **The frontier.** A case was entered through `check`: a diocesan bishop's
  decree of 23 November 2026 relegating three mission churches of one
  parish to profane but not sordid use, effective six days later, and
  stating that recourse must be made "within five canonical days". The
  facts it used (`decree/3`, `notified/3`, `issuer/2`, `authority/2`,
  `group/1`, `juridic_person/1`, `represents/2`) were all read; both of its
  questions, the faithful's standing and the relegation's lawfulness, came
  back open in all 8 branches. Nothing in the base connects them.
- **What the base has.** c. 1739 (a superior's decision on recourse),
  c. 1353 (recourse against a penal declaration suspends it), c. 54
  (notification), c. 203 (computation of time), and cc. 29-34 (executive
  acts: a general executory decree contrary to law lacks force). It has
  nothing on the petition of c. 1734, the terms of cc. 1735 and 1737, the
  suspension of c. 1736, a singular act contrary to law (c. 38), the
  standing of a group of the faithful, or c. 1222.
- **Why it matters.** A decree that states a term shorter than the law's
  stacks the deck by its time limit. The checker should say, before anyone
  argues the merits, which term runs and from when, who may ask, and which
  of c. 1222 §2's conditions the record shows.
- **A working model.** The case was first run as a separate ASP layer
  beside the base (48 branches over five disputed facts). Its results are
  the predictions below, restated for the base's slots.

The places in the cases are neutral (`church_a`, `village_a`). This file is
committed and stamped before any of it is encoded. SCORING will be appended
below; nothing above it will be edited.

## THE DESIGN

### The petition and the recourse (cc. 1734-1737)

- New slots: `petition(Petition, Decree, Person, Date)`, a written petition
  for revocation or emendation; `stated_term(Decree, Days)`, the term a
  decree states for it; `reply_to_petition(Decree, Date)`, the author's new
  decree on the petition; `hierarchical_recourse(Decree, Person, Date)`.
- The ten days of c. 1734 §2 run from `notified/3` with c. 203 §1: the day
  of notification is not counted, and the term closes at the end of the
  tenth day. Days are counted with `day_after/2` (saeculum). With no
  notification entered, the days run from the decree's date, and a note
  says so (as c. 54 does).
- A petition on or before the last day is timely; after it,
  `info(petition_out_of_time(P))`. The term is peremptory: no rule extends
  it.
- c. 1735 and c. 1737 §2: the fifteen days of the recourse run from the
  reply, or, with no reply entered, from the thirtieth day after the
  petition.
- The useful time of c. 201 §2 (time does not run for one who is unaware
  or unable to act) is not computed: it turns on knowledge, an interior
  fact (rule 3). Every term is counted continuously, the earliest it can
  close.

### A term the decree cannot shorten (c. 38, c. 87 §1)

- A singular administrative act lacks effect insofar as it is contrary to
  a law (c. 38), and the diocesan bishop cannot dispense from procedural
  law (c. 87 §1). A `stated_term/2` other than the law's gives
  `info(stated_term_without_effect(D,S,10))`; the law's term governs.
  Nothing branches: the decree is not a disputed reading.

### Suspension (c. 1734 §1, c. 1736)

- A petition is by law also a request to suspend execution:
  `info(suspension_requested(D))`.
- Suspension by law follows only where recourse suspends by law (c. 1736
  §1; in the base, c. 1353). Elsewhere, ten days after the petition with no
  suspension entered, `info(interim_suspension_from_superior(D))`
  (c. 1736 §2).

### Standing (the responsum of 29 April 1987)

- The Pontifical Commission for the Authentic Interpretation of the Code,
  plenary of 29 April 1987: a group of the faithful lacking juridic
  personality, and even the recognition of c. 299 §3, has no standing
  *qua coetus* to take hierarchical recourse against its diocesan bishop's
  decree; its members have it, singly or jointly, if they truly suffered a
  gravamen, which the judge weighs with due discretion. An authentic
  interpretation in the form of law (c. 16 §2).
- A `group/1` that petitions gives `no_standing_qua_coetus(G)` in every
  branch. A `juridic_person/1` acts through its representative
  (`represents/2`, c. 118), as now.
- A person has a gravamen where a right in the church is shown
  (`holds_right_in(Person, Church)`, documented; donations and labour
  alone do not show one: STSA, Prot. 47832/13 CA, 25 May 2015, n. 7).
- Whether membership of the parish and worship in the church make a
  gravamen is a disputed reading with no authentic interpretation (rule
  2): the strict line (STSA, Prot. 17447/85 CA, 21 November 1987: the
  faithful's interest in a church supports a petition for grace, not a
  recourse) against the line of parish membership (STSA, Prot. 21883/90 CA,
  16 January 1993). New slots: `parishioner_of(Person, Parish)`,
  `worships_at(Person, Church)`. Computed both ways.
- One who acts on others' mandates has their standing, not his own (STSA,
  Prot. 53922/18 CA, 28 October 2022): `acts_for(Agent, Person, Decree)`.

### Relegation (c. 1222 §2)

- New slots: `relegates(Decree, Church)`; `reason_given(Decree, Church,
  Kind)`; `council_heard_on(Decree, Church)`; `rights_holder(Person,
  Church)`; `consented(Person, Decree)`; and two judgments supplied, never
  computed: `grave_cause_shown(Decree, Church)` and
  `harm_to_souls(Decree, Church)`, each enterable as disputed.
- Without the presbyteral council heard on that church: the act is invalid
  (c. 127 §2, 2°): `violation(relegation_without_council(D,C))`.
- A rights-holder who has not consented: invalid (c. 127 §2, 1°):
  `violation(relegation_without_consent(D,C,P))`.
- Reasons are counted church by church: a reason given for another church
  of the same decree is not a reason for this one (STSA, Prot. 47832/13 CA,
  n. 11: reasons not related to the case do not suffice).
- The Instruction of 20 July 2020, n. 51: the lack of clergy, demographic
  decline and the grave financial state of the diocese are ordinarily not
  legitimate causes for reduction. Where every reason given for a church
  is of these kinds and no grave cause is supplied,
  `info(only_ordinarily_insufficient_reasons(D,C))`. "Ordinarily" keeps it
  a note, not a violation.
- `harm_to_souls/2` entered gives `violation(relegation_with_harm(D,C))`.

## PREDICTIONS

### Time (RT)

- **RT1.** Notified 20261123: a petition of 20261203 is timely, and one of
  20261204 gives `petition_out_of_time`. The day of notification is not
  counted.
- **RT2.** The month's turn and the year's: notified 20261125, the last day
  is 20261205; notified 20261227, it is 20270106.
- **RT3.** With `stated_term(d,5)`, `info(stated_term_without_effect(d,5,10))`
  holds, a petition on the eighth day is timely, and nothing branches.
- **RT4.** With no `notified/3` entered, the last day is counted from the
  decree's date and a note says so.
- **RT5.** A reply of 20261215: the recourse's last day is 20261230. No
  reply to a petition of 20261128: the thirtieth day is 20261228, and the
  recourse's last day 20270112.

### Suspension (SU)

- **SU1.** A petition gives `info(suspension_requested(d))`; for a decree of
  relegation, ten days after the petition with no suspension entered,
  `info(interim_suspension_from_superior(d))`. Neither appears for a
  decree declaring a penalty, which c. 1353 suspends by law.

### Standing (SG)

- **SG1.** A `group/1` that petitions: `no_standing_qua_coetus/1` in every
  branch, and no standing for it in any.
- **SG2.** A person with `holds_right_in/2` shown has standing in every
  branch.
- **SG3.** A parishioner who worships at the church, with no right shown:
  standing in exactly the branches of the membership reading.
- **SG4.** One who neither belongs to the parish nor holds a right: no
  standing in any branch. Acting on the mandates of SG3's parishioner, his
  petition stands where theirs does, and his own standing is never derived.
- **SG5.** The case of DESCRIPTION, run again with its petitioners entered:
  standing holds in every branch for a rights-holder, in the branches of
  the membership reading for a resident parishioner, and in none for the
  group.

### Relegation (RL)

- **RL1.** A church relegated without `council_heard_on/2` for it:
  `violation(relegation_without_council(d,c))`. Heard on another church of
  the same decree only: the violation still holds.
- **RL2.** A rights-holder without `consented/2`:
  `violation(relegation_without_consent(d,c,p))`; with it, none.
- **RL3.** A church whose only reasons are of the three kinds of n. 51, no
  grave cause supplied: `info(only_ordinarily_insufficient_reasons(d,c))`.
  With `grave_cause_shown(d,c)` entered, the note does not appear.
- **RL4.** A reason of repair costs given for `church_b` and
  `church_c` of one decree is no reason for `church_a`: RL3's note holds for
  `church_a` alone.
- **RL5.** `grave_cause_shown/2` disputed: the checker branches on it and
  computes nothing about it.

### The suite (SR)

- **SR1.** No expectation of the suite changes. Every scenario's atoms are
  compared, `main` against the branch: only the new parts change. The new
  rules read only the new slots; `recourse/3` and c. 1353 are not touched,
  so the case of 11 July 2026 (a preliminary recourse, cc. 1734 ff.)
  computes as before.
- **SR2.** Each new rule has a test that fails without it. CL1 and PR4 stay
  clean. `ttc-l check` passes, and the norm graph shows no vicious cycle.

## CAVEATS

c. 201 §2 is not computed, so a term the checker closes may still be open
for one who did not know of the decree; the checker gives the earliest
close, which is the safe one.

The 2013 Procedural Guidelines of the Congregation for the Clergy (the
grave cause shown church by church; reasons not sufficient by themselves;
finances of the owner) are not on iuscangreg or vatican.va (rule 4). The
design draws the same points from c. 1222 §2, the Instruction of 2020 and
the Signatura's published decisions.

Whether the faithful who worship in a church without living in the parish
have a gravamen is not encoded (SG4 gives them none).

A blessed cemetery on the land of a relegated church (cc. 1205, 1212, 1240)
is a frontier.

The AAS reference of the responsum of 1987 is to be confirmed at fetch
time.

## SEE ALSO

[ttc-canon(5)](../canon-law-layer.md), [ttc-repairs2(7)](repairs2-preregistration.md)
(c. 54, c. 1353), [ttc-replies(7)](replies-preregistration.md),
[ttc-saeculum(7)](saeculum-preregistration.md) (c. 203)

## SCORING

Appended after the runs.
