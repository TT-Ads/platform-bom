# AdPilot Service Template

This document is the canonical layout for a new AdPilot service. Stamp a new
service (`<svc>`) by copying this structure and swapping the `<svc>` token —
do not invent a different shape per service.

## Parent and registry

The root `pom.xml` of a service names `platform-parent` by a literal, published
version and declares the registry it comes from. No `settings.xml` repository
entry is needed anywhere — a POM's own `<repositories>` block resolves its
parent on Maven 3.9 (verified). Only the credential lives in `settings.xml`;
see the README of `platform-bom`.

```xml
<parent>
  <groupId>io.github.ttads</groupId>
  <artifactId>platform-parent</artifactId>
  <version>0.1.3</version> <!-- a v* tag of TT-Ads/platform-bom; bump in its own PR -->
  <relativePath/>
</parent>

<groupId>io.github.ttads</groupId>
<artifactId><svc>-parent</artifactId> <!-- not <svc>: a module carries that name -->
<version>0.1.0-SNAPSHOT</version>
<packaging>pom</packaging>

<repositories>
  <repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/tt-ads/platform-bom</url>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
</repositories>
```

The reactor's own artifactId is `<svc>-parent`: Maven refuses an aggregator
and a submodule sharing `groupId:artifactId`, and the `<svc>-service` module
already takes the bare name.

Commit `.mvn/ci-settings.xml` (a credential *template*, never a credential):

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">
  <servers>
    <server>
      <id>github</id>
      <username>${env.GITHUB_ACTOR}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
  </servers>
</settings>
```

CI and Docker builds pass `-s .mvn/ci-settings.xml` with the two variables
set; a laptop keeps the same `<server>` in `~/.m2/settings.xml` instead.

## Module layout

Every service is a 5-module Maven reactor, parented by `platform-parent`.
Modules **must** be listed in the parent's `<modules>` in this exact
(dependency) order:

```xml
<modules>
  <module><svc>-shared</module>
  <module><svc>-entity</module>
  <module><svc>-service</module>
  <module><svc>-security</module>
  <module><svc>-api</module>
</modules>
```

## Dependency graph

```
<svc>-shared   (no Spring/JPA deps — DTOs + event payloads only)
     ^
<svc>-entity   (JPA entities; depends on shared)
     ^
<svc>-service  (services, repositories, exceptions; depends on entity — and
                 transitively shared)
     ^
<svc>-security (JWT / resource-server mechanisms; depends on service — and
                 transitively entity, shared)
     ^
<svc>-api      (Boot application; depends explicitly on service + entity +
                 security — this trio is the one deliberate exception to the
                 no-redundant-sibling-deps rule below)
```

Rule: **do not redeclare a dependency you already get transitively.**
`<svc>-security` does not redeclare `<svc>-entity` (it arrives via
`<svc>-service`). The single exception is `<svc>-api`, which declares all four
siblings (`service`, `entity`, `security`, `shared`) explicitly even though
`entity` and `shared` also arrive transitively — the API module uses types
from each directly (entities in mappers, DTOs in controllers), and declaring
what it uses keeps its `pom.xml` self-documenting about what it assembles.
(`<svc>-service` declaring `<svc>-shared` is NOT redundant — `entity` does not
depend on `shared`, and the service layer serializes event payloads from it.)

## Packaging plugin

Only `<svc>-api` applies the `spring-boot-maven-plugin` `repackage` execution
(`platform-parent` pins the plugin's version but binds no execution — see
`platform-parent/pom.xml`). No other module produces an executable jar.

**The repackage execution MUST set `<classifier>exec</classifier>`.** Without
it, `repackage` replaces `target/<finalName>.jar` in place with the executable
(nested `BOOT-INF/classes/**`) jar — but Failsafe substitutes that same
artifact path for `target/classes` when it builds the forked test JVM's
classpath, and a plain classloader cannot see classes nested inside
`BOOT-INF/`. Any `@SpringBootTest(classes = ...Application.class)`
integration test then fails to bootstrap with `IllegalStateException: Failed
to find merged annotation for @BootstrapWith(...)` — Spring silently can't
resolve the application class literal and drops `@SpringBootTest`'s
meta-annotations rather than erroring clearly. With the classifier,
`target/app.jar` stays the plain, classes-mirroring primary artifact (safe
for Failsafe) and the runnable jar is attached separately as
`target/app-exec.jar` — **that's the one to run** (`java -jar
identity-api/target/app-exec.jar`, not `app.jar`).

```xml
<build>
  <finalName>app</finalName>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
      <executions>
        <execution>
          <goals><goal>repackage</goal></goals>
          <configuration>
            <classifier>exec</classifier>
          </configuration>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

## Method-security parameter names

If a service uses `@PreAuthorize` with a named-parameter SpEL reference (e.g.
`@PreAuthorize("@orgAuth.hasRole(#orgId, 'ADMIN')")`), `platform-parent`'s
compiler plugin already sets `<parameters>true</parameters>` (required since
Spring Framework 6.1 removed bytecode-debug-info-based parameter name
discovery — without it, `#orgId` silently resolves to `null` and every such
check fails closed for every caller, with no error at compile or boot time).
No per-service action needed; this is documented here because the failure
mode is silent and easy to mistake for "the annotation just doesn't work
here" during debugging — write an end-to-end test asserting a legitimately
privileged caller *succeeds*, not only that an under-privileged one is
denied, or a fail-closed bug like this reads identical to a passing test
suite.

## Packages

Base package: `io.github.ttads.<svc>`. Sub-packages:

```
io.github.ttads.<svc>.api            # <svc>-api: Boot app, SecurityConfig, OpenApiConfig
io.github.ttads.<svc>.api.v1.controllers
io.github.ttads.<svc>.api.v1.mappers # MapStruct mappers only, no hand-mapping
io.github.ttads.<svc>.services       # <svc>-service
io.github.ttads.<svc>.repositories   # <svc>-service
io.github.ttads.<svc>.exceptions     # <svc>-service
io.github.ttads.<svc>.entities       # <svc>-entity
io.github.ttads.<svc>.shared         # <svc>-shared: DTOs + event payloads
io.github.ttads.<svc>.security       # <svc>-security
```

## Entity conventions

Every JPA entity in `<svc>-entity` follows this annotation stack, no
exceptions without a documented reason:

```java
@Getter
@Setter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor
@Builder
@Entity
@Table(name = "…")
public class Widget {

    @Id
    @UuidGenerator(style = UuidGenerator.Style.TIME)
    private UUID id;

    @Enumerated(EnumType.STRING)
    private WidgetStatus status;

    @JdbcTypeCode(SqlTypes.JSON)
    private Map<String, Object> metadata; // JSONB column

    @CreationTimestamp
    private Instant createdAt;

    @UpdateTimestamp
    private Instant updatedAt;

    @Version
    private Long version; // only on aggregates a user can mutate concurrently
}
```

- IDs: `UUID`, generated with `@UuidGenerator(style = UuidGenerator.Style.TIME)`
  (time-ordered, index-friendly).
- Enums: always `@Enumerated(EnumType.STRING)` — never ORDINAL.
- Semi-structured data: `@JdbcTypeCode(SqlTypes.JSON)` mapped to a `jsonb`
  column.
- Auditing: every table has `created_at` / `updated_at`, populated via
  Hibernate's `@CreationTimestamp` / `@UpdateTimestamp` (or a shared
  `@EntityListeners(AuditingEntityListener.class)` base, per service
  convention).
- Optimistic locking: `@Version` only on aggregates that users can mutate
  concurrently (e.g. an `Organization` or `AppUser`, not an immutable event
  record).

## API conventions

- Every endpoint lives under `/api/v1/...`.
- Controllers: `io.github.ttads.<svc>.api.v1.controllers`.
- DTO <-> entity mapping: MapStruct only (`io.github.ttads.<svc>.api.v1.mappers`),
  never hand-written mapping code.
- Errors: a single `GlobalExceptionHandler` per service returns RFC 7807
  `application/problem+json` bodies.
- Docs: springdoc-openapi is wired per service (`<svc>-api`), not shared
  centrally — each service publishes its own OpenAPI document.

## Persistence

- Flyway migrations live per-service under `<svc>-api/src/main/resources/db/migration`
  (or wherever the service's Boot app owns its `DataSource`).
- Row-Level Security (RLS) policies are applied on every tenant-scoped table.
- Where a service produces domain events, it uses the transactional outbox
  pattern (an `outbox` table written in the same transaction as the
  business change, drained by a poller) rather than dual-writing to the
  database and a broker.

## Testing

- JUnit 5 only, everywhere — no JUnit 4, no vintage engine.
- Unit tests (`*Test.java`) run under Surefire (`mvn test`).
- Integration tests (`*IT.java`) run under Failsafe (`mvn verify`), backed by
  Testcontainers (Postgres, Keycloak, etc. as needed).
- `@Disabled` is never committed without a comment linking the tracking
  issue/reason.

## Versioning policy

- Breaking changes to a published API are introduced as `/api/v2/...`
  alongside the existing `/api/v1/...` — the old version is never mutated
  in place.
- The deprecated version responds with a `Deprecation` header and a
  documented sunset date before removal.

## Continuous integration

Every service runs the one reusable workflow published from `TT-Ads/.github`
and commits only this caller (`.github/workflows/ci.yml`):

```yaml
name: ci
on:
  pull_request:
    # A release-please PR changes only these files: it needs no verify, and GitHub would hold the bot-opened run for approval.
    paths-ignore: [CHANGELOG.md, version.txt, .release-please-manifest.json]
  push:
    branches: [main]
# A called workflow can only narrow the caller's GITHUB_TOKEN permissions, never raise them,
# so the caller grants what maven-service-ci v2 needs; each of its jobs narrows this again.
permissions:
  contents: write        # release-please: release commits, tags, releases
  issues: write          # release-please: the autorelease labels
  pull-requests: write   # release-please: the release PR
  packages: write        # GHCR push; publish-shared to GitHub Packages
jobs:
  ci:
    uses: TT-Ads/.github/.github/workflows/maven-service-ci.yml@v2.0.1
    with:
      image-name: <svc>
      api-module: <svc>-api
      shared-module: <svc>-shared   # only if the service publishes a -shared module
    secrets: inherit
```

Releases are made by release-please, so each service also commits two small files at its root:

`release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/v17.11.2/schemas/config.json",
  "release-type": "simple",
  "bootstrap-sha": "<main head when the service adopts this>",
  "include-component-in-tag": false,
  "bump-minor-pre-major": true,
  "packages": { ".": {} }
}
```

`.release-please-manifest.json`:

```json
{ ".": "0.1.0" }
```

The adoption commit carries the footer `Release-As: 0.2.0` in its body (the only commit after `bootstrap-sha`
is a `ci:`, which alone would open no release PR). Later versions come from conventional-commit titles
(`feat:`, `fix:`, `feat!:`); nobody pushes a `v*` tag by hand, because a hand-made tag collides with release-please.

The reusable workflow (`TT-Ads/.github` `docs/ci-and-versioning/RELEASES.md` is its contract):

- on a pull request, checks out, sets up Java 21 with a Maven cache and the `github` server credentials from the
  caller's own `GITHUB_TOKEN`, and runs `mvn -B verify` (Surefire unit tests, then Failsafe Testcontainers
  integration tests; a Docker daemon is available on the runner);
- on a push to `main`, only runs release-please: no `verify` and no image. It opens or updates the release PR
  "chore(main): release X.Y.Z";
- when that release PR is merged, release-please tags `vX.Y.Z`, and the same run builds the image
  (`ghcr.io/tt-ads/<svc>:X.Y.Z` and `sha-<commit>`; `:X.Y` only if it is the newest release of its minor, `:latest`
  only if it is the newest final release), appends the image reference and digest to the GitHub release notes,
  and publishes `<svc>-shared` at X.Y.Z when `shared-module` is set.

Pin the workflow by its immutable tag (`@v2.0.1`); there is no moving `@v2`, and never `@main`.

## Release publishing

A release (a merged release-please PR, which tags `vX.Y.Z`) publishes `<svc>-shared` (and the reactor root it inherits from) to **this service repository's own**
Maven registry, `maven.pkg.github.com/tt-ads/<repo>` (not platform-bom's), at the release's version. That needs the
POMs to take their version from `${revision}`.

Root `pom.xml`:

```xml
<artifactId><svc>-parent</artifactId>
<version>${revision}</version>
<properties>
  <!-- REQUIRED, never remove: without it the reactor inherits platform-parent's own
       <revision>0.0.0-SNAPSHOT</revision>, so a local build silently becomes 0.0.0-SNAPSHOT.
       CI passes -Drevision=<release version>. -->
  <revision>0.1.0-SNAPSHOT</revision>
  <flatten-maven-plugin.version>1.7.3</flatten-maven-plugin.version>
</properties>
<build>
  <plugins>
    <!-- platform-parent's own flatten is inherited=false, so each service declares one: it bakes
         the resolved ${revision} into every installed/deployed POM. -->
    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>flatten-maven-plugin</artifactId>
      <version>${flatten-maven-plugin.version}</version>
      <configuration>
        <updatePomFile>true</updatePomFile>
        <flattenMode>resolveCiFriendliesOnly</flattenMode>
      </configuration>
      <executions>
        <execution><id>flatten</id><phase>process-resources</phase><goals><goal>flatten</goal></goals></execution>
        <execution><id>flatten-clean</id><phase>clean</phase><goals><goal>clean</goal></goals></execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

Every module: `<parent><version>${revision}</version></parent>`, no `<version>` of its own, and sibling
dependencies via `${project.version}` (never a hard-coded `0.1.0-SNAPSHOT`). Add `.flattened-pom.xml` to
`.gitignore` and `.dockerignore`. No `distributionManagement` and no `maven.deploy.skip`: the workflow passes the
registry URL and deploys the reactor root (`-N`) and then `-pl <svc>-shared`.

The caller from "Continuous integration" sets `shared-module: <svc>-shared`. Before
publishing, the workflow checks that
`mvn -Drevision=<version> -pl <svc>-shared help:evaluate -Dexpression=project.version -DforceStdout` prints the
release's version, so a service without `${revision}` fails instead of publishing a SNAPSHOT. Dry run locally:

```bash
mvn -B -Drevision=0.2.0 -pl <svc>-shared -am deploy -DskipTests \
  -DaltDeploymentRepository=local::file:$PWD/target/release-repo
```

The workflow deploys the reactor root (`-N`) and then the module (`-pl`), and treats a `409` from the registry as
"already published" only after checking that every expected file is there, so re-running a release run finishes a
half-done publish. Publishing a version by hand against the registry fails with `409`. A private service's package can be read by another repo only
with a classic PAT with `read:packages`, not by that repo's `GITHUB_TOKEN`.

## Dependabot

Each service keeps `platform-parent` current with `.github/dependabot.yml` (read from the default branch). The
registry needs a classic PAT with `read:packages` as org **Dependabot** secrets `PACKAGES_READ_USER` and
`PACKAGES_READ_TOKEN`:

```yaml
version: 2
registries:
  platform-bom:
    type: maven-repository
    url: https://maven.pkg.github.com/tt-ads/platform-bom
    username: ${{secrets.PACKAGES_READ_USER}}
    password: ${{secrets.PACKAGES_READ_TOKEN}}
updates:
  - package-ecosystem: maven
    directory: /
    registries:
      - platform-bom
    schedule:
      interval: daily
    allow:
      - dependency-name: io.github.ttads:platform-parent
    open-pull-requests-limit: 2
    commit-message:
      prefix: build
    labels:
      - dependencies
```

`allow` limits it to the parent; other bumps belong to platform-bom. A series bump (0.1 → 0.2) is proposed like
any version and is breaking at `0.x`; its CI result is the signal.

## Docker

The build context is the service repository itself — never a parent
directory. The parent POM comes from the registry, and the registry token
enters the build as a BuildKit secret (an `ARG` would be recorded in the
image history):

```dockerfile
# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-21@sha256:99e61abcff91a9b1333463bd8451fb18495d6eba9250ac66a338b518f8278320 AS builder
WORKDIR /build
ARG GITHUB_ACTOR=docker-build
COPY .mvn/ci-settings.xml .mvn/ci-settings.xml
COPY pom.xml .
COPY <svc>-shared/pom.xml <svc>-shared/
COPY <svc>-entity/pom.xml <svc>-entity/
COPY <svc>-service/pom.xml <svc>-service/
COPY <svc>-security/pom.xml <svc>-security/
COPY <svc>-api/pom.xml <svc>-api/
RUN --mount=type=secret,id=gh_token,env=GITHUB_TOKEN \
    mvn -B -s .mvn/ci-settings.xml -pl <svc>-api -am dependency:go-offline
COPY <svc>-shared/src <svc>-shared/src
COPY <svc>-entity/src <svc>-entity/src
COPY <svc>-service/src <svc>-service/src
COPY <svc>-security/src <svc>-security/src
COPY <svc>-api/src <svc>-api/src
RUN --mount=type=secret,id=gh_token,env=GITHUB_TOKEN \
    mvn -B -s .mvn/ci-settings.xml -pl <svc>-api -am clean package -DskipTests

FROM eclipse-temurin:21-jre-jammy@sha256:1eac8b8fee11ca7d6725a48bc5d41992ed1561504ebae25490d2d062847e8269
# ... unprivileged user, HEALTHCHECK on /actuator/health, `exec java` entrypoint
COPY --from=builder /build/<svc>-api/target/app-exec.jar /app.jar
```

### Pinned base images and reproducible jars

Both `FROM` lines carry a digest (`tag@sha256:...`, the multi-arch index digest, so amd64 and arm64 hosts
resolve the same pin). Every service uses the same two digests, recorded here as the single source of truth:

| Stage | Image | Digest (pinned 2026-11-06) |
| --- | --- | --- |
| build | `maven:3.9-eclipse-temurin-21` | `sha256:99e61abcff91a9b1333463bd8451fb18495d6eba9250ac66a338b518f8278320` |
| runtime | `eclipse-temurin:21-jre-jammy` | `sha256:1eac8b8fee11ca7d6725a48bc5d41992ed1561504ebae25490d2d062847e8269` |

The tag stays in the line for readers; Docker ignores it once a digest is present. Without the digest, an upstream
republish of the tag changed the api-gateway image between two builds of the same commit (D-73).

The jar is made reproducible by `project.build.outputTimestamp`, set in `platform-parent` (version after 0.1.3):
services inherit it and need no setting of their own. Together the two give one image digest per commit, as far as
the layers the Dockerfile controls go (the runtime stage's `apt-get install curl` still follows the Ubuntu mirrors).

**Bumping:** digests move only on purpose. Each service's `.github/dependabot.yml` gets a second entry,
`package-ecosystem: docker` on `/`, which proposes a PR when the tag's digest changes; bump all services to the
same pair and update the table above in the same round. Renovate users: `pinDigests: true` does the same.

**Proof (api-gateway, omen, 2026-11-06):** two `--no-cache` builds with the pinned bases and the timestamp set gave a
byte-identical jar. Layer mtimes (`useradd`, `WORKDIR`) and the BuildKit provenance attestation still carry the build
time, so for an identical digest build with

```sh
SOURCE_DATE_EPOCH=1767225600 docker buildx build --provenance=false --sbom=false \
  --secret id=gh_token,env=GITHUB_TOKEN \
  --output type=docker,name=<svc>:ci,rewrite-timestamp=true .
```

Both builds produced `sha256:79b94966b84834bbd91f3c9789dee9695e630723b6ddadc288cfa76789df700e`. Known residue:
`/etc/shadow` records the day `useradd` ran (days since epoch), so builds on different days differ until that
layer is made deterministic; `apt-get install curl` follows the mirrors.

Build it with `docker build --secret id=gh_token,env=GITHUB_TOKEN .`, or from
`docker-compose.yml` with:

```yaml
services:
  <svc>-api:
    build:
      context: .
      secrets: [gh_token]
secrets:
  gh_token:
    environment: GITHUB_TOKEN
```

In GitHub Actions, `docker/build-push-action` takes the same secret through
its `secrets:` input (`gh_token=${{ secrets.GITHUB_TOKEN }}`).

## Local setup

A fresh machine needs two things before `mvn` or `docker compose build`
works: a token with `read:packages`, and the `github` server entry in
`~/.m2/settings.xml`. Each service ships `scripts/dev-setup.sh` (Git Bash
compatible) that checks `GITHUB_TOKEN` is set (taking it from `gh auth token`
after `gh auth refresh -s read:packages` when the CLI is present), merges the
`<server>` entry into `~/.m2/settings.xml` without clobbering existing
entries, and proves parent resolution with `mvn -q help:effective-pom` so the
first failure is a one-line message rather than a 40-line
`Non-resolvable parent POM`. Someone who only *runs* services needs no Java
at all: `docker login ghcr.io` with the same token, then `docker compose up`
against the image CI pushed.
