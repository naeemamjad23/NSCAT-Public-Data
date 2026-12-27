# Control-mapping prompts (RQ1)

A3, the full-text re-ranker: a system message and a user message listing the finding and each candidate control with its statement, discussion and related controls (A2 sends the titles only). T1, the two-step variant: the base-control system message, then the enhancement system message. The code is reproduced without its comments.

## A3 and A2 system message

```text
You map a firewall audit finding to the single NIST SP 800-53 Rev. 5 control that best matches what the finding is about. Judge by the control's scope (what it governs), not by shared words in its title. Answer only with JSON: {"ranking": [up to 5 control IDs from the list, best first]}.
```

## A3 and A2 user message: scope()

```python
def scope(cid):
    s = ' '.join((x for x in stmt.get(cid, []) if x))[:500]
    d = disc.get(cid, '')[:600]
    rel = ', '.join(related.get(cid, [])[:12])
    return f'Statement: {s}\nDiscussion: {d}\nRelated controls: {rel or 'none'}'
```

## A3 and A2 user message: prompt()

```python
def prompt(text, cands, with_scope):
    blocks = []
    for c in cands:
        cid = norm(c['section_id'])
        head = f'[{cid}] {title.get(cid, c.get('title', ''))}'
        blocks.append(head + ('\n' + scope(cid) if with_scope else ''))
    return f'Finding:\n{text}\n\nCandidate controls:\n\n' + '\n\n'.join(blocks)
```

## T1 system message, step 1 (base control)

```text
You map a firewall audit finding to the NIST SP 800-53 Rev. 5 base control whose scope best matches what the finding is about. Judge by the control's scope (what it governs), not by shared words in its title. Answer only with JSON: {"ranking": [up to 5 control IDs from the list, best first]}.
```

## T1 system message, step 2 (enhancement)

```text
A firewall audit finding has been mapped to a NIST SP 800-53 Rev. 5 base control. Decide whether one of that control's enhancements matches the finding more specifically. Choose an enhancement only if the finding is about the specific capability that enhancement adds; otherwise choose the base control. Answer only with JSON: {"ranking": [up to 3 control IDs from the list, best first]}.
```
