# jee-advanced-question-papers-moodle

Keep extraction manifests and their batch checkpoints together to preserve
resume and repair data and the recorded manual-correction history. Final
per-paper Moodle XML files are also kept in Git.

## Grading review required

The 2015 onward XML files are not yet verified for Moodle quiz scoring. The
paper-specific Markdown grading profiles are marked unreviewed; they are not
reviewed machine-readable answer keys. In particular, native multi-response
and matching questions do not reproduce all JEE Advanced marking rules.
Do not treat the files as grading-ready without paper-by-paper review and
testing on the intended Moodle site.

For 2015, ordinary multi-select questions now use the `bsconditional`
exact-set mode, and Physics Q12 uses conditional grading for the official
alternative answers. Paper 1 matrix questions Q19, Q20, Q39, Q40, Q59 and Q60
each have four separately graded Moodle questions, one per row. Paper 1
therefore contains 78 Moodle questions representing 60 source questions; add
all four rows when assembling a quiz. Q19 row A accepts either R alone or R
and T together. It requires `bsconditional` version 0.3.0 or newer; other
exact-set questions require version 0.2.0 or newer. These conversions retain
unreviewed answer keys. Ordinary four-choice multi-select questions in the
2016–2026 papers have been converted to their paper-specific conditional
scoring where supported. The conversions preserve the extracted answer keys;
they do not verify those keys or special final-key decisions. The
`local_bosonanceqbank` importer version 1.3.10 or newer checks the plugin
version for exact-set questions; version 1.3.11 or newer is required for
alternative exact sets. Native Moodle XML import and older importer versions
do not provide those safeguards.
Every 2015–2026 question is tagged `review:required`; do not import as
grading-ready.

The [official 2015 Paper 1](https://jeeadv.ac.in/past_qps/2015_1.pdf) lists
alternative accepted answers for Physics Q12 and for Physics Q19 row A.
Its matrix questions score each row independently. The
[official 2015 Paper 2](https://jeeadv.ac.in/past_qps/2015_2.pdf) awards
Mathematics Q48's four marks to all candidates. Q48 uses `bsbonusnum` to
award full marks on a finished attempt even when left blank.

The 2016 Paper 1 Chemistry Q28 and Paper 2 Physics Q7 have alternative answer
sets; Paper 1 Chemistry Q30 and Paper 2 Chemistry Q31 contain placeholder
choices rather than a usable key. These four questions are tagged
`grading:unsupported` in both language variants and must not be used for
grading as currently represented.
The 2020 Paper 1 Chemistry Q9 and Q12 and Paper 2 Chemistry Q12 are also
flagged in both language variants because one or both versions contain
placeholder choices.
Across the 2015–2026 XML files, 36 question entries contain a placeholder
answer choice and are tagged `grading:unsupported`. This count includes
language variants; it does not cover every possible extraction defect.

The [official 2017 Paper 1](https://jeeadv.ac.in/past_qps/2017_1.pdf) awards
all candidates marks for Chemistry Q29 and Mathematics Q39; the
[official Paper 2](https://jeeadv.ac.in/past_qps/2017_2.pdf) does so for
Physics Q17 and Mathematics Q44–Q45. Paper 2 Physics Q14 and Chemistry Q29
also have alternative accepted sets. The five bonus questions use
`bsbonusnum` or `bsbonuschoice`. The artificial fifth choices previously used
to flag the four choice questions have been removed; stored answer fractions
are placeholders and do not indicate correct answers. Physics Q14 and
Chemistry Q29 remain tagged `grading:unsupported` in both languages because
the partial-credit treatment of alternative keys has not been established.

The bonus question types require `bsbonusnum` and/or `bsbonuschoice`, and
`local_bosonanceqbank` 1.3.11 or newer for qbank import. Use deferred feedback
and set each quiz slot mark equal to its positive question default mark.
Bonus marks are applied only to finished attempts: users who never start a
quiz do not automatically receive a grade. Test the plugins, review display,
backup/restore and gradebook on the intended Moodle site before production.