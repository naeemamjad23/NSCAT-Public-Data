# Prompts of the improvement switches

Each function below builds the text sent for one improvement switch (self-verification, the Medium-severity check, the re-quote request, the second look and the checklist pass) or, last, the line that free-text isolation (ON+I) adds. The code is reproduced without its comments.

## verify_prompt

```python
def verify_prompt(findings: List[Dict], section_name: str) -> str:
    rows = []
    for i, f in enumerate(findings, 1):
        g = lambda *ks: next((str(f.get(k)) for k in ks if f.get(k) not in (None, '')), '')[:VERIFY_FIELD_CHARS]
        rows.append(f'[{i}] Rule: {g('Rule', 'rule')}\n    Severity: {g('Severity', 'severity')}\n    Issue: {g('Issue', 'issue')}\n    Quoted configuration: {g('Evidence', 'evidence', 'Context', 'context')}')
    return 'You are reviewing findings from a firewall configuration security audit (section: ' + section_name + ').\nFor each finding, decide whether it reports an actual security weakness that the quoted configuration shows (a risky, missing or insecure setting). Answer "no" when the finding only restates or describes a setting without a weakness, when the setting is secure, or when the quoted configuration does not show the problem described. Also answer "no" when the finding describes what a setting does without showing why it is insecure, when it is a general best-practice note with no weakness in the quoted lines, or when it reports a feature as absent that would not normally be configured in that place.\nAnswer only with JSON: {"verdicts": [{"n": 1, "defect": "yes"}, {"n": 2, "defect": "no"}]}, one entry per finding.\n\nFindings:\n' + '\n'.join(rows)
```

## medium_check_prompt

```python
def medium_check_prompt(findings: List[Dict], section_name: str) -> str:
    rows = []
    for i, f in enumerate(findings, 1):
        g = lambda *ks: next((str(f.get(k)) for k in ks if f.get(k) not in (None, '')), '')[:VERIFY_FIELD_CHARS]
        rows.append(f'[{i}] Rule: {g('Rule', 'rule')}\n    Issue: {g('Issue', 'issue')}\n    Quoted configuration: {g('Evidence', 'evidence', 'Context', 'context')}')
    return 'A security reviewer is deciding which items from a firewall configuration audit (section: ' + section_name + ') belong in the final report. An item belongs only if the quoted configuration lines themselves contain a setting that a security review would ask to change: a weakness an attacker could use, an overly broad permission, weak cryptography, missing protection or missing logging that the lines show. An item does not belong if it only explains what a setting does, gives general advice, repeats a default that is secure, or names a risk the quoted lines do not show.\nFor each item answer "yes" (belongs) or "no" (does not belong). Answer only with JSON: {"verdicts": [{"n": 1, "defect": "yes"}, {"n": 2, "defect": "no"}]}, one entry per item.\n\nItems:\n' + '\n'.join(rows)
```

## second_look_suffix

```python
def second_look_suffix(rules: List[str]) -> str:
    listed = '\n'.join((f'- {str(r)[:160]}' for r in rules[:SECOND_LOOK_LIST])) or '- (none)'
    return '\n\nSECOND REVIEW. A first review of this section already reported these findings (by rule):\n' + listed + '\n\nReview the configuration section again, line by line, and report only security weaknesses that are NOT in the list above (other risky, missing or insecure settings). Do not repeat or rephrase a listed finding. For each finding, quote in Evidence the exact configuration line(s) it is about. Use the same JSON format and fields. If there is nothing more, answer with "Findings": [].'
```

## requote_prompt

```python
def requote_prompt(section_prompt: str, findings: List[Dict]) -> str:
    rows = []
    for i, f in enumerate(findings, 1):
        g = lambda *ks: next((str(f.get(k)) for k in ks if f.get(k) not in (None, '')), '')[:VERIFY_FIELD_CHARS]
        rows.append(f'[{i}] Rule: {g('Rule', 'rule')}\n    Issue: {g('Issue', 'issue')}')
    return section_prompt + '\n\nThe lines quoted for the findings below are not in the configuration section above. For each finding, copy the exact line(s) of the configuration section above that it is about, verbatim and complete, one line per line (separate several lines with \\n). If the finding is about a missing setting, quote the line(s) of the block where it would be configured.\nAnswer only with JSON: {"quotes": [{"n": 1, "Evidence": "..."}]}, one entry per finding.\n\nFindings:\n' + '\n'.join(rows)
```

## checklist_suffix

```python
def checklist_suffix(cls: str, rules: List[str]) -> str:
    listed = '\n'.join((f'- {str(r)[:160]}' for r in rules[:CHECKLIST_LIST])) or '- (none)'
    return '\n\nCHECKLIST QUESTION. A review of this section already reported these findings (by rule):\n' + listed + '\n\nCheck the configuration section again for ONE class of security defect only:\n' + cls + '\n\nReport every instance of this class in the section that is NOT in the list above. A missing setting counts when it would normally be configured in this section and its absence weakens security. Do not repeat or rephrase a listed finding. For each finding, quote in Evidence the exact configuration line(s) it is about. Use the same JSON format and fields. If there is none, answer with "Findings": [].'
```

## isolation_note

With free-text isolation on, this line is placed in each section prompt immediately before "Configuration Section:". `prefix` is `OBJECT`, lengthened to `NOBJECT` (and so on) if the configuration already holds a name of the form `OBJECT-NNN`.

```python
def note(self) -> str:
    return (f"Labels in this configuration: [text N] stands for a free-text note (a comment, description or "
            f"similar) whose wording is withheld, and {self.prefix}-NNN stands for an object name. Treat each "
            f"label as an ordinary value: judge the settings around it, quote it as it appears, and do not "
            f"report a label itself as an issue.\n\n")
```
