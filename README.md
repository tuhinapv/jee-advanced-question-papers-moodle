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
all four rows when assembling a quiz. Q19 row A uses a single-choice list of
complete answer combinations: R and R with T both receive full marks.
These conversions retain unreviewed answer keys and require `bsconditional`
version 0.2.0 or newer. Ordinary four-choice multi-select questions in the
2016–2026 papers have been converted to their paper-specific conditional
scoring where supported. The conversions preserve the extracted answer keys;
they do not verify those keys or special final-key decisions. The
`local_bosonanceqbank` importer version 1.3.10 or newer checks the plugin
version for exact-set questions; native Moodle XML import and older importer
versions do not provide that safeguard.
Every 2015–2026 question is tagged `review:required`; do not import as
grading-ready.

The [official 2015 Paper 1](https://jeeadv.ac.in/past_qps/2015_1.pdf) lists
alternative accepted answers for Physics Q12 and for Physics Q19 row A.
Its matrix questions score each row independently. The
[official 2015 Paper 2](https://jeeadv.ac.in/past_qps/2015_2.pdf) awards
Mathematics Q48's four marks to all candidates. The current XML does not
faithfully implement Q48, including unanswered attempts. It is tagged
`grading:unsupported` and requires quiz-level handling; do not infer its
grading from the existing answer fractions.

The 2016 Paper 1 Chemistry Q28 and Paper 2 Physics Q7 have alternative answer
sets; Paper 1 Chemistry Q30 and Paper 2 Chemistry Q31 contain placeholder
choices rather than a usable key. These four questions are tagged
`grading:unsupported` in both language variants and must not be used for
grading as currently represented.
The 2020 Paper 1 Chemistry Q9 and Q12 and Paper 2 Chemistry Q12 are also
flagged in both language variants because one or both versions contain
placeholder choices.
Across the 2015–2026 XML files, 40 question entries contain a placeholder
answer choice and are tagged `grading:unsupported`. This count includes
language variants; it does not cover every possible extraction defect.

The [official 2017 Paper 1](https://jeeadv.ac.in/past_qps/2017_1.pdf) awards
all candidates marks for Chemistry Q29 and Mathematics Q39; the
[official Paper 2](https://jeeadv.ac.in/past_qps/2017_2.pdf) does so for
Physics Q17 and Mathematics Q44–Q45. Paper 2 Physics Q14 and Chemistry Q29
also have alternative accepted sets. These questions are tagged
`grading:unsupported` in both language variants.