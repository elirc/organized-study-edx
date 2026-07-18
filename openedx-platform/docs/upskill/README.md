# Open edX Upskill Curriculum

This curriculum turns `openedx-platform` into a training lab for a junior engineer who wants to grow from "I can follow code" to "I can own risky changes responsibly." It is grounded in the monolith that powers LMS and Studio behavior in this repository, not in generic Django or JavaScript advice. The material is for engineers who already know basic web development, especially people coming from JavaScript who are newer to Python and Django. It is also useful for maintainers onboarding to a large legacy codebase with multiple runtimes, old and new frontend patterns, and long-lived architectural constraints.

Open edX Platform is the modular monolith at the center of the Open edX ecosystem. The repo contains the learner-facing LMS, the authoring-facing CMS/Studio, shared Django apps, XBlock runtime code, legacy JavaScript, newer React surfaces, asset build tooling, and extensive test infrastructure. The top-level URL map in `lms/urls.py:97-119` shows the LMS composing many Django apps behind one runtime. The course-home BFF in `lms/djangoapps/course_home_api/urls.py:20-85` shows a focused API surface built for the learning MFE. The learner dashboard initialization flow in `lms/djangoapps/learner_home/views.py:441-459` shows a newer aggregation-style endpoint. ADRs in `docs/decisions/0005-studio-lms-subdomain-boundaries.rst:1-44` and `docs/decisions/0011-limit-modulestore-use-in-lms.rst:1-18` document important boundaries that explain why parts of the repo look the way they do.

Use this curriculum in different time boxes:

| Time box | Path |
| --- | --- |
| One weekend | Read `00-fast-track.md`, `01-codebase-cartography/05-key-flows.md`, `02-stack-and-language-mastery/05-python-for-javascript-engineers.md`, and `05-quality-engineering/03-systematic-debugging.md`. |
| Two weeks | Add the whole cartography module, the architecture module, `04-code-reading-gym/01-annotation-drills.md`, and 3 tickets from `06-contribution-practice/01-good-first-tickets.md`. |
| Eight weeks | Work through all modules in order, implement at least 2 junior tickets, 1 mid-level ticket, 1 review kata, and 1 debugging scenario. |
| Ongoing contribution practice | Keep `08-reference/command-cheatsheet.md`, `08-reference/risk-register.md`, and `07-career-and-collaboration/01-code-review-mindset.md` open while you work on real PRs. |

Recommended paths:

| Learner | Start here |
| --- | --- |
| Brand-new junior | `00-fast-track.md` -> `01-codebase-cartography/01-system-map.md` -> `02-stack-and-language-mastery/05-python-for-javascript-engineers.md` -> `04-code-reading-gym/01-annotation-drills.md` |
| Junior with basic stack familiarity | `01-codebase-cartography/05-key-flows.md` -> `03-architecture-and-patterns/05-pattern-catalog.md` -> `05-quality-engineering/02-writing-tests-here.md` -> good-first tickets |
| Mid-level engineer new to repo | `01-codebase-cartography/02-file-reading-order.md` -> `03-architecture-and-patterns/06-architecture-critique.md` -> `05-quality-engineering/04-performance-thinking.md` |
| Senior engineer doing architecture review | `03-architecture-and-patterns/01-boundaries-and-layers.md` -> `03-architecture-and-patterns/06-architecture-critique.md` -> `08-reference/risk-register.md` |

Major learning tracks:

- Cartography: how the repo is shaped, where runtime boundaries live, and which files are public contracts.
- Stack mastery: Python, Django, DRF, Celery, legacy JS, React-adjacent patterns, build tooling, and testing runtime constraints.
- Architecture: boundaries, persistence, permissions, async side effects, pattern recognition, and critique.
- Reading gym: drills that force you to annotate invariants, trace values, and review code actively.
- Quality engineering: tests, debugging, performance, security, observability, and CI.
- Contribution practice: realistic tickets from low-risk first PRs to senior-level design katas.
- Career growth: code review language, PR/RFC writing, maintainer communication, and interview storytelling.

Conventions used throughout:

- File anchors: important claims cite `path:line-line`.
- Fake code labeling: every invented snippet is marked `Illustrative fake code: not from this repo.`
- Drills: most sections end with a concrete task, not just an explanation.
- Self-grading: strong answers are defined so you can judge your own depth.
- Verification notes: key docs state what was inspected, what was run, and what remains uncertain.

Senior mindset:

Junior asks "how do I make it work?" Mid-level asks "is this the right pattern for this codebase?" Senior asks "what does this commit us to, who pays the cost, what breaks if we are wrong, and how do we reduce blast radius before merging?" This repo rewards the senior mindset because it contains legacy paths, performance-sensitive code, and cross-team contracts that are easy to disturb casually.
