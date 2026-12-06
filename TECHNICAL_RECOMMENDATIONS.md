# Technical Recommendations

These recommendations are documentation and engineering observations only. They do not authorize source-code, dependency, migration, configuration, workflow, or application changes.

## Formation Pas Cher

- Preserve the manual payment-proof workflow, but document it clearly as a manual administrative process.
- Keep public catalogue data and administrative data sources explicitly separated and validated.
- Continue protecting payment proofs outside public storage.
- Add automated tests for checkout, order lookup, proof submission, access control, CSRF rejection, and rate limiting.
- Add CI to run lint, type-check, database validation, build, and tests.
- Consider Docker only if the deployment environment will use containerized builds.
- Publish an architecture diagram using the verified Next.js, Prisma, SQLite/PostgreSQL, and storage boundaries.
- Add an approved license before public distribution.
- Replace private repository claims in a public README with a concise description or redacted architecture overview.

## FRANCKYDEVS Portfolio

- Add automated tests for navigation, language selection, theme persistence, contact validation, and responsive behavior.
- Keep third-party statistics and external animation services out of critical profile rendering.
- Retain reduced-motion behavior for portfolio motion.
- Document the expected portrait and CV asset locations without implying that missing assets exist.
- Add build and test automation after confirming stable commands.
- Add an approved license before public distribution.

## BHB Transfer

- Keep every mock, simulated, and local-storage capability clearly labeled.
- Do not describe a real backend, JWT infrastructure, Firebase integration, Spring Boot service, or production database as implemented until corresponding repositories and code are accessible.
- Extend Flutter tests around role guards, authentication state, session persistence, beneficiary validation, transfer calculations, and report generation.
- Separate simulated API classes behind explicit interfaces if a real backend is introduced later.
- Document Android and iOS permissions, API configuration, and secure storage decisions.
- Add CI for `flutter analyze` and `flutter test`.
- Add an approved license if the repository owner permits it.

## Profile Repository

- Keep the banner as the primary visual identity.
- Use the animated SVG as a lightweight enhancement with a static fallback.
- Avoid third-party profile statistics unless they are reliable and genuinely reflect public activity.
- Verify private project links before sharing them as recruiter-visible evidence.
- Keep the README concise, recruiter-readable, and free of unsupported skill-level claims.
