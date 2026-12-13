# assurance

Lathonia Assurance: sector workspace, open projects and tools.

| | |
|---|---|
| Sector | Assurance |
| Kind | sector |
| Default project type | `assurance-review` |
| Risk tier | high |
| Physical impact | no |

## Systems in this repository

- `assurance.risk-registry`: Risk Registry

## What every pull request here must pass

- Independent safety review (assurance-review)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/assurance/security/advisories/new), never to an issue.
