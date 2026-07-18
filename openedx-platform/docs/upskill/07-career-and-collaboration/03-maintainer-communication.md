# Maintainer Communication

## Ask for help without outsourcing thinking

Good pattern:

- State what you observed
- State what you expected
- State what you already checked
- State your current hypothesis
- Ask one focused question

Template:

```text
I traced this through `path:line-line` and I think the failure is happening at the access check, not the serializer. I expected X but saw Y. I already tested A and B. Am I missing an authorization rule or is this worth a bug report?
```

## Bug report template

```text
Summary:
Reproduction:
Expected:
Actual:
Files inspected:
Tests run:
Possible cause:
```

## Responding to requested changes

Good pattern:

- Confirm understanding
- Explain your change
- Mention tests
- Surface disagreement respectfully if needed
