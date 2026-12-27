# DISA STIG mapping prompts

ST2 first asks for the requirement areas (AREA_SYS), then for the rule among the ranked candidates (PICK_SYS); ST0 sends one message (ST0_SYS). The code is reproduced without its comments.

## ST0_SYS

```text
You map a firewall audit finding to the DISA STIG rule that checks the same setting or weakness. Choose a rule only if it checks what the finding is about, not because it shares words. If no listed rule checks it, answer an empty list. Answer only with JSON: {"ranking": [up to 3 STIG IDs from the list, best first]}.
```

## PICK_SYS

```text
You map a firewall audit finding or configuration defect to the DISA STIG rule whose check would flag exactly this problem. Read each candidate's Check text. Choose a rule only if carrying out its check on this device would report this exact setting or weakness. A rule about the same general area (logging, management access, passwords, crypto, traffic policy) but a different setting does not count. If no candidate checks this exact problem, answer an empty list. Answer only with JSON: {"ranking": [up to 3 STIG IDs from the list, best first]}.
```

## AREA_SYS

```text
You sort a firewall audit finding or configuration defect into the DISA STIG requirement areas that could contain a rule checking it. Answer only with JSON holding the area codes, for example {"areas": ["NDM"]} or {"areas": ["FW", "IDPS"]}; at most 2 codes; {"areas": []} if none fits.
```

## map_st2()

```python
def map_st2(vendor, item):
    rules = _load()['by_vendor'][vendor]
    present = sorted({area_of(x) for x in rules})
    if len(present) > 1:
        lst = '\n'.join((f'{a}: {AREAS[a]}' for a in present))
        raw, err = _chat(AREA_SYS, f'Item:\n{item}\n\nAreas:\n{lst}', 100)
        if err:
            return (None, err)
        areas = [a for a in present if re.search(f'\\b{a}\\b', raw)][:2]
        if not areas:
            return (None, None)
        rules = [x for x in rules if area_of(x) in areas]
    q = _embed(item)
    cands = sorted(rules, key=lambda x: -_cos(q, _embed(f'{x['title']}\nCheck: {x['check'][:900]}\nFix: {x['fix'][:400]}')))[:15]
    blocks = [f'[{r['stig_id']}] {r['title']}\nCheck: {r['check'][:700]}' for r in cands]
    raw, err = _chat(PICK_SYS, f'Item:\n{item}\n\nCandidate STIG rules:\n\n' + '\n\n'.join(blocks), 300)
    ids = _ids(raw, {r['stig_id'] for r in cands})
    return (ids[0] if ids else None, err)
```

## map_st0()

```python
def map_st0(vendor, item):
    rules = [r for r in _load()['by_vendor'][vendor] if not r['guide'].startswith(('U_NDM_SRG', 'U_VPN_SRG', 'U_IDPS_SRG', 'U_Application_Layer_Gateway_SRG'))]
    q = _embed(item)
    cands = sorted(rules, key=lambda r: -_cos(q, _embed(f'{r['title']} {r['discussion'][:300]}')))[:30]
    blocks = [f'[{r['stig_id']}] {r['title']}\nCheck: {r['check'][:300]}' for r in cands]
    raw, err = _chat(ST0_SYS, f'Finding:\n{item}\n\nCandidate STIG rules:\n\n' + '\n\n'.join(blocks), 200)
    ids = _ids(raw, {r['stig_id'] for r in cands})
    return (ids[0] if ids else None, err)
```
