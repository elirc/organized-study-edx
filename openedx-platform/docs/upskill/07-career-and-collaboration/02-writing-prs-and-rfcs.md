# Writing PRs And RFCs

## Good PR description

- What changed
- Why now
- How tested
- Risks
- Screenshots or logs if relevant
- Follow-ups deliberately not included

Example PR headings for this repo:

- Summary
- Runtime surface touched
- Tests run
- Risk assessment
- Rollback

## Commit messages

- Prefer specific intent over vague "fix stuff."
- Mention subsystem: `notifications: add read-vs-seen regression test`

## When to write an RFC

Write an RFC when you are:

- Changing a public or semi-public contract
- Moving business logic across layers
- Changing persistence shape or migration strategy
- Introducing new async behavior or retries

## RFC template

### Problem
### Why current shape is insufficient
### Proposed change
### Alternatives considered
### Contracts affected
### Migration and rollback
### Test and observability plan
### Open questions
