# 09 - Naming and Repo Standards for the `sorted-circuit` Monorepo

Date: 2026-12-16. Scope: Android (Kotlin/Compose, NiA-style multi-module), Python 3.12 FastAPI relay (uv), evals package, shared contracts, docs/ADRs, GitHub Actions.

Legend: **[Std]** = documented by an official source (URL inline). **[Rec]** = our recommendation/opinion. Sources marked (fetched) were read on 2026-12-16; others are cited from well-known stable docs and were not re-fetched in this session.

---

## 1. Android / Kotlin

### 1.1 App id vs package root

- **[Std]** `applicationId` uniquely identifies the app on device and in Play; it must have 2+ segments, each starting with a letter, chars `[a-zA-Z0-9_]`. Never change it after publishing (Play treats it as a new app). `namespace` is the Kotlin/Java package for generated `R`/`BuildConfig`. Google recommends keeping both identical and **always setting `applicationId` explicitly** so a later namespace change cannot silently change it. https://developer.android.com/build/configure-app-module (fetched)
- **[Std]** Kotlin packages: all lowercase, words concatenated, no underscores (`com.example.deepspace`). https://developer.android.com/kotlin/style-guide (fetched)
- **Reverse-domain rule [Std/convention]:** take a domain you control, reverse it (`sorted.app` -> `app.sorted`), then append product/module segments. The point is collision avoidance; Play does not verify domain ownership, but squatting someone else's domain is both rude and a collision/legal risk. Reference: https://developer.android.com/studio/build/configure-app-module and Java package convention (JLS 6.1, https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.1).
- **Options [Rec]:**

| Option | Value | Notes |
|---|---|---|
| A (recommended if you own `sorted.app`) | `app.sorted.android` | Clean, short, platform suffix leaves room for `app.sorted.relay`-style names elsewhere. Requires owning `sorted.app` (a `.app` TLD domain). |
| B | `in.sorted.app` | **Avoid:** `in` is a Kotlin and Java keyword, so every package declaration/import needs backticks (`` `in`.sorted.app ``). Use `com.sorted.*`-style or `app.*` instead. |
| C (no domain owned) | `io.github.<username>.sortedcircuit` | Safe pattern: you control your GitHub namespace. Good for pre-launch. |
| D | `com.sortedcircuit.app` | Fine if you buy `sortedcircuit.com`. |

- **[Rec]** Decide before first Play upload; it is effectively permanent. Use `app.sorted.android` if the domain is owned, otherwise option C, and put it in one place (version catalog / `gradle.properties` / convention plugin) so it is changed once.
- **[Rec]** Variant suffixes via build types, not code packages: `applicationIdSuffix = ".debug"`. Module namespaces derive from path: `app.sorted.android.core.data`, `app.sorted.android.feature.inbox` (NiA does this via its library convention plugin).

### 1.2 Module naming (NiA style)

Reference layout: https://github.com/android/nowinandroid (fetched: top level has `app`, `build-logic`, `core`, `feature`, `benchmarks`, `lint`, `spotless`, `docs`, `gradle`) and its modularization guide https://developer.android.com/topic/modularization and the NiA wiki https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md.

- **[Std/NiA]** Gradle paths are lowercase, colon-separated, `kebab-case` for multiword: `:app`, `:core:data`, `:core:database`, `:core:model`, `:core:ui`, `:core:designsystem`, `:feature:inbox`. NiA also uses `:feature:foryou` (concatenated); either is acceptable, **[Rec]** pick kebab-case (`:feature:smart-reply`) for readability and stick to it.
- **[Rec]** Our modules:
  - `:app`
  - `:core:model`, `:core:common`, `:core:data`, `:core:database` (Room+SQLCipher), `:core:network` (relay client), `:core:datastore`, `:core:designsystem`, `:core:ui`, `:core:testing`
  - `:feature:inbox`, `:feature:onboarding`, `:feature:settings`
  - `:agent:core`, `:agent:tools` (agent runtime)
  - `:safety:policy`, `:safety:redaction`
  - `:integrations:gmail`, `:integrations:calendar` (one per provider)
- **[Rec]** Dependency rules: `feature:*` -> `core:*`; features never depend on each other; `agent`/`safety`/`integrations` depend on `core:model`/`core:common` only; `:app` wires everything. Enforce with a lint/dependency-guard check in CI.
- **[Std/NiA]** Split API vs implementation only when needed (`:feature:inbox:api` / `:impl`); NiA does this for feature modules in later versions.

### 1.3 Gradle file names

- **[Std]** Kotlin DSL: `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml` (version catalog), `gradle/wrapper/gradle-wrapper.properties`. https://docs.gradle.org/current/userguide/version_catalogs.html
- **[Std]** Included build for plugins: `build-logic/settings.gradle.kts`, `build-logic/convention/build.gradle.kts`. https://docs.gradle.org/current/userguide/custom_plugins.html (convention plugins section)
- **[Rec]** One `build.gradle.kts` per module; no per-module version numbers; all coordinates from `libs.*`.

### 1.4 Version catalog keys

- **[Std]** `libs.versions.toml` entries are kebab-case (`androidx-compose-bom`, `hilt-android`); Gradle exposes them as dotted accessors (`libs.androidx.compose.bom`). Plugins in `[plugins]` use ids like `sorted-android-application`. https://docs.gradle.org/current/userguide/version_catalogs.html

### 1.5 Convention plugins

- **[Std/NiA]** Class names `Android<Thing>ConventionPlugin` (e.g. `AndroidApplicationConventionPlugin`, `AndroidLibraryConventionPlugin`, `AndroidFeatureConventionPlugin`, `AndroidHiltConventionPlugin`, `AndroidRoomConventionPlugin`), registered in `build-logic/convention/build.gradle.kts` with ids like `nowinandroid.android.library`. Shared helpers live in files named `KotlinAndroid.kt`, `AndroidCompose.kt`, `ProjectExtensions.kt`. Source: https://github.com/android/nowinandroid/tree/main/build-logic (structure from memory; verify names on the repo).
- **[Rec]** Replace `nowinandroid.` with `sorted.`: `sorted.android.application`, `sorted.android.library`, `sorted.android.feature`, `sorted.android.library.compose`, `sorted.android.hilt`, `sorted.android.room`, `sorted.jvm.library`. Package inside build-logic: `app.sorted.buildlogic`.

### 1.6 Class naming suffixes

**[Std]** Class names PascalCase nouns; test classes `<Subject>Test`. https://developer.android.com/kotlin/style-guide  
**[Std/NiA + Android architecture guide]** Layer suffixes: https://developer.android.com/topic/architecture (and NiA source).

| Thing | Convention | Example |
|---|---|---|
| ViewModel | `<Feature>ViewModel` | `InboxViewModel` |
| UI state | `<Feature>UiState` (sealed interface) | `InboxUiState` |
| Compose screen (stateful route) | `<Feature>Route` or `<Feature>Screen`; stateless content `<Feature>Content` | `InboxScreen(viewModel = hiltViewModel())` |
| Repository interface | `<Thing>Repository`; impl `Offline<Thing>Repository` / `Default<Thing>Repository` (NiA: `OfflineFirstTopicsRepository`) | `MessageRepository` |
| Room DAO | `<Thing>Dao` | `MessageDao` |
| Room entity | `<Thing>Entity` | `MessageEntity` |
| Domain model | plain noun in `:core:model` | `Message` |
| Mappers | extension funs `asExternalModel()`, `asEntity()` (NiA) | |
| Use case | verb phrase + `UseCase`, `operator fun invoke` | `GetInboxMessagesUseCase` |
| Hilt module | `<Area>Module` (`object`/`abstract class`) in `di` package | `DatabaseModule`, `NetworkModule` |
| Hilt qualifier | `@Dispatcher`, `@ApplicationScope` style annotations | `@Dispatcher(IO)` |
| Android Service | `<Thing>Service` | `AgentForegroundService` |
| WorkManager | `<Thing>Worker` | `SyncWorker` |
| BroadcastReceiver | `<Thing>Receiver` | `BootCompletedReceiver` |
| NotificationListener etc. | `<Thing>ListenerService` | |
| Application | `<Product>Application` | `SortedApplication` |
| Navigation | `<Feature>Navigation.kt` with `navigateTo<Feature>()` and `<feature>Screen()` ext funs (NiA) | `InboxNavigation.kt` |

**[Rec]** Avoid `Impl` suffix when a meaningful prefix exists (`Offline...`, `Retrofit...`); avoid `Manager`/`Helper`/`Util` catch-alls. For SQLCipher, name the factory `EncryptedDatabaseFactory`, not `DbHelper`.

### 1.7 Kotlin style and file rules

- **[Std]** Official Kotlin conventions: https://kotlinlang.org/docs/coding-conventions.html . Android flavor (4-space indent, 100-col limit, no wildcard imports, no tabs): https://developer.android.com/kotlin/style-guide (fetched).
- **[Std]** File naming: a file with a single top-level class is `ClassName.kt`; with several top-level declarations, use a descriptive PascalCase name (`Extensions.kt`; camelCase allowed if plural). Contents should focus on a single theme. Multiple small related classes per file are allowed (not strict one-class-per-file). (fetched)
- **[Std]** Functions camelCase verbs; constants `UPPER_SNAKE_CASE` (`const val`/deeply immutable top-level or `object`); backing property `_name`; no `mName`/`sName` prefixes. (fetched)
- **[Std]** Test functions may use underscores (`pop_emptyStack`), but **backtick names with spaces are discouraged** because unsupported on all Android platforms (androidTest). (fetched) **[Rec]** Use `methodName_condition_expectedResult` (or `whenX_thenY` camelCase) consistently; `@Test fun getMessages_emptyDb_returnsEmptyList()`.
- **[Rec]** Tooling: Spotless + ktlint (`ktlint_official` code style, or `android_studio` style to match the Android guide), Detekt for static analysis, `.editorconfig` shared with the IDE. ktlint docs: https://pinterest.github.io/ktlint/latest/rules/code-styles/ . NiA ships a `spotless/` directory with license header + ktlint config.

### 1.8 Compose naming

- **[Std]** `@Composable` functions returning `Unit` are PascalCase nouns (`NameTag`). Composables returning a value are camelCase like normal functions. https://developer.android.com/kotlin/style-guide (fetched); Compose API guidelines https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md
- **[Std]** `modifier: Modifier = Modifier` is the first optional parameter; state hoisting (`value`, `onValueChange`); events named `on<Event>`.
- **[Rec]** Previews: `@Preview` functions named `<Component>Preview`, private, in the same file; use a custom multi-preview annotation (`@PreviewLightDark`). Remember functions: `remember<Thing>State()`. Theme: `SortedTheme`; design-system components in `:core:designsystem` prefixed `Sorted` (`SortedButton`) mirroring NiA's `Nia*` prefix.

### 1.9 Resources

- **[Std]** Resource file names lowercase `snake_case`, `[a-z0-9_.]`. https://developer.android.com/guide/topics/resources/providing-resources
- **[Rec / widely used]** Prefix by type: drawables `ic_<name>` (icon, `ic_inbox_24dp`), `bg_<name>` (backgrounds/shapes), `img_<name>`, `ill_<name>` (illustrations); layouts (rare in Compose) `activity_*`, `fragment_*`; `strings.xml` keys `<feature>_<screen>_<element>` such as `inbox_empty_title`, `settings_privacy_toggle_label`; `a11y_` / `cd_` prefix for content descriptions (`cd_send_button`); plurals `inbox_unread_count`; colors in theme tokens, not raw `colors.xml` names. NiA keeps strings per-module (`feature/inbox/src/main/res/values/strings.xml`).
- **[Rec]** Per-module `resourcePrefix = "inbox_"` in library modules to avoid collisions (https://developer.android.com/reference/tools/gradle-api/current/com/android/build/api/dsl/LibraryExtension#resourcePrefix()).

### 1.10 Tests

- **[Std]** Source sets: `src/test` (JVM unit), `src/androidTest` (instrumented). Test class `<Subject>Test`; instrumented/integration `<Subject>IntegrationTest` per the style guide (fetched). **[Rec/NiA]** Hilt test doubles named `Test<Thing>` (`TestMessageRepository`) in `:core:testing`; fakes over mocks. Screenshot tests: `<Screen>ScreenshotTest`.

---

## 2. Python / FastAPI

### 2.1 Core conventions

- **[Std]** PEP 8: modules/packages lowercase `snake_case` (packages preferably short, no underscores); classes `CapWords`; functions/variables `snake_case`; constants `UPPER_SNAKE_CASE`; 4-space indent; 79 col default (projects commonly set 88/100 via Ruff). https://peps.python.org/pep-0008/#naming-conventions
- **[Std]** FastAPI "Bigger Applications": package `app/` with `main.py` (creates app, includes routers), `dependencies.py` (shared deps), `routers/<resource>.py` each exposing an `APIRouter`, `internal/`. Entry point declared in `pyproject.toml` as `[tool.fastapi] entrypoint = "app.main:app"`. https://fastapi.tiangolo.com/tutorial/bigger-applications/ (fetched). Testing: https://fastapi.tiangolo.com/tutorial/testing/
- **[Std]** Settings via `pydantic-settings` `BaseSettings`: https://fastapi.tiangolo.com/advanced/settings/ . Env var names are matched case-insensitively to field names; use an `env_prefix`.

### 2.2 `src/` layout and pyproject

- **[Std]** `src/` layout recommended by PyPA to avoid accidental imports from the CWD: https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/ . `pyproject.toml` `[project]` table spec: https://packaging.python.org/en/latest/specifications/pyproject-toml/ . uv projects/workspaces: https://docs.astral.sh/uv/concepts/projects/workspaces/ ; commit `uv.lock`, pin `requires-python = ">=3.12,<3.13"`, `.python-version`.
- **[Rec]** Distribution names kebab-case (`sorted-relay`, `sorted-evals`); import packages snake_case (`sorted_relay`, `sorted_evals`). Do not call the package just `app` (collides in workspaces); NiA-style FastAPI examples use `app/` but with two Python packages in one repo a unique name is safer. Update the entrypoint: `sorted_relay.main:app`.

### 2.3 Module roles (Rec, consistent with FastAPI docs and the "full-stack-fastapi-template" https://github.com/fastapi/full-stack-fastapi-template)

| Module | Role | Class/func naming |
|---|---|---|
| `main.py` | app factory, router include | `create_app()` |
| `config.py` / `settings.py` | `Settings(BaseSettings)`, `get_settings()` cached | `Settings` |
| `routers/<resource>.py` (alt: `api/v1/endpoints/`) | HTTP only, thin | `router = APIRouter(prefix="/v1/...")`, verbs `list_messages`, `create_draft` |
| `schemas/<resource>.py` | Pydantic request/response models | `DraftCreate`, `DraftRead`, `DraftUpdate` (`<Thing>Create/Read/Update`) |
| `models/` or `db/models.py` | ORM tables, if any | `DraftTable` or `Draft` (pick one; do not mix with schemas) |
| `services/<thing>.py` | business logic | `DraftService` or plain functions |
| `dependencies.py` / `deps.py` | `Depends` providers | `get_settings`, `get_current_device`, annotated aliases `SettingsDep = Annotated[Settings, Depends(get_settings)]` |
| `core/` | security, logging, errors | |

### 2.4 Tests

- **[Std]** pytest discovers `test_*.py` / `*_test.py`, classes `Test*`, functions `test_*`. https://docs.pytest.org/en/stable/explanation/goodpractices.html . **[Rec]** `tests/` mirrors the package (`tests/routers/test_drafts.py`), fixtures in `conftest.py`; use `TestClient`/`httpx.AsyncClient`. Test names `test_<unit>_<condition>_<expected>`.

### 2.5 Env vars

- **[Std/Rec]** `UPPER_SNAKE_CASE` (POSIX convention, https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html), namespaced by prefix: `SORTED_RELAY_DATABASE_URL`, `SORTED_RELAY_LOG_LEVEL`, `SORTED_RELAY_<PROVIDER>_API_KEY`. Provide `.env.example` (committed) and ignore `.env`. Never put secrets in the Android app or in the contracts.

### 2.6 Ruff / typing

- **[Rec]** Ruff (lint + format) in `pyproject.toml` `[tool.ruff]`, mypy or pyright strict for `sorted_relay`. Dev tools in `[dependency-groups] dev` (PEP 735, https://peps.python.org/pep-0735/), as uv supports.

---

## 3. Repo-level standard files

Community health files may live in repo root, `docs/`, or `.github/` (checked in that order); `FUNDING.yml` must be in `.github`; issue templates in `.github/ISSUE_TEMPLATE/`. https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file (fetched)

| File | Exact name / location | Notes and source |
|---|---|---|
| Readme | `README.md` (root; also per-package) | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes |
| License | `LICENSE` (or `LICENSE.md`) root | SPDX id in manifests; GitHub detects via licensee. https://spdx.org/licenses/ . **[Rec]** decide license early; private/proprietary repos use `LICENSE` stating "All rights reserved". |
| Security policy | `SECURITY.md` (root or `.github/`) | https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository |
| Contributing | `CONTRIBUTING.md` | |
| Code of conduct | `CODE_OF_CONDUCT.md` | Contributor Covenant https://www.contributor-covenant.org/ |
| Changelog | `CHANGELOG.md`, Keep a Changelog sections (Added/Changed/Deprecated/Removed/Fixed/Security), `## [Unreleased]` on top, ISO dates | https://keepachangelog.com/en/1.1.0/ |
| Code owners | `.github/CODEOWNERS` (also root or `docs/`); last matching pattern wins | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners |
| Editor config | `.editorconfig` | https://editorconfig.org/ |
| Git ignore | `.gitignore` (root, plus per-tool where needed) | https://git-scm.com/docs/gitignore |
| Git attributes | `.gitattributes` (`* text=auto eol=lf`, `*.jar binary`, lockfile `merge`/`linguist-generated`) | https://git-scm.com/docs/gitattributes |
| Pre-commit | `.pre-commit-config.yaml` | https://pre-commit.com/#plugins |
| Task runner | `Makefile` or `justfile` (**[Rec]** `justfile`; https://just.systems/man/en/) | targets: `setup`, `lint`, `test`, `contracts`, `android-build` |
| Workflows | `.github/workflows/<name>.yml` | https://docs.github.com/en/actions/writing-workflows/about-workflows |
| PR template | `.github/PULL_REQUEST_TEMPLATE.md` | https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository |
| Issue templates | `.github/ISSUE_TEMPLATE/bug_report.yml`, `feature_request.yml`, `config.yml` (issue forms) | https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository |
| Dependabot | `.github/dependabot.yml` (ecosystems: `gradle`, `uv`/`pip`, `github-actions`) | https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference |
| Renovate (alt) | `renovate.json` or `.github/renovate.json5` | https://docs.renovatebot.com/configuration-options/ . Pick **one** of Dependabot/Renovate. |
| ADRs | `docs/adr/NNNN-title-with-dashes.md`, zero-padded, never renumbered, status in front matter (proposed/accepted/superseded) | MADR template: https://adr.github.io/madr/ ; index https://adr.github.io/ |

**[Rec] workflow file names** (lowercase kebab-case, named by trigger/purpose): `android-ci.yml`, `relay-ci.yml`, `evals-ci.yml`, `contracts-ci.yml`, `release-android.yml`, `release-relay.yml`, `codeql.yml`, `docs.yml`. Use `paths:` filters so each stack's CI runs only when it changes; set the `name:` field to the same short title.

---

## 4. Git conventions

- **Branches [Rec]:** `<type>/<short-kebab-description>` with optional ticket: `feat/inbox-smart-reply`, `fix/relay-timeout`, `chore/bump-agp`, `docs/adr-0003`, `release/1.4.0`. Trunk-based: `main` always releasable; short-lived branches. Protect `main` (required CI, CODEOWNERS review).
- **[Std] Conventional Commits 1.0.0:** `<type>[optional scope][!]: <description>`; `feat` = MINOR, `fix` = PATCH, `BREAKING CHANGE:` footer or `!` = MAJOR; other types `build, chore, ci, docs, style, refactor, perf, test, revert`. https://www.conventionalcommits.org/en/v1.0.0/ (fetched). **[Rec]** scopes = module/area: `feat(feature-inbox):`, `fix(relay):`, `ci(android):`, `docs(adr):`, `feat(contracts)!:`. Enforce with commitlint or a PR-title check (squash merge).
- **[Std] SemVer 2.0.0:** `MAJOR.MINOR.PATCH[-prerelease][+build]`. https://semver.org/ . **[Rec]** Version the *deliverables* independently via path-prefixed tags: `android/v1.4.0`, `relay/v0.9.2`, `contracts/v1.2.0`, `evals/v0.3.0`. (Single product version `v1.4.0` is simpler if all ship together; choose one.)
- **Android `versionName`/`versionCode` [Std + Rec]:** `versionCode` is an integer that must increase with every Play upload, max 2,100,000,000. https://developer.android.com/studio/publish/versioning . **[Rec]** derive, never hand-edit: `versionCode = MAJOR*1_000_000 + MINOR*10_000 + PATCH*100 + build(0..99)` (1.4.2 build 3 -> 1_040_203). `versionName = "1.4.2"` (+ `-rc.1` for pre-releases outside Play). Alternative: CI run number. Compute in the `sorted.android.application` convention plugin from the git tag.
- **Releases [Rec]:** annotated, signed tags (`git tag -s`), GitHub Releases with generated notes (https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes), AAB attached, `CHANGELOG.md` section matching the tag. Automate with release-please (https://github.com/googleapis/release-please) which reads Conventional Commits and supports monorepo per-path releases.

---

## 5. API contracts

- **OpenAPI [Std]:** spec file `openapi.yaml` (or `.json`) recommended name by the spec itself; https://spec.openapis.org/oas/latest.html#document-structure . **[Rec]** `contracts/openapi/relay.v1.yaml` (service + major version), generated from FastAPI (`app.openapi()`) and committed; CI diffs it for breaking changes (e.g. oasdiff). `operationId` = `snake_case` verb_noun (`create_draft`), stable because Kotlin client codegen derives method names from it. Schema names PascalCase (`DraftRead`).
- **Versioned endpoints [Rec/convention]:** major version in the URL path, `/v1/drafts`; additive changes stay in v1; breaking => `/v2`. Guides: https://cloud.google.com/apis/design/versioning , https://learn.microsoft.com/azure/architecture/best-practices/api-design . Plural lowercase nouns, kebab-case multiword paths, JSON bodies `snake_case` fields (matches Python; Kotlin serializers map via `@SerialName`) or `camelCase` - **pick one and record it in an ADR**. Errors: RFC 9457 Problem Details https://www.rfc-editor.org/rfc/rfc9457 .
- **JSON Schema [Std]:** draft 2020-12 https://json-schema.org/draft/2020-12/json-schema-core ; `$schema` declares dialect; `$id` is an absolute URI identifying the schema (base for `$ref`). https://json-schema.org/understanding-json-schema/structuring#id . **[Rec]** files `contracts/schemas/<name>.schema.json` (the `.schema.json` suffix is the common editor/tooling convention, https://www.schemastore.org/), kebab or snake names matching the type: `agent-action.schema.json`. `$id`: `https://schemas.sorted.app/v1/agent-action.schema.json` (stable, versioned in path; must not need to be resolvable, but resolvable is nicer; if no domain owned use `urn:sorted-circuit:schema:agent-action:v1`). Property names follow the same case choice as the API. Add `$defs` for shared types; validate fixtures in `contracts/examples/` in CI on both Kotlin and Python sides.
- **[Rec]** Contracts are the source of truth: relay Pydantic models and the Kotlin client are generated or validated against them; contract changes need CODEOWNERS approval from both stacks.

---

## 6. Recommended monorepo tree (depth 4)

```
sorted-circuit/
├── README.md                          # what/why, quick start, links to docs/
├── LICENSE
├── SECURITY.md                        # vuln reporting path
├── CONTRIBUTING.md                    # workflow, commit/branch rules, dev setup
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md                       # Keep a Changelog; per-component sections or per-dir files
├── justfile                           # one-command tasks: setup/lint/test/contracts
├── .editorconfig                      # indent/EOL/charset shared by Kotlin + Python + YAML
├── .gitignore
├── .gitattributes                     # eol=lf, binary + generated markers
├── .pre-commit-config.yaml            # ruff, ktlint/spotless hook, gitleaks, yaml/json lint
├── .github/
│   ├── CODEOWNERS                     # per-path required reviewers
│   ├── dependabot.yml                 # gradle, uv, github-actions updates
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── feature_request.yml
│   │   └── config.yml                 # disables blank issues, links to Discussions
│   └── workflows/
│       ├── android-ci.yml             # build, lint, unit tests (paths: android/**)
│       ├── relay-ci.yml               # ruff, mypy, pytest (paths: relay/**)
│       ├── evals-ci.yml
│       ├── contracts-ci.yml           # schema validate + breaking-change diff
│       ├── release-android.yml        # signed AAB on android/v* tag
│       ├── release-relay.yml          # container build/deploy on relay/v* tag
│       └── codeql.yml
├── android/
│   ├── settings.gradle.kts            # include(":app", ":core:*", ...)
│   ├── build.gradle.kts
│   ├── gradle.properties
│   ├── gradle/
│   │   ├── libs.versions.toml         # version catalog (single source of versions)
│   │   └── wrapper/
│   ├── build-logic/
│   │   ├── settings.gradle.kts
│   │   └── convention/                # AndroidApplication/Library/Feature/Hilt/Room plugins
│   ├── app/                           # :app - Application, MainActivity, nav graph, DI wiring
│   │   └── src/                       # main, debug, test, androidTest
│   ├── core/
│   │   ├── model/                     # pure Kotlin domain models
│   │   ├── common/                    # dispatchers, Result, utils
│   │   ├── data/                      # repositories (offline-first)
│   │   ├── database/                  # Room + SQLCipher, DAOs, entities
│   │   ├── network/                   # relay client from OpenAPI
│   │   ├── datastore/
│   │   ├── designsystem/              # SortedTheme + components
│   │   ├── ui/                        # shared composables
│   │   └── testing/                   # fakes, rules, Hilt test app
│   ├── feature/
│   │   ├── inbox/                     # screen, ViewModel, navigation
│   │   ├── onboarding/
│   │   └── settings/
│   ├── agent/
│   │   ├── core/                      # agent loop, planner interfaces
│   │   └── tools/                     # tool implementations
│   ├── safety/
│   │   ├── policy/                    # allow/deny/confirm rules
│   │   └── redaction/                 # PII redaction
│   ├── integrations/
│   │   ├── gmail/
│   │   └── calendar/
│   ├── lint/                          # custom lint rules (dependency direction)
│   ├── spotless/                      # ktlint/license-header config
│   └── benchmarks/                    # Macrobenchmark / baseline profiles
├── relay/
│   ├── pyproject.toml                 # [project] sorted-relay, [tool.fastapi] entrypoint, ruff, pytest
│   ├── uv.lock
│   ├── .python-version                # 3.12
│   ├── Dockerfile
│   ├── .env.example
│   ├── src/
│   │   └── sorted_relay/
│   │       ├── main.py                # create_app(), include routers
│   │       ├── config.py              # Settings (SORTED_RELAY_*)
│   │       ├── dependencies.py
│   │       ├── routers/               # one APIRouter per resource, prefix /v1
│   │       ├── schemas/               # Pydantic *Create/*Read
│   │       ├── services/              # business logic
│   │       └── core/                  # logging, security, errors
│   └── tests/
│       ├── conftest.py
│       ├── routers/
│       └── services/
├── evals/
│   ├── pyproject.toml                 # sorted-evals
│   ├── uv.lock
│   ├── src/
│   │   └── sorted_evals/              # runners, graders, metrics
│   ├── datasets/                      # versioned eval cases (jsonl) - large files via LFS
│   └── tests/
├── contracts/
│   ├── README.md                      # ownership + change process
│   ├── openapi/
│   │   └── relay.v1.yaml              # generated from FastAPI, committed
│   ├── schemas/
│   │   └── agent-action.schema.json   # $id https://schemas.<domain>/v1/...
│   └── examples/                      # valid/invalid fixtures validated in CI
├── docs/
│   ├── README.md                      # docs index
│   ├── adr/
│   │   ├── 0000-use-madr.md           # template adoption
│   │   └── 0001-record-architecture-decisions.md
│   ├── architecture/                  # diagrams, module graph
│   ├── runbooks/                      # release, key rotation, incident
│   ├── research/                      # this folder (NN-topic.md)
│   └── security/                      # threat model, data-flow
├── tools/
│   └── scripts/                       # gen-contracts, bump-version, versionCode calc
└── .tool-versions                     # optional: pin java, python, uv, just
```

---

## 7. Naming cheat sheet

| Item | Convention | Example |
|---|---|---|
| Android applicationId / namespace | reverse-domain, lowercase, explicit, immutable | `app.sorted.android` |
| Kotlin package | lowercase, no underscores | `app.sorted.android.feature.inbox` |
| Gradle module | colon path, kebab-case | `:core:data`, `:feature:smart-reply` |
| Convention plugin id / class | `sorted.android.library` / `AndroidLibraryConventionPlugin` | |
| Kotlin file | `ClassName.kt` or descriptive PascalCase | `InboxViewModel.kt`, `Extensions.kt` |
| Class | PascalCase + role suffix | `InboxViewModel`, `MessageDao`, `MessageEntity` |
| Hilt module | `<Area>Module` | `DatabaseModule` |
| Composable (Unit) | PascalCase noun | `InboxScreen`, `SortedButton` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Test class / method | `<Subject>Test` / `fn_condition_expected` | `MessageDaoTest.insert_duplicate_replaces` |
| Android resource | snake_case, type prefix | `ic_inbox_24dp`, `bg_card`, `inbox_empty_title` |
| Python dist / import pkg | kebab / snake | `sorted-relay` / `sorted_relay` |
| Python module, function | snake_case | `drafts.py`, `create_draft()` |
| Python class / Pydantic schema | CapWords, `Create/Read/Update` | `DraftRead` |
| Python test | `test_*.py`, `test_*` | `test_drafts.py::test_create_draft_ok` |
| Env var | `SORTED_RELAY_UPPER_SNAKE` | `SORTED_RELAY_DATABASE_URL` |
| API path | `/v1/` + plural kebab nouns | `/v1/draft-replies` |
| OpenAPI file / operationId | `<service>.v<N>.yaml` / `verb_noun` | `relay.v1.yaml`, `create_draft` |
| JSON Schema file / `$id` | `<name>.schema.json` / versioned absolute URI | `agent-action.schema.json` |
| Branch | `<type>/<kebab-desc>` | `feat/inbox-smart-reply` |
| Commit | Conventional Commits | `fix(relay): handle expired token` |
| Tag | `<component>/vMAJOR.MINOR.PATCH` | `android/v1.4.0` |
| versionCode | derived integer | `1_040_203` |
| Workflow file | kebab-case `<scope>-<purpose>.yml` | `relay-ci.yml` |
| ADR | `docs/adr/NNNN-kebab-title.md` | `0003-use-sqlcipher.md` |

---

## 8. Open decisions to record as ADRs

1. App id root (section 1.1) - blocking, irreversible after first upload.
2. JSON field casing (`snake_case` vs `camelCase`) across contracts.
3. Single product version vs per-component tags.
4. Dependabot vs Renovate; justfile vs Makefile.
5. Directory root: top-level `android/`, `relay/` (as drawn) vs flat `app/`, `core/` at root (closer to literal NiA).
6. License choice (affects `LICENSE` and SPDX headers).
