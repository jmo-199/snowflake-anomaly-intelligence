# 0004. Require two gates before marking a result verified

**Status:** Accepted

## Context
An explanation can cite records that don't exist, or cite real records that don't support its claim. No single check catches both.

## Decision
A result is verified only if a deterministic citation check and an independent critic both pass. Anything else is saved as unconfirmed.

## Alternatives
- **Critic only:** could miss an invented citation.
- **Citation check only:** can't judge meaning.
- **Human review of everything:** the most reliable, but removes the time savings.

## Consequences
- Invented citations are always caught.
- Users can see which results need more scrutiny.
- Each analysis needs at least two LLM calls.
- The critic can still be wrong, so its verdicts are compared with human review.

[All decisions](README.md)
