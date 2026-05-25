# Tank Royale — AI Agent Instructions

## Instructions

Load the file(s) matching your task type before starting work.

| Task | File(s) |
|------|---------|
| Planning, proposals, specs | `.agents/instructions/openspec.md` — stop after proposal; wait for approval |
| Architecture, ADRs | `.agents/instructions/architecture.md` |
| Debugging, timing, race conditions | `.agents/instructions/debugging.md` · `docs/DEBUGGING-GUIDE.md` |
| Bot API (Java / Python / .NET) | `.agents/instructions/cross-platform.md` · `.agents/instructions/core-principles.md` |
| Protocol, WebSocket, server comms | `docs/architecture/models/flows/README.md` · `docs/architecture/models/message-schema/README.md` |
| Testing, builds, Gradle | `.agents/instructions/testing-and-build.md` |
| Documentation, README, Javadoc | `.agents/instructions/documentation.md` |
| Changelog, release notes | `.agents/instructions/changelog.md` |
| Code style, naming, conventions | `.agents/instructions/coding-conventions.md` |
| File encoding, UTF-8 | `.agents/instructions/standards.md` |
| General coding (default) | `.agents/instructions/core-principles.md` |

## Skills

When the user runs a slash command, read the skill file and follow it exactly.

| Command | Skill file |
|---------|-----------|
| `/dot-scout [path]` | `.agents/skills/dot-scout/SKILL.md` |
| `/dot-prime [target]` | `.agents/skills/dot-prime/SKILL.md` |
| `/dot-audit [target]` | `.agents/skills/dot-audit/SKILL.md` |
| `/release` | `.agents/skills/release/SKILL.md` |
| `/update-deps` | `.agents/skills/update-deps/SKILL.md` |
| `/deploy-sample-bots [dir]` | `.agents/skills/deploy-sample-bots/SKILL.md` |
| `/structurizr` | `.agents/skills/structurizr/SKILL.md` |

## Rules

- Never commit without explicit user instruction.
- After every file modification run `./gradlew clean build`; stop and fix on non-zero exit.

## Cursor Cloud specific instructions

### Environment prerequisites

The VM update script installs JDK 11, 17, and 21, .NET SDK 8.0, and python3-venv. After the update script runs, all toolchain JDKs are available in `/usr/lib/jvm/` and `JAVA_HOME` is set to the JDK 21 path in `~/.bashrc`.

### Building and testing

- **Full build:** `./gradlew clean build` (runs all unit tests; ~2 min on first run, faster with Gradle daemon)
- **Module build:** `./gradlew :server:build`, `./gradlew :bot-api:java:build`, etc.
- **Integration tests (real battles):** `./gradlew :runner:integrationTest`
- **Python tests:** `./gradlew :bot-api:python:test`
- **TypeScript tests:** `./gradlew :bot-api:typescript:npmTest` (note: must run after `clean` or via full build due to Gradle implicit dependency issue)

### Running the server standalone

```bash
java -jar server/build/libs/robocode-tankroyale-server-1.0.2.jar
```

Server listens on WebSocket port 7654 by default. No external services or databases required.

### Key gotchas

- The project requires **three JDK versions**: 11 (main source compilation toolchain), 17 (test compilation/execution), and 21 (Gradle build JVM). All three must be installed for `./gradlew build` to succeed.
- `JAVA_HOME` must point to JDK 21 (the build JVM); Gradle auto-detects JDK 11 and 17 from `/usr/lib/jvm/` for toolchains.
- The `.NET` bot API tests have ~18 timing-sensitive failures in CI-like environments; this is expected and not a setup issue.
- The TypeScript `npmTest` task has an implicit dependency on `npmPack`; running `./gradlew :bot-api:typescript:npmTest` alone after an incremental build may fail with a Gradle validation error. Use `./gradlew clean build` or `./gradlew :bot-api:typescript:npmPack :bot-api:typescript:npmTest`.
