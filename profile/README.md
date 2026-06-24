# Archives of Us

Coffee brand. This org houses **AOU Ledger** — our internal inventory &
stock-movement platform. *Every bean accounted for.*

## AOU Ledger

A polyrepo: one platform-root holding the shared contract, with service repos
deployed independently around it.

| Repo | Role |
|------|------|
| [**aou**](https://github.com/Archives-of-Us/aou) | Workspace umbrella — family map + one-command tooling |
| [**aou-ledger**](https://github.com/Archives-of-Us/aou-ledger) | Platform-root — schema, data model, ADRs, roadmap |
| [aou-ledger-api](https://github.com/Archives-of-Us/aou-ledger-api) | Backend — Go · chi · pgx |
| [aou-ledger-pos](https://github.com/Archives-of-Us/aou-ledger-pos) | POS terminal — offline-first sale capture |
| [aou-ledger-web](https://github.com/Archives-of-Us/aou-ledger-web) | Back-office web dashboard |

New here? Start at [**aou-ledger**](https://github.com/Archives-of-Us/aou-ledger)
for the architecture, or [**aou**](https://github.com/Archives-of-Us/aou) to
check out the whole family at once.

> Conventions (naming, branches, commits) live in
> [aou-ledger/docs/BRAND.md](https://github.com/Archives-of-Us/aou-ledger/blob/main/docs/BRAND.md).
