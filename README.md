# Modal semantics tests for sigma-rs `--modal`

Test questions for the possible-worlds (Kripke) THF translation in sigma-rs
(`crates/core/src/trans/lower_modal.rs`).  Each test turns the translation on
with `(holUseModals true)` and loads `Merge.kif` and `Mid-level-ontology.kif`;
MP02, MP05 and MP06 also load `modal_terms.kif`, which defines the SUMO terms
they use that SUMO lacks (`Spy`, `Perishable`, `Muddy`).

| test | checks | expected |
|---|---|---|
| M01 | Necessity is factive (system T) | yes |
| M02 | Possibility is not truth (diamond of Necessity) | no (control) |
| M03 | knowledge is factive (T) | yes |
| M04 | belief is not factive (D) | no (control) |
| M05 | knowledge distributes over conjunction (axiom K) | yes |
| M06 | obligation implies permission (SUMO axiom + D) | yes |
| M07 | holdsDuring is not true now (K) | no (control) |
| M08 | nested knowledge | yes |
| M09 | knowledge is closed under rules true in every world | yes |
| M10 | belief does not imply knowledge | no (control) |
| M11 | SUMO's tests/TQM10 (Area 51 obligation) | yes |
| M12 | a Likely formula's negation is not Likely (consistency) | yes |
| M13 | a Likely formula is not Unlikely (Unlikely = Likely of the negation) | yes |
| M14 | Likely is not truth | no (control) |
| M15 | Likely does not aggregate: Likely F and Likely G, not Likely (F and G) | no (control) |
| M16 | Likely is monotone: Likely (F and G) implies Likely F | yes |
| M17 | doubting implies not believing (SUMO axiom; doubts is a neighborhood operator) | yes |
| M18 | doubting one false formula and not another is consistent | no (control) |

## Modal paradoxes (MP01-MP09)

Classic puzzles, stated with SUMO's modal vocabulary.  The expected answers
are what the possible-worlds translation should give: a normal modal logic,
rigid constants, constant domains, and axioms that hold in every world.

| test | problem | modalities | expected | result |
|---|---|---|---|---|
| MP01 | Fitch's knowability paradox | alethic, epistemic, propositional quantifier | yes | yes |
| MP02 | Quine's Ortcutt: de dicto belief does not give de re | doxastic, quantifier | no | no |
| MP03 | necessity of identity | alethic, identity | yes | yes |
| MP04 | Frege's puzzle: belief is transparent to identity | doxastic, identity | yes | yes |
| MP05 | Barcan formula | alethic, quantifier | yes (constant domains) | yes |
| MP06 | muddy children, two agents | multi-agent epistemic | yes | yes |
| MP07 | Chisholm's contrary-to-duty paradox | deontic | yes (the paradox) | yes |
| MP08 | Ross's paradox | deontic | yes (the paradox) | yes |
| MP09 | Aqvist's paradox of epistemic obligation | deontic, epistemic | yes (the paradox) | yes |

* MP03 needs the conjecture's modal statements to be read as their boxes.
  Every modal statement carries a guard atom (`s__modalHoldsK`, deviation 9
  in `lower_modal.rs`) besides its box, which keeps SUMO axioms with a modal
  antecedent from applying to everything; a positive occurrence in the
  conjecture now has none, so a necessity that follows from the semantics is
  provable.
* MP04 originally expected opacity (`no`).  With rigid constants an identity
  holds in every world, so asserting a belief about the evening star and
  denying it about the morning star is inconsistent; the test now checks
  that substitution goes through.  The puzzle needs non-rigid terms
  (individual concepts), which the translation does not have.
* MP05 holds because the translation uses one domain for every world; with
  varying domains it would not.
* MP01, MP06 and MP09 restate factivity or axiom K with bare formula
  variables; the translation supplies both, so these are redundant there.
* `Hesperus`/`Phosphorus` became `EveningStar`/`MorningStar`: SUMO's
  `Phosphorus` is the chemical element.

Possible additions: the surprise examination (`holdsDuring` over days plus
`knows`), Diodorus' master argument, Goedel's ontological argument (its
modal collapse), the Good Samaritan, Forrester's gentle murderer, the
miners paradox, and the knower paradox.

`sumo` must be a build with the modal translation (sigma-rs branch
`feat/modal-thf`, or a release that includes it; `sumo test --help` lists
`--modal`).  An older build ignores `(holUseModals true)`, and every test
then times out.

```bash
sumo -q --db modal.lmdb load -f ~/workspace/sumo/Merge.kif -f ~/workspace/sumo/Mid-level-ontology.kif -f modal_terms.kif
sumo -q --db modal.lmdb test --backend subprocess --vampire-portfolio --timeout 60 tests/
```

`results/e2e-2026-12-13.csv` holds the latest run of M01-M18 (Likely and
doubts with neighborhood semantics; all 18 as expected), and
`results/paradoxes-2026-12-13.csv` the run of MP01-MP09; `results/e2e.csv` an earlier one on three Vampire configurations;
`results/consistency.csv` holds a consistency check of each problem with its
conjecture removed (a proof there would mean contradictory axioms).

Only Vampire reads THF, so these tests are not listed in tq-batch's
`sources.conf` (its cvc5 and iProver runners take first-order TPTP).
