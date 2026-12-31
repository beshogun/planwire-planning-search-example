# What a postcode filter can miss in UK planning data

*By Ben Roy, PlanWire*

Imagine a land agent setting up a CRM rule for the E1 and E2 postcode districts. An application arrives for “Land north of Mill Lane”. It has an address and a council reference. The postcode field is empty. Should the CRM discard it?

I’d send it for review. To see how many records might need that second look, we used a [PlanWire field audit](https://planwire.io/research/uk-planning-data-quality) published on 5 November 2026.

## The size of the gap

Of 211,505 stored records, 211,457 passed our address check and 184,764 passed our postcode check. **At least 26,693 records had an address we accepted and no postcode we could accept.** That’s about one in eight in this sample.

The postcode checks found 18,663 unresolved gaps and 8,078 capture failures. For those 8,078 records, our collection process had failed to capture the field. We can’t conclude a council omitted the postcode just because our database lacks one.

The audit publishes counts for each field separately. We don’t know how often both checks failed on the same record. Even if every accepted postcode sits on a record with an accepted address, 26,693 addresses remain unmatched. At the other extreme, all 26,741 records without an accepted postcode could have an accepted address. That gives us a narrow range without publishing individual applications.

## A CRM rule that keeps uncertainty visible

1. Start with the relevant council’s applications. Apply the postcode filter in your own system. A postcode-only request can hide the very records you want to check.
2. If the postcode is usable, compare the whole outward code. A test such as `postcode.startswith("E1")` would also match E10, E11 and several other districts.
3. If the postcode is unavailable, check whether a location with suitable precision falls inside the territory. Keep approximate or ambiguous locations in a review queue with the source reference. Never assign them to a sales rep on the strength of a road name alone.
4. Keep confirmed matches, confirmed exclusions and unresolved locations separate. Sample the review queue each month to see how many cases genuinely belong in the territory.

A record in the queue could turn out to be outside the territory. These counts measure exposure to a filtering error. They tell us nothing about how many of the records would qualify as leads.

## Reproduce the calculation in Python

Download the [dated aggregate JSON](https://planwire.io/research/uk-planning-data-quality-2026-11-05.json) as `audit.json`. This Python example runs locally without a key.

```python
import json
from pathlib import Path

snapshot = json.loads(Path("audit.json").read_text(encoding="utf-8"))
total = lower = upper = 0
for source in snapshot["councils"]:
    audit = source["audit"]
    n = audit["scanned"]
    a = audit["fields"]["address"]["present"]
    p = audit["fields"]["postcode"]["present"]
    total += n
    lower += max(0, a - p)
    upper += min(a, n - p)

print(f"{lower:,} to {upper:,} of {total:,}")
```

The result is **26,693 to 26,741 of 211,505**. The snapshot pools different audit windows across 380 configured sources, 378 of which had records in the sample. It measures fields in stored records on the audit dates. It cannot establish current coverage, the share of unique UK applications affected, or how other providers perform.

The [PlanWire planning API documentation](https://planwire.io/docs) includes a council search example for testing this workflow.
