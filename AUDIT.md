# GitHub Account Audit

## Scope

This report was prepared through a read-only review of repositories accessible to the authenticated GitHub account. It does not describe source changes or alter application behavior.

## Account

- Account: [Franckybely](https://github.com/Franckybely)
- Owned repositories with accessible metadata: 3
- Public owned repositories: B-MEDIA
- Private owned repositories: Formation Pas Cher and FRANCKYDEVS Portfolio
- Profile repository: Franckybely/Franckybely, created as a public repository

## Repository Findings

### Formation Pas Cher

**Classification:** Featured Project, Full-Stack Web Development

- Repository: private
- Primary language: TypeScript
- Verified stack: Next.js 15, React 19, TypeScript, Prisma 6, Zod, SQLite, and PostgreSQL
- Implemented areas: public catalogue, filtering, cart, guest checkout, order lookup, payment-proof upload, manual administrative approval, audit logging, administration pages, SEO routes, and legal pages
- Architecture: Next.js App Router, Route Handlers, Prisma data access, separate SQLite/PostgreSQL schemas and migrations
- Documentation: README, project audit, and database migration documents are present
- Testing: README reports browser and lint/type/build checks, but no visible automated test directory or test framework configuration was found in the repository tree
- CI/CD: no visible GitHub Actions workflow
- Docker: no visible Docker configuration
- Security: Zod validation, CSRF controls, rate limiting, private proof storage, sessions, and password hashing are documented
- License: not found
- Priority: Critical

### FRANCKYDEVS Portfolio

**Classification:** Featured Project, Web Development

- Repository: private
- Verified stack: React, TypeScript, Vite
- Implemented areas: cinematic introduction, cursor-responsive interface, portfolio sections, technology sphere, translations, motion, theme selection, and contact interactions
- Documentation: README is present and explains local setup and asset requirements
- Testing: no visible automated test structure
- CI/CD: no visible GitHub Actions workflow
- Docker: no visible Docker configuration
- License: not found
- Priority: High

### BHB Transfer

**Classification:** Mobile Development, Fintech Prototype

- Source location: `yvanovrsk/BHB`, private repository owned by another account and accessible to this session
- Verified stack: Flutter, Dart, Provider, SharedPreferences
- Implemented areas: localization, authentication UI, wallet UI, transfer flows, payment interfaces, QR generation/scanning, reports, and local session state
- Architecture: feature-oriented Flutter structure with centralized routing
- API status: operations and reports are simulated through mock data and local storage
- Backend status: no accessible Spring Boot, Java, PostgreSQL, Redis, JWT, Firebase, or Docker implementation was verified
- Testing: a Flutter widget test file is present
- CI/CD: no visible GitHub Actions workflow
- Docker: no visible Docker configuration
- License: not found
- Priority: High for documentation accuracy; must not be presented as a production banking system

### B-MEDIA

**Classification:** Experiments and Learning, Static Web

- Repository: public
- Verified stack: HTML, local images, audio, and video
- Implemented areas: static navigation, media, gallery, contact, and game pages
- Documentation: no README in the repository tree
- Testing: not found
- CI/CD: not found
- Docker: not found
- License: not found
- Priority: Medium

### Not Found

- No owned repository named BHB or e-Cash was accessible.
- No owned repository named e-Cash was accessible.
- No implementation evidence is available to support a public BHB backend or e-Cash backend claim.

## Cross-Repository Engineering Findings

- The strongest public presentation evidence is the portfolio and the Formation Pas Cher implementation.
- Public accessibility is limited because the two strongest owned projects are private.
- No licenses were found in the accessible repositories.
- No visible GitHub Actions workflows or Docker configurations were found.
- Automated tests are limited; BHB has a widget test and Formation Pas Cher appears to rely on manual and browser verification.
- No source code, configuration, dependencies, migrations, or application behavior was modified during this audit.

## Separate Recommendations

These items require separate approval before implementation:

1. Improve repository READMEs with honest implemented, partial, planned, and simulated status labels.
2. Add a license to each repository only after the desired license is approved.
3. Add meaningful automated tests for critical checkout, order, authentication, and Flutter workflows.
4. Add GitHub Actions only after test and build commands are verified.
5. Add Docker support only if deployment plans require it.
6. Improve environment-variable and secret-handling documentation without exposing credentials.
7. Provide screenshots only from real application runs.
8. Avoid presenting private repository links as publicly accessible evidence.
