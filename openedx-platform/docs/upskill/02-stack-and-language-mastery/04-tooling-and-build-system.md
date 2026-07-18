# Tooling And Build System

## Commands that matter most

| Concern | Command | Evidence |
| --- | --- | --- |
| JS build | `npm run build` | `package.json:4-15` |
| Dev asset build | `npm run build-dev` | `package.json:4-15` |
| JS tests | `npm run test` | `package.json:16-38` |
| Python test requirements | `make test-requirements` | `.github/workflows/unit-tests.yml:94-100` |
| Docs build | `make docs` | `Makefile:25-27` |

## Mental model

- `package.json` is the source of truth for frontend asset and JS test commands.
- `Makefile` coordinates project-level tasks, especially docs and Python requirements.
- GitHub Actions files are the source of truth for CI expectations.
- `tox.ini` describes supported test envs but CI uses direct pytest commands too.

## Sharp edges

- Local docs may lag CI reality.
- Legacy JS test groups do not all behave equally.
- Full local app bootstrapping is less obvious in this repo than targeted test/build workflows.
