# Public repository data policy

This repository is public. Its contents must be safe to publish without employer, customer or individual consent.

## Allowed

- Source code and documentation created specifically for this independent project.
- Generic warehouse concepts.
- Fabricated examples clearly identified as synthetic.
- Aggregated example data that cannot identify a person, company or real operation.

## Prohibited

- Real SAP exports, screenshots, tables, company-linked transaction or configuration data.
- Employer, customer, supplier or pilot names without explicit written publication approval.
- Names, email addresses, personnel numbers, schedules, productivity records or other personal data.
- API keys, passwords, tokens, certificates, private endpoints, connection strings or internal paths.
- Copyrighted or confidential documents not authorized for publication.

## Before every commit

1. Confirm that every new value is synthetic or publishable.
2. Search staged files and commit messages for company names, personal identifiers and secrets.
3. Review images and document metadata as well as visible text.
4. If uncertain, do not commit the material.

If prohibited information is committed, stop sharing the repository, rotate any exposed secret and rewrite the Git history before making it public again.
