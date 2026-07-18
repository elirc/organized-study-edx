# Code Review Mindset

Review layers:

1. Does it work?
2. Is it correct for all intended actors?
3. Will it stay correct?
4. Does it fit the codebase?
5. Is it kind to future maintainers?

Repo-specific checklist:

- Does this change expand or narrow a queryset authorization boundary?
- Does it alter BFF payload shape?
- Does it increase modulestore dependence in LMS paths?
- Does it change async side effects or retry behavior?
- Does it respect existing test harnesses for the touched code?

Good review comment examples:

> This endpoint currently returns `404` for unauthorized cross-user access. Changing that to `403` looks cleaner, but it also changes the anti-enumeration behavior. Was that intentional?

> This helper reduces duplication, but it also makes the learner-home aggregation path harder to instrument. Could we keep the seam aligned with the major data sources instead?
