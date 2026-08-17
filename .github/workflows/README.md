# CI

Continuous integration for neon. Two workflows, no secrets, no repo-specific
setup: fork PRs build out of the box.

## What runs when

| Workflow | Trigger | Jobs |
| --- | --- | --- |
| `pr.yml` | every pull request | `build-pr`: Android Lint (zero errors allowed; default `foss` variant plus `lintGmsDebug`, so both flavors' sources are covered) + `assembleDebug` for both flavors (`gms`, `foss`) |
| `master.yml` | push to `master`, manual dispatch | `build-master`: same lint + build; `dependency-graph`: submits the full dependency graph so Dependabot alerts stay accurate |

`build-pr` is the merge gate. It publishes two artifacts per run:

- `lint-reports`: every module's `lint-results-*` HTML/XML/TXT reports
  (uploaded even when the build fails). Lint warnings are not gated; only
  errors fail the check.
- `debug-apks`: `app-gms-debug.apk` and `app-foss-debug.apk`. Note: CI
  builds have no Firebase config (`google-services.json` is gitignored;
  `missingGoogleServicesStrategy = WARN` in `app/build.gradle.kts` lets the
  build succeed without it), so push does not work in the CI-built gms APK.
  The foss APK is fully functional (UnifiedPush needs no build-time config).
  The gms APK also bakes the placeholder `RELAY_BASE_URL`
  (no `secrets.properties` in CI). Treat both as build evidence, not release
  candidates.

## Reproducing the check locally

```sh
./gradlew lint lintGmsDebug assembleDebug
```

Note that plain `./gradlew lint` only lints the default variant (`foss`,
alphabetically first) plus the unflavored modules; `lintGmsDebug` adds
`app/src/gms` and `feature/notifications/src/gms`.

JDK 17 is enough to launch; the committed
`gradle/gradle-daemon-jvm.properties` provisions the JVM the daemon needs.
No `google-services.json` required for a debug build (gms push testing needs
a real one, gitignored, at `app/src/gms/google-services.json`).

## How a change reaches users

```mermaid
flowchart TD
    dev["feature branch<br/>(or Renovate PR, planned)"] -->|commit, push| pr["open PR to master"]

    subgraph prwf["PR workflow"]
        buildpr["job: build-pr (required check)<br/>lint (0 errors gate) + assembleDebug<br/>artifacts: lint-reports, debug-apks<br/>[planned: detekt or ktlint, lint baseline]"]
    end

    pr --> buildpr
    buildpr -->|green check + human review| merge["merge PR = push to master"]

    subgraph mwf["Master workflow"]
        buildmaster["job: build-master<br/>same lint + build"]
        depgraph["job: dependency-graph<br/>submits full dependency graph"]
    end

    merge --> buildmaster
    merge --> depgraph
    depgraph --> alerts["Dependabot alerts"]

    buildmaster -->|maintainer decides to release| tag["tag vX.Y.Z"]

    subgraph rwf["Release workflow [planned, blocked on tests]"]
        release["signed release build<br/>upload to Play internal track"]
    end

    tag --> release
    release --> internal["Play internal track"]
    internal -->|manual promote| prod["Play production"]
    prod --> users["users"]
```

Until release automation lands, the path from `master` to Google Play is a
manual release build and Play Console upload by the maintainer; CI's role
ends at a verified `master` and a fresh dependency graph.

## Conventions

- Every action is pinned to a full commit SHA with a version comment.
- `permissions:` are declared per job and minimal; the PR workflow never
  gets more than `contents: read`.
- JDK 17 (Temurin) via setup-java; Android SDK comes preinstalled on the
  `ubuntu-latest` image.
- No test jobs yet: the repo has no test sources. A vacuously green test
  job would be worse than none.
