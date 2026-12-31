# Seed library import

Fictional exercise. All inputs and observations below are invented.

## Outcome

A community seed library wants to import packet counts. Every input row must either appear in the catalog or be flagged for review. A packet count must never disappear silently.

## Current decision

**Waiting, 2026-04-03.** The catalog owner approved a preview with sample data only. The first design used the variety name as a unique key. Two donations can share a name, so that rule needs review.

## Sample input

```csv
batch,variety,packets
A,Marigold,4
B,Basil,2
C,Marigold,3
```

## Evidence

| Date | Input and action | Expected | Observed | Remaining uncertainty |
| --- | --- | --- | --- | --- |
| 2026-04-02 | Preview A and B | 6 packets | 6 packets | Both names were unique. |
| 2026-04-03 | Preview A, B and C | 9 packets or a warning | 5 packets, no warning | C replaced A. Should batches stay separate? |

## Handoff

Prepare two previews for the owner. One groups Marigold into 7 packets. The other shows batches A and C separately. Both retain 2 Basil packets.

Stop before changing the importer or writing to the catalog. Once the owner selects a rule and approves implementation, repeat both checks and confirm the chosen batch layout as well as the totals.

[Back to the index](../GEHIRN.md)
