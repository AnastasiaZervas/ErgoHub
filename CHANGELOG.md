# Changelog

All notable changes to ErgoHub are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-11-29

First release of the redesigned platform.

### Added

- New web application built with Vite, TypeScript, Tailwind CSS and shadcn/ui, with light, dark and system themes and layouts down to 320px
- Public pages: landing page on live data, freelancer search with filters, open projects, freelancer profiles with portfolio and reviews
- Role dashboards for clients, freelancers and administrators with statistics
- Real-time chat over WebSocket with read receipts, typing and presence, including conversations with applicants before hiring
- In-app notifications
- Reviews in both directions after a completed project
- Reports with admin read access to the reported conversation while the report is open
- Project lifecycle state machine with scheduled expiry of overdue projects
- Optional AI assistant that answers from live platform data through the ErgoHub MCP server and asks for confirmation before any change
- Flyway database migrations
- Unit, integration, end-to-end, visual and accessibility test suites
- Illustrated platform manual (PDF)
- Continuous integration with GitHub Actions and Dependabot updates

### Changed

- API errors are returned as RFC 7807 problem details with stable error codes
- Every endpoint checks ownership and role; responses use DTOs instead of entities
- Deployment files take the Docker Hub account from `DOCKERHUB_USERNAME`
- Documentation rewritten in English

### Security

- JWT, database, mail and storage secrets are read from the environment
- Registration accepts only the client and freelancer roles; admin-created passwords are hashed
- Invalid tokens and revoked accounts are rejected by the authentication filter

[1.0.0]: https://github.com/AnastasiaZervas/ErgoHub/releases/tag/v1.0.0
