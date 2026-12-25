# Security policy

CloudCart is an early-stage project; no production security certification or guaranteed response SLA is implied. The current development branch is the primary target for fixes.

## Reporting vulnerabilities

Use GitHub's private vulnerability reporting feature on the repository Security tab if enabled. If unavailable, contact the maintainer privately through the contact options on the GitHub profile `Sksoham`. Do not publish exploitable details, credentials, customer records or proof-of-concept data in a public issue. Include affected versions, reproduction steps, impact and a suggested mitigation if available.

## Deployment precautions

- Never expose seeded demo accounts, sample credentials or local Docker defaults to the internet.
- Use unique strong secrets, HTTPS, restricted database access, and a trusted SSH host key.
- Review authorization, dependency advisories, backups and recovery procedures before deployment.
- Local marketplace checkout is not an online payment integration. Do not treat a demo as a production-ready financial service.

Third-party libraries and images may have separate licensing terms.
