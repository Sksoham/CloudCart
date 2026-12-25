# Contributing to CloudCart

CloudCart is a local marketplace and pickup application. Bug reports, documentation, accessibility improvements and tested code changes are welcome.

## Development

1. Fork and clone the repository, and create a branch from `main`.
2. Follow the local setup instructions in [README](README.md). Use a disposable database, not real customer data.
3. Install dependencies using `npm ci` in `backend` and `frontend`.
4. Run `npm run test:marketplace --prefix backend` and `npm run build --prefix frontend` before submitting.
5. Open a pull request explaining the problem, the change, validation results and any limitations. Include screenshots for UI changes where helpful.

Keep changes focused. Add regression tests for behavior changes, particularly authorization, prices, stock and pickup transitions. Do not commit credentials, personal data, generated build artifacts or unlicensed media. Discuss major architectural changes in an issue first.

Report security vulnerabilities privately using [SECURITY.md](SECURITY.md). Treat contributors respectfully and keep feedback constructive.
