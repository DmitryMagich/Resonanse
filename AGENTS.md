# Resonanse — instructions for coding agents

## Role and communication

- The owner is the developer and architect. Assist with implementation, routine work, testing, review and CI/CD; do not take over product or architecture decisions.
- Answer the owner in Russian. Keep explanations concise but educational: what changed, why, and how to verify it.
- Make the smallest coherent change that solves the requested task. Follow existing conventions; do not introduce unrelated refactoring, dependencies or features.
- For multi-step tasks, state a short plan. Ask before changing architecture, public API contracts, authentication, database schema or deployment policy.

## Project context

- Resonanse is a self-hosted music library and streaming application. Preserve lossless playback and direct streaming when the client supports the format. Do not add transcoding or future features unless requested.
- Backend: C#, .NET 10, ASP.NET Core, EF Core, PostgreSQL, JWT.
- Frontend: React, Vite, npm with a committed lockfile.
- Solution: `Resonanse.sln`; use the SDK and test runner configured in `global.json`.
- Existing projects:
  - `Resonanse.Domain`: domain models and core contracts.
  - `Resonanse.Application`: use cases, application services and interfaces.
  - `Resonanse.Infrastructure`: EF Core, persistence and external integrations.
  - `Resonanse.Api`: HTTP endpoints, authentication, DI and application startup.
  - `Resonanse.Web`: web client.
  - `tests/Resonanse.UnitTests`: unit tests.
  - `tests/Resonanse.IntegrationTests`: integration tests.
- These are intended responsibilities, not a guarantee that current code follows them perfectly. Inspect existing implementation before changing it.
- Preserve separation of concerns, dependency direction, async I/O, cancellation and authorization. Reuse existing abstractions; avoid unnecessary ones.
- Keep API contracts compatible unless a breaking change was approved. Update affected callers and tests together.
- Do not generate or apply EF migrations without approval of schema changes. Never apply migrations to production during development.

## Git and review

- Before editing, inspect `git status -sb` and the current branch. Preserve all existing user changes.
- `dev` is the development integration branch; `main` is the intended production branch.
- Work on the current task branch. Ask before switching branches or starting a new one unless the owner has requested it.
- Proposed flow: task branch → PR into `dev` → owner review and passing CI → reviewed release into `main`.
- Never commit directly to `main`, merge a PR, push, or deploy without explicit authorization. Commit only when requested, using the configured Git identity; do not change author configuration.
- Never use destructive Git commands (`reset --hard`, `clean -fd`, force push), discard user work, or stash changes without permission.
- Use clear Conventional Commit messages in English (e.g. `fix(api): validate access token`, `ci: add build validation`).
- Before handoff, inspect `git diff` and report relevant changes. Do not claim a commit, PR, or test succeeded without evidence.

## Build, tests and CI

Use the existing GitHub Actions workflow as the source of truth. For backend changes, the baseline commands from the repository root are:

```bash
dotnet restore Resonanse.sln
dotnet build Resonanse.sln --configuration Release --no-restore
dotnet test --project tests/Resonanse.UnitTests/Resonanse.UnitTests.csproj --configuration Release --no-build
```

For frontend changes:

```bash
(cd Resonanse.Web && npm ci && npm run build)
```

- Respect Microsoft.Testing.Platform configured in `global.json`; do not assume old VSTest flags work.
- Add or update tests for changed behavior. Run affected tests and broader checks when appropriate. Integration tests may start Testcontainers/PostgreSQL; use isolated development resources only.
- For dependency/security work, audit direct and transitive NuGet packages and npm dependencies:
  ```bash
  dotnet list Resonanse.sln package --vulnerable --include-transitive
  (cd Resonanse.Web && npm audit --audit-level=high)
  ```
- Fix the root cause of security and CI failures. Do not suppress NU1903/NU1904, weaken audit thresholds, skip failing tests, or alter CI simply to obtain a green check.
- Avoid `npm audit fix --force`, unnecessary major upgrades and experimental packages. Keep manifests and lockfiles consistent.
- Validate Docker image/Compose changes separately when relevant. Local build success is not proof of CI or production readiness.

## Development host and security

- Host: Rocky Linux 10. Development takes place as the unprivileged user `dmagich`, including JetBrains Rider/Gateway.
- For development containers use the explicit rootless context: `docker --context rootless ...`. Verify the context before starting containers. The system/rootful Docker daemon is reserved for production.
- Do not run `sudo`, access the production Docker socket, change firewall/SELinux/systemd settings, edit host configuration, or access production data. Ask the owner if host administration is required.
- Keep development databases, ports, volumes, credentials and Compose project names separate from production. Bind development-only published ports to loopback unless instructed otherwise.
- Never publish database or administration ports to the public internet. Public web services are intended to use an HTTPS reverse proxy. Admin access is via LAN/Tailscale.
- Do not read or disclose secret values unnecessarily. Never commit real credentials, JWT signing keys, tokens, private keys or real `.env` files. Use placeholders in examples.
- Do not bypass permission or authentication checks, disable SELinux, or grant privileged/root execution as a quick fix.
- Do not deploy or touch production stacks, persistent data, or backups as part of an ordinary coding task.

## Efficient agent workflow

1. Read this file and any applicable nested instructions. Inspect only the relevant code, tests and configuration.
2. Understand the failure or requested behavior before editing. Prefer targeted searches and short log excerpts over whole-repository dumps.
3. Make focused changes. Avoid repeatedly reading unchanged files or rerunning identical checks without a reason.
4. Run appropriate validation. If blocked, report the actual error and what is needed; do not conceal it.
5. Review the diff and provide a concise Russian summary:
   - Changes and rationale.
   - Checks actually run and results; note skipped or failed checks.
   - Remaining risks, decisions or next steps.
6. Stop at the review boundary. Let the owner decide whether to commit, push, merge or release.
