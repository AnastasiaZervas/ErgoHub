# Changelog

All notable changes to ErgoHub are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-01

First release of the redesigned platform.

### Added

- New web application built with Vite, TypeScript, Tailwind CSS and shadcn/ui, with light, dark and system themes and layouts down to 320px
- Public pages: landing page on live data, freelancer search with filters, open projects, freelancer profiles with portfolio and reviews
- Role dashboards for clients, freelancers and administrators with statistics
- Real-time chat over WebSocket with read receipts, typing and presence, including conversations with applicants before hiring
- In-app notifications
- Reviews in both directions after a completed project
- Reports with admin read access to the reported conversation while the report is open; every such read is recorded
- Project lifecycle state machine with scheduled expiry of overdue projects
- Sign-in with Google, GitHub and Microsoft, and with passkeys; an account security page to link and remove providers and manage passkeys
- Password reset by email, and a public sign-in help page
- Server-side sessions with a 30-minute idle limit, a warning before sign-out and sign-out on every tab
- Account emails in Greek under the ErgoHub name, including the reason when an approval is revoked
- Versioned policies (terms, privacy, cookies, accounts, listings, projects, messaging, reviews, reports, AI assistant, ranking) with read-only pages and clause anchors
- Help articles for visitors, clients, freelancers and administrators
- Knowledge service on pgvector: hybrid retrieval with an ONNX reranker over policies, help articles and the capability catalogue, filtered by audience
- AI assistant that answers from live platform data through the ErgoHub MCP server, answers rule questions from the policies and help articles, and asks for confirmation before any change; it can run on the Anthropic API or on Claude Code
- Flyway database migrations
- Unit, integration, end-to-end, visual and accessibility test suites, and retrieval evaluation on a golden question set
- Illustrated platform manual (PDF)
- Continuous integration with GitHub Actions and Dependabot updates

### Changed

- API errors are returned as RFC 7807 problem details with stable error codes
- Every endpoint checks ownership and role; responses use DTOs instead of entities
- The username-in-path application endpoints are removed; the applicant is always taken from the token
- PostgreSQL runs on a pinned pgvector image
- Deployment files take the Docker Hub account from `DOCKERHUB_USERNAME`
- Documentation rewritten in English

### Security

- JWT, database, mail and storage secrets are read from the environment
- Registration accepts only the client and freelancer roles; admin-created passwords are hashed
- Invalid tokens, revoked accounts and ended sessions are rejected by the authentication filter and by the chat socket
- Rate limits on failed password sign-ins, sign-up attempts and password reset requests
- Unknown usernames take as long to refuse as wrong passwords
- Cross-origin requests are allowed only from `APP_BASE_URL`

[1.0.0]: https://github.com/AnastasiaZervas/ErgoHub/releases/tag/v1.0.0
