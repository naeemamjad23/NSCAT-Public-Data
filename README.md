# NSCAT Paper 2: replication data

Data behind the figures of "Improving LLM Firewall Configuration Audits: Control Re-Ranking, STIG Mapping, Audit
Pipeline, Privacy and Free-Text Isolation, Measured Against an Expert Defect Census" (submitted to *Computer
Networks*). It follows NSCAT's earlier study in the same journal (Computer Networks 292 (2027) 112922,
doi:10.1016/j.comnet.2026.112922).

## Contents

| File | What it holds | Paper |
|---|---|---|
| `census/final-census.csv` | The 250 census defects: configuration, lines, type, severity and how each was settled | Section 3.2, Table 3 |
| `census/adjudication-items.csv`, `adjudication-outcomes.csv` | The 102 differences between the two annotators and how each was resolved | Section 3.2 |
| `census/completeness-links.csv` | The engineer's 103 problems and the 12 seeded weaknesses, each linked to census defects by both annotators | Section 3.2 |
| `audits/audits.csv` | Every audit of the first campaign (175), the C7 output-limit check (13), IC1 (84), IC2 (63) and the isolation check (21): model, arm, configuration, status, number of findings and whether it was included; where a reported figure uses them, also its compliance score, stop at the output limit, output tokens and model time | Sections 3.4, 3.6, 4.3, 4.4, 4.6, 4.7, 4.9 |
| `findings/*.csv` | The findings of those audits and of the rule-based tool: cited lines, how each was located, check results and whether an arm's filter removed it; for the improvement campaigns, also which step removed it | Sections 3.4 to 3.6, 4.3 to 4.9, Table 12 |
| `verdicts/census-matching-*.csv` | Each finding matched to census defects by the two annotators, and the engineer's category for a finding matched to none | Sections 3.5, 4.3 to 4.9 |
| `verdicts/control-mapping-*.csv` | The NIST SP 800-53 mapping verdicts: the 241 re-judged findings, the comparison arms, and the 300 new findings | Section 4.1 |
| `verdicts/stig-*.csv` | The STIG rule chosen by ST0, ST1 and ST2 for each census defect and finding, and the annotators' verdicts | Section 4.2 |
| `prompts/` | The prompts sent to the models: audit, improvement switches and free-text isolation, control mapping and STIG mapping | Sections 3.1, 3.6 |
| `LICENSE`, `MANIFEST.sha256` | Licence, and the SHA-256 of every file | |

## Reading the files

- **Judges.** `census1` and `census2` are Annotator 1 and Annotator 2; `engineer` is the independent engineer.
  `annotator1` and `annotator2` are the same two people in the earlier study.
- **Configurations.** C1 to C7 as in Table 3; line numbers refer to those files.
- **Arms.** S0, S3, ON, OFF, ON+P, ON+I, T1 and ST0 to ST2 as defined in Table 2. `production` is NSCAT's control mapping
  before this study. In the first campaign, `RQ4-Pseudonymiser` and `RQ4-Netconan` are the two masking arms (RQ4).
- **Isolation check.** The three local models audited C1 to C7 once each with free-text isolation (ON+I), paired
  with their IC2 audits in ON. `census-matching-isolation-check.csv` holds the kept findings, judged as IC2's were.
- **Findings.** A finding is identified by `finding_id` (its audit and number; `TOOL-` and the check for the rule-based tool) or, in the mapping files, by
  `finding_sha` (a hash of its text). The records give the lines a finding cites and its check results, not its text.
- **Audits.** `run` numbers the repeat audits of RQ3. A failed audit has no `audit_id` and no findings.
  `included` applies the inclusion rule of Section 3.4. `score` is NSCAT's compliance score (first campaign,
  IC1 and IC2; blank where an incomplete audit has none). `unreadable_section` is 1 if any section was at extraction
  tier 0, and `stopped_at_limit` is 1 if the answer for any section stopped at the output limit. `model_calls` and
  `output_tokens` count every call made for a section; the correlation call that closes each audit is not in them.
  `model_seconds` is the time NSCAT waited for the model, that call included (first campaign, C7 check and IC2).
- **Steps of the improved pipeline (ON and ON+P).** `evidence_status` and `fact_status` are the results of the two
  checks, and `s3_filter_would_remove` is 1 if the first campaign's S3 filter would have removed the finding. In IC2,
  `origin` says whether a finding came from the model's first
  answer or from *second look*; it was not recorded for findings that a later step withdrew. `removed_by` names the
  filter that removed a finding. Claude Haiku 4.5's audits in IC1 stored only the number of findings its finding check
  withdrew, so those findings are not listed. Table 12 undoes one step at a time: it drops the kept findings of *second look*, or puts
  back the findings one filter removed.
- **Census matching.** `census1_links` and `census2_links` list the census defects each annotator linked, separated
  by semicolons; `census2_links` is filled for the second annotator's stratified sample (`in_sample`). `engineer` is
  the engineer's category for a finding linked to no defect: addition, false positive or non-specific.
  `census-matching-s3-removed.csv` holds the 246 findings that the S3 filter removed, 240 in the first campaign and 6
  in the C7 check, which both annotators judged.
- **STIG mapping.** ST2 is `stig-st1-*` for C1, C2, C4, C5 and C7 and `stig-st2-c3-c6-*` for C3 and C6, where the
  four added requirements guides apply. Verdict files hold the items each mapping needed judged.

## Recomputing the figures

The census-based, score, cost and mapping results can be recomputed from these files with the methods of Section 3 of
the paper: precision, recall and F1 counted per audit and summed, cluster bootstraps with 2,000 resamples (a fixed
seed), and the tests named there.

## Not included

- **The configuration files.** C1 to C6 are stored configurations of laboratory firewalls and C7 was prepared for this
  study; they contain addresses, names and credentials.
- **Free text that quotes the configurations**: defect descriptions, adjudication reasons, the text of findings and the
  engineer's list of problems.
- **The prompt-injection audits, the input-guard and masking-fix audits, the audits of the new wordings, the revised
  guard and isolation on the injection copies, and the prompt leak scans** (599 of the paper's 955 audits), whose results
  the paper reports in Sections 4.8 and 4.7. The 356 audits in `audits/audits.csv` are those behind the census-based
  figures.
- **Records behind a few other figures**: the seeded-weakness detection by text mention (Sections 4.4 and 4.5), the NIST
  controls compared between masked and unmasked audits and the masking time (Section 4.7), and the reasoning tokens of
  single audits (Section 4.9). The mapping results on the earlier study's 300 findings also need that study's verdicts,
  which accompany it.
- **The analysis plan and its amendments** (listed in Table 6 of the paper), the run orders and the analysis scripts.
- **The tuning configurations and tuning runs**, which chose settings and are not results.

These are available from the corresponding author on reasonable request for academic verification, as the paper's
Data availability statement sets out.

## Versions

- **v1.0**: first release.
- **v1.1**: adds the isolation check, 21 audits of C1 to C7 in ON+I with their findings and census matching.
- **v1.2**: adds the prompt line that free-text isolation sends, and corrects the paper sections named above.
- **v1.3**: adds, for IC2, the step that added or removed each finding and the calls, output tokens and model time of
  each audit, and corrects the paper's title and one table number above.
- **v1.4**: adds each audit's compliance score, unreadable-section and output-limit flags, the output tokens and model
  time of the first campaign and the C7 check, and the check results and removing filter of the improvement campaigns'
  findings; states which figures need records not included.
- **v1.5**: corrects the description of the call counts and of the output-limit flag above; no data file changed.

## Licence

The data are released under CC BY 4.0 and the prompts under the MIT License; see `LICENSE`. Please cite the paper
when using this material.
