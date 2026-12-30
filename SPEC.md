# cibuild Pipeline Specification

## 1. Overview

cibuild is a CLI tool for defining and running CI/CD pipelines locally and in CI environments. Supports iOS (Xcode) and Android (Gradle) builds.

## 2. Getting Started

**IMPORTANT — for AI agents / automated scripts:**

NEVER manually create `.ci/` directories, pipeline YAML files, or `.gitignore` entries. Always use the `ci` CLI. Even if the user asks for "just a simple pipeline" or "only a hello world script," you MUST still follow the steps below. The CLI scaffolds the project, validates dependencies, and sets up secrets that manual file creation will miss.

**Every task involving cibuild pipelines follows this sequence — no exceptions:**

```bash
# Step 1: Verify the CLI is installed
ci --version

# Step 2: Initialize (from the project root — the directory with .xcodeproj, build.gradle, etc.)
# Skip this step ONLY if .ci/pipelines/cibuild.yml already exists.
ci init --create

# Step 3: Customize the generated pipeline to match the user's request
# Edit .ci/pipelines/cibuild.yml to ADD new workflows for the user's needs.
# The generated workflows (primary, pull-request, release) are the project's
# real CI pipelines — NEVER delete or replace them. Add new workflows alongside them.
# Use Section 3 (step ordering), Section 5 (step catalog), and Section 6 (examples).

# Step 4: Validate
ci validate .ci/pipelines/cibuild.yml -w <workflow-name>

# Step 5: Run (if the user asked to run)
ci run .ci/pipelines/cibuild.yml -w <workflow-name>
```

**Why Step 2 always comes first:** `ci init --create` generates the project's real build/test/release pipelines based on the detected platform. These are the workflows the project needs for CI/CD. Any user request (e.g. "add a hello world step," "create a lint workflow," "add a nightly build") should be added as a NEW workflow alongside the generated ones in Step 3.

`ci init --create` is fully non-interactive — it auto-detects the platform (iOS/Android), picks recommended defaults for all build settings, and auto-collects secrets (keystores, certificates, google-services.json, etc.) from disk. Zero prompts.

**The Java in a generated Android or KMM pipeline** is the one the project states. The first of these that states one decides: `gradle/gradle-daemon-jvm.properties`, the Java its GitHub workflows that run on a push or a pull request set up, `.java-version`, `.sdkmanrc`. It is written as it is, unless it cannot be used. Then it is the next higher one of 8, 11, 17, 21 and 25 that fits and that the Gradle wrapper allows: when the stated one is not in that list, when the project's Gradle needs a newer Java, when its Android plugin does (only when the plugin's version can be read for certain), or when its Gradle files, `.tool-versions` or `.github/.java-version` name a newer one. Stated above what the wrapper allows, it is the newest the wrapper allows; stated above 25, it is the newest of those five that the wrapper allows and that is not below what the project needs, or the default, 17, when none is. A need that is itself above 25, such as `jvmToolchain(26)` beside a CI on 26, rules none of them out: with Gradle 9.5 that project gets 25, with 8.9 it gets 21, and the line says that the build machines carry nothing that new. The scan prints the choice and the reason in one line.

The Java in the Gradle files (a toolchain, `sourceCompatibility`, `targetCompatibility`, `jvmTarget`) does not choose the Java cibuild writes. A project that states a Java only there states none, and gets the newest Java the wrapper allows, like any project that states none.

From a workflow, `java-version` is read as a value, a list, a `|` block (its last line), and through `matrix` (with `include`) and `env`; so is a `java-version-file` that is a `.java-version` or `.sdkmanrc`. A job that sets up Java in any other way (a variable, a local action or reusable workflow that is not handed a `java-version`, SDKMAN, mise) is passed over, and the Java the other push and pull-request jobs name is used: of several, the highest that can be used as it is. When none of them can be read, the CI states none: the next place is asked, and the log says that the version could not be read when no place states one. The container image a job runs in states no Java, and its tag is never taken for one.

**The variant in a generated Android pipeline** is `debug` (`primary`, `pull-request`) and `release`. With product flavors it is one flavored variant of each, such as `devDebug` and `devRelease`: in each flavor dimension the flavor marked `isDefault`, else the first one declared. That needs flavors and dimensions the build files say for certain, in the application's build file, a script it applies, the root's `subprojects { }`, or a convention plugin whose source is in the checkout. Otherwise (only folders under `app/src`, a condition, a computed name, an `isDefault` that is not a plain `true` or `false`, dimensions whose order is not written out, a variant filter, or more than one application module) it stays `debug` and `release`, and the log says that the project may have flavors. To build another variant, change `VARIANT` and the `gradle-build` inputs `build_type` and `gradle_task` (or `variant`, for an app bundle) of that workflow.

If you need to import a pre-written pipeline instead: `ci init --import path/to/pipeline.yml`

To add secrets non-interactively: `ci secrets add <KEY> .ci/pipelines/cibuild.yml --file <path>`

---

### For interactive (human) use:

#### Step 1: Initialize

From the root of your Android or iOS project:

```bash
# Interactive mode (prompts for import/create)
ci init

# Non-interactive: create a new pipeline via project scanner
ci init --create

# Non-interactive: import an existing YAML pipeline file
ci init --import path/to/pipeline.yml

# Any of the three: also write a GitHub Actions workflow, .github/workflows/ci.yml
ci init --create --github-actions
```

This will:
1. Check that required dependencies are installed (git, node, xcodebuild, etc.)
2. Create the `.ci/pipelines/` directory and place your pipeline file there
3. Add CI Build runtime files to `.gitignore`

#### Step 2: Write your pipeline

Pipeline files use YAML format with a `workflows` key containing named workflows. Each workflow has a `steps` array. Here is the simplest possible pipeline:

```yaml
workflows:
  test:
    steps:
      - script@1.0.0:
          inputs:
            content: |
              echo "Hello from CI"
```

See **Section 5** (Step Catalog) and **Section 6** (Common Patterns) below for all available steps and real-world examples.

#### Step 3: Run

```bash
# Run using the pipeline in .ci/pipelines/ (set up by ci init)
ci run

# Or run a specific pipeline file directly
ci run pipeline.yml

# Run locally (for development)
ci run pipeline.yml --local

# Run a specific workflow
ci run pipeline.yml -w release
```

#### Step 4: Add secrets (if needed)

```bash
# Android release signing: gradle-build 1.1 reads these when its inputs are left out
base64 < release.keystore > release.keystore.b64
ci secrets add ANDROID_SIGNING_KEYSTORE_BASE64 pipeline.yml --file release.keystore.b64 -w release
ci secrets add ANDROID_SIGNING_KEYSTORE_PASSWORD pipeline.yml -w release
ci secrets add ANDROID_SIGNING_KEY_ALIAS pipeline.yml -w release
ci secrets add ANDROID_SIGNING_KEY_PASSWORD pipeline.yml -w release
```

## 3. Step Dependency Ordering

Steps produce outputs (environment variables, files) that downstream steps consume. The table below defines which steps must run before others. **Always respect this ordering when composing workflows.**

> **Note on `git-clone`:** The `git-clone` step does NOT perform an actual clone — it detects the local git root and exports commit metadata (`CIBUILD_SOURCE_DIR`, commit hash, author, etc.). It is **optional**. When running locally or via GitHub Actions (which uses `actions/checkout`), source code is already present and `CIBUILD_SOURCE_DIR` is set automatically. Only include `git-clone` if you need the exported git metadata or are running on a bare CI runner. The dependency references to `git-clone` below mean "source code must be present" — which is already satisfied when the pipeline lives inside the project.

#### General Steps

| Step | Must run after | Reason |
|------|---------------|--------|
| `git-clone` | `activate-ssh-key` (if repo is private) | SSH key must be available before git operations |
| `cache-pull` | `git-clone` (if used) | Needs `CIBUILD_SOURCE_DIR` to resolve cache paths (set automatically when running locally). Skip manual placement when `meta.cibuild.io.cachedBuild: true` — cibuild injects this step automatically. |
| `cache-push` | all build/test steps | Must run at end of workflow so caches include build outputs. Skip manual placement when `meta.cibuild.io.cachedBuild: true` — cibuild injects this step automatically. |
| `app-store-deploy` | `xcode-archive` | Uploads `CIBUILD_IPA_PATH` to App Store Connect via fastlane deliver |
| `google-play-deploy` | `gradle-build` or `android-build` | Uploads `CIBUILD_AAB_PATH` or `CIBUILD_APK_PATH` (and `CIBUILD_MAPPING_PATH`) to Google Play through the Google Play Developer API |
| `slack` | all other steps (use `is_always_run: true`) | Notification sent after all work is done |
| `script` | depends on what the script does | No automatic dependencies |
| `file` | before the step that reads the written file | Writes secret files to disk at runtime |

#### iOS Steps

| Step | Must run after | Reason |
|------|---------------|--------|
| `cocoapods-install` | — (needs source code) | Reads `Podfile` from repo |
| `carthage` | — (needs source code) | Reads `Cartfile` from repo |
| `swiftlint` | — (needs source code) | Reads Swift source files from repo |
| `certificate-installer` | — (no step deps) | Installs certs into macOS keychain; run before any signing step |
| `ios-build-number` | — (needs source code) | Publishes `CIBUILD_ARCHIVE_BUILD_NUMBER` (App Store Connect's highest plus one, or a given number); run before `xcode-archive`, which hands it to Xcode as `CURRENT_PROJECT_VERSION`. Edits no file |
| `ios-version-name` | — (needs source code) | Publishes `CIBUILD_ARCHIVE_VERSION_NAME` (a given version name; empty leaves the project's own); run before `xcode-archive`, which hands it to Xcode as `MARKETING_VERSION`. Edits no file |
| `ios-resign` | `certificate-installer`, and an ipa (`xcode-archive` or a given path) | Signs the ipa again with installed profiles, nested targets first; writes the new ipa to the deploy folder as `CIBUILD_RESIGNED_IPA_PATH` |
| `set-xcode-build-number` | — (needs source code) | Modifies `Info.plist` in repo; run before `xcode-archive` |
| `set-ios-version` | — (needs source code) | Modifies `Info.plist` in repo; run before `xcode-archive` |
| `xcodebuild` | dependency step (`cocoapods-install` or `carthage` if used) | Needs source code and resolved dependencies |
| `xcode-test` | dependency step if used | Runs `xcodebuild test` on source |
| `xcode-build-for-test` | dependency step if used | Produces `.xctestrun` bundle |
| `xcode-test-without-building` | `xcode-build-for-test` | Consumes `CIBUILD_XCTESTRUN_PATH` and `CIBUILD_TEST_BUNDLE_DIR` |
| `xcode-build-for-simulator` | dependency step if used | Produces `.app` for simulator |
| `xcode-archive` | dependency step if used, `certificate-installer` (if manual signing), `set-xcode-build-number`, `ios-build-number` or `ios-version-name` (if versioning) | Produces `CIBUILD_IPA_PATH`, `CIBUILD_XCARCHIVE_PATH`, `CIBUILD_DSYM_PATH` |
| `export-xcarchive` | `xcode-archive` (or any step producing `.xcarchive`) | Consumes `CIBUILD_XCARCHIVE_PATH`, exports IPA |
| `ios-archive` | `xcodebuild` | Packages `.app` into IPA |
| `app-store-deploy` | `xcode-archive` | Uploads `CIBUILD_IPA_PATH` to App Store Connect |
| `ota-install` | `xcode-archive` | Generates OTA manifest from IPA URL |
| `fastlane` | dependency step if used | Runs a Fastlane lane that reads the project |

#### Android Steps

| Step | Must run after | Reason |
|------|---------------|--------|
| `set-java-version` | — (no step deps) | Sets `JAVA_HOME`; must run before any Gradle step |
| `install-missing-android-tools` | — (needs source code) | Validates `ANDROID_HOME` and `gradlew`; run before Gradle steps |
| `change-android-versioncode-and-versionname` | — (needs source code) | Modifies `build.gradle` in repo; run before `gradle-build` |
| `android-build-number` | — (needs source code) | Publishes `CIBUILD_ANDROID_VERSION_CODE` (Google Play's highest plus one, or the project's own when higher; or a given number); run before `gradle-build`, which hands it to Gradle through an init script. Edits no file |
| `android-version-name` | — (needs source code) | Publishes `CIBUILD_ANDROID_VERSION_NAME` (a given version name; empty leaves the project's own); run before `gradle-build`, which hands it to Gradle through an init script. Edits no file |
| `android-lint` | `set-java-version` | Runs Gradle lint task |
| `detekt` | `set-java-version` | Runs Gradle detekt task |
| `android-unit-test` | `set-java-version` | Runs Gradle test task |
| `gradle-build` | `set-java-version`, `change-android-versioncode-and-versionname`, `android-build-number` or `android-version-name` (if versioning), `install-missing-android-tools` (if needed) | Produces `CIBUILD_APK_PATH` or `CIBUILD_AAB_PATH` |
| `android-build` | `set-java-version` | Same executor as `gradle-build` |
| `android-build-for-ui-testing` | `set-java-version` | Produces app + test APKs for instrumented tests |
| `sign-apk` | `gradle-build` or `android-build` | Consumes `CIBUILD_APK_PATH` and `CIBUILD_AAB_PATH`; leaves the signed file only and points them (and `CIBUILD_SIGNED_APK_PATH` / `CIBUILD_SIGNED_AAB_PATH`) at it |
| `apk-info` | `gradle-build` or `android-build` | Reads APK metadata from build output |
| `google-play-deploy` | `gradle-build`, `sign-apk` (for release builds) | Uploads signed APK/AAB to Google Play |

#### Flutter Steps

| Step | Must run after | Reason |
|------|---------------|--------|
| `flutter-installer` | — (no step deps) | Installs Flutter SDK; must run before any Flutter step |
| `flutter-test` | `flutter-installer` | Runs `flutter test` on project source |
| `flutter-build` | `flutter-installer` | Runs `flutter build`; produces `CIBUILD_APK_PATH`, `CIBUILD_AAB_PATH`, `CIBUILD_APP_DIR_PATH` |

#### Release Steps

| Step | Must run after | Reason |
|------|---------------|--------|
| `generate-changelog` | — (needs source code) | Reads git history to generate changelog; produces `CIBUILD_CHANGELOG` |
| `github-release` | `generate-changelog` (if using changelog), build step (if attaching artifacts) | Creates GitHub release; consumes changelog and artifact paths |

#### Canonical Step Order

When composing a workflow, follow this general ordering:

1. `activate-ssh-key` (if private repo)
2. `git-clone` (optional — only if you need exported git metadata; source code is already present locally and in GitHub Actions)
3. `cache-pull`
4. Environment setup (`set-java-version`, `flutter-installer`)
5. Dependency installation (`cocoapods-install`, `carthage`, `install-missing-android-tools`)
6. Linting (`swiftlint`, `android-lint`, `detekt`)
7. Version management (`ios-build-number`, `ios-version-name`, `set-xcode-build-number`, `set-ios-version`, `android-build-number`, `android-version-name`, `change-android-versioncode-and-versionname`)
8. Code signing setup (`certificate-installer`, `file` for keystores)
9. Testing (`xcode-test`, `android-unit-test`, `flutter-test`)
10. Build / Archive (`xcode-archive`, `gradle-build`, `flutter-build`)
11. Signing (`sign-apk`)
12. Deployment (`app-store-deploy`, `google-play-deploy`, `github-release`)
13. Artifact upload (`ota-install`)
14. `cache-push`
15. `slack` (with `is_always_run: true`)

## 4. Variable Syntax

| Syntax | Example | Description |
|---|---|---|
| `$VAR` | `$SCHEME` | Simple variable reference |
| `${VAR}` | `${SCHEME}` | Braced variable reference |
| `{{getenv "VAR"}}` | `{{getenv "SCHEME"}}` | Template function |
| `{{checksum "path"}}` | `{{checksum "Gemfile.lock"}}` | Content-based hash for cache keys |

**Filled in by cibuild:** the forms in the table, wherever they stand in an input (also in single quotes, in a heredoc or
after a backslash). A name after `$` is capital letters, digits and `_`, not starting with a digit.

**Must have a value before a build:** `ci run` and `ci validate` report each `$VAR` and `${VAR}` that has no value, and
also each plain `${name}`: braces around nothing but letters, digits and `_`, in any case. cibuild does not fill in a
`${name}` with a small letter in it. The shell reads it from the build's environment, so a missing one is reported
instead of running the step with nothing in its place. That includes `${1}` and a name in small letters the script sets
itself: write those without braces (`$1`, `$name`). A name in capitals the script sets itself is not reported.

**Saved by an earlier script:** a name a bash `script` step saves with `envman add --key NAME` is not reported in the
bash `script` steps after it in the workflow: `$NAME` stays as written there, and the shell reads it when the step runs.
The name must be written out in the script: `--key NAME`, `--key=NAME` or `-k NAME`, in quotes or not, with `--value`,
`--valuefile` or a value piped in, also in an `if`, a loop, a function or a subshell. It counts too when the saving step is skippable or
conditional. When that step saved nothing, `$NAME` is empty, and a script under `set -u` fails there with "unbound
variable": write `${NAME:-}` to allow for it. The name `CIBUILD_SAVED_RECORD` is reserved: bash steps use it to load the
saved values, and a variable of that name, saved or from the environment, does not reach them. Names that start with
`CIBUILD_ENVMAN_` are reserved too: `envman` uses them for its own variables while it runs, so a script must not make one
read-only or export it.

Still reported: a name read by any other step, by a python, ruby or node script, in the script's `working_dir` or
`runner_bin`, in the path of a `{{checksum}}`, or in a script that also asks for it with `{{getenv}}`; one that only a
later step or the step itself saves; and one whose key is made while the script runs (`--key "$X"`), or stands in text
the script hands to another shell (`bash -c "…"`). `$NAME` in single quotes stays the text `$NAME`, as in any script. A python, ruby or node script has the saved value in its
environment (below), but `$NAME` in its text is not a read of it: read `os.environ["NAME"]`, `ENV["NAME"]` or
`process.env.NAME`, which is not checked before a build.

A value a script saves is the pipeline's own doing: it is not checked where a later script runs it as code
(`eval "echo $NAME"`, `sh -c "… $NAME"` and the like), just as with `${NAME:-}`. So do not save text of the repository,
such as a branch's name, and run it that way. The guard on cibuild's own repository variables (`$CIBUILD_GIT_BRANCH` and
the like), named directly in a script, is as before. Any other name an earlier script saves is not checked there,
wherever its value comes from: also when that `envman add` never ran and the value is from the environment `ci` was
started with.

**Saving a value:** `envman add --key NAME` takes the value from `--value VALUE`, from the file `--valuefile FILE` names,
or from standard input. `--key=NAME`, `--value=VALUE` and `--valuefile=FILE` are the same options; everything after the
first `=` is the value, so `--value=a=b` saves `a=b`. When the value is not saved, `envman add` returns 1, also without
`set -e`, and says so in one line on standard error, with the name and never the value: a file that cannot be read, a
store that cannot be written, or a step whose exported variables leave no room to start node. An empty value
with `--skip-if-empty` is passed over, which is no failure.

A value may be of any length. What cannot be of any length is the environment a program starts with, so a later step has
a long value in this way:

- In a bash step `$NAME` always has the whole value. It is also exported, for the programs the step starts, as long as
  they can still start: the whole environment may take 832 KiB on macOS and 2016 KiB on Linux, and on Linux one variable
  128 KiB, with its name. macOS itself allows 1 MiB, but the longer the environment, the less room node has to work: with
  node 24 some npm commands fail from about 876 KiB on, and every node program from about 935 KiB on. What is over the limit stays in the step's own shell:
  first each variable Linux would refuse, then the longest until the rest fits. One line in the log names each. To give such a value to a program, write it to a file
  or pipe it in: `printf '%s' "$NAME" | program`.
- A python, ruby or node script has no shell of its own, so a value over its limits (below) is left out, and one line
  names it.
- A bash step on macOS reads about 1 MB of saved values a second, every time a step starts. Save the path of a very
  large file rather than its text.

Known limits of saved values:

- A value saved under a name bash keeps read-only, such as `UID`, makes every later bash step fail.
- Line breaks at the end of a value given with `--valuefile` or on standard input are removed.
- A byte that is not valid UTF-8 is saved as the replacement character (U+FFFD).
- `--value ''` while something waits on standard input saves what waits there, not the empty value.
- In text settings that are neither UTF-8 nor one byte for each character (eucJP, eucKR, GBK, GB18030), some saved values
  load wrong in a bash step.

**Left to the shell:** everything else that starts with `$` stays as written and is never reported, whether or not the
variable has a value: `${VAR:-default}`, `${VAR:=default}`, `${VAR:+other}`, `${VAR:?message}`, `${VAR#prefix}`,
`${VAR%suffix}`, `${VAR/a/b}`, `${VAR:0:3}`, `${VAR^^}`, `${#VAR}`, `${!VAR}`, `${VAR[@]}`, `$name`, `$1`, `$(command)`
and `$((sum))`, with names in either case. A `$VAR` or a plain `${name}` inside such a form is still reported
(`${b:-$NAME}` asks for `NAME`). The shell sees the variables the script sets, the ones earlier steps hand on and the
environment of the build. It does not see a variable that only the pipeline file's `envs` set, so `${SCHEME:-default}`
gives `default` there: to use a shell form on one, assign it first (`scheme="$SCHEME"`, then `${scheme:-default}`).

There are two exceptions, for the steps named below only: `JAVA_HOME`, and the credentials a step requires.

**`JAVA_HOME`.** `gradle-build`, `android-build`, `android-lint`, `android-unit-test` and a `script` step that runs bash
use the `JAVA_HOME` the pipeline file declares under `envs`:

```yaml
app:
  envs:
    - JAVA_HOME: /usr/lib/jvm/java-21-openjdk
```

The first of these that sets one is used:

1. an earlier step (`set-java-version`, or a script with `envman add`);
2. the file's `envs` (the workflow's before the app's);
3. the `JAVA_HOME` `ci` itself was started with, for example one the service that starts the build gives it, else the
   stored one;
4. the `JAVA_HOME` of the step's login shell. When there is none, Gradle runs the `java` on `PATH`.

A stored `JAVA_HOME` (in `.cibuild-secrets.json`, uploaded with `ci secrets upload`, or `CIBUILD_JAVA_HOME`; the
workflow's own before the one for all) counts only when `ci` is started with none. `ci run` then goes on as if it had
been started with the stored one, and what is said below of the one `ci` was started with holds for it in every step. The
lines in the log about it then call it the `JAVA_HOME` stored as a secret.

When the folder of 2 or 3 does not exist, or is no Java home (it has no `bin/java`: a Mac's `x.jdk` without
`/Contents/Home`, a path that ends in `/bin`), the same version of Java is looked for in these places, and the first that
has it is used:

1. the `JAVA_HOME` of the step's login shell, whatever its folder;
2. Homebrew's `openjdk@21`, the Java inside Android Studio, and what macOS's `java_home` finds;
3. the folder `JAVA_HOME_21_X64` names;
4. `temurin-21-jdk-amd64`, `java-21-openjdk-amd64` and `java-21-openjdk` in `/usr/lib/jvm`;
5. the folder `ci` was started with as `JAVA_HOME`, and the Java the asked path is a part of or holds;
6. the `java` on `PATH` (`JAVA_HOME` is then left unset, and Gradle runs that one).

Each is asked for its version, and one of another version is passed over, whatever its folder is called. A Java that is
in none of these places is not found, though it may be installed. When none has the version, or the path gives no
version to look for, the step stops.

Every step starts a login shell, whose profile may set a `JAVA_HOME` of its own, as on a Linux build image. It does not
replace the one `ci` was started with for these four steps. So a build that was given a Java that is not installed, or a
missing folder that names no version, stops instead of running on the profile's Java; and on a computer where the
terminal's `JAVA_HOME` and the bash login profile's differ, a local run follows the terminal. Only when an earlier step
of the build changes what the login profile sets (an installer of a Java may) is the profile's used. The `JAVA_HOME`
`ci` was started with is text: nothing in it is run or filled in but a leading `~/`, and one that is a shell expression
and no folder is not used, with one line in the log. Steps other than these and a bash `script` are not covered: their
`JAVA_HOME` is an earlier step's or the login shell's, as ever.

The value may name other variables (`$JDKS/21`, `${HOME}/jdks/21`) and may start with `~/`. A value with any other shell
form in it is not a path and is never run, so it declares none: `$(/usr/libexec/java_home -v 21)`, backticks,
`${JAVA_HOME:-/opt/jdk}`, `${{ env.JAVA_HOME_21_X64 }}`. The step then runs on the next of the four above, and one line
in its log says the value is not used and to add a `set-java-version` step to choose the Java (no line when an earlier
step set one). A `JAVA_HOME` with no value (`""`), or whose value comes out empty, declares none either.

When there is no Java at all, `ci validate` and `ci run` warn in one line and go on: "No Java found: JAVA_HOME is not set
and no java runs. Add a set-java-version step before gradle-build, or set JAVA_HOME." That is when no
`set-java-version` step comes before the first of these four steps, nothing gives a `JAVA_HOME`, and the login shell has
neither one nor a `java` that runs. A build that installs its own Java in a `script` step can leave the line aside.

A `script` step that runs bash has the Java of the same four sources in the same order, on Linux and on macOS: in
`JAVA_HOME`, and as the `java` (`keytool`, `jarsigner`) on `PATH`. What the script sets itself comes after and wins, in
whatever way it sets it; only text that has the value written in (below) does not follow it. It
differs from the Gradle steps in these points:

- `PATH` changes only when a Java was chosen: by an earlier step, by the file's `envs`, or by starting `ci` with a
  `JAVA_HOME` other than the one the login profile gives on its own, also when the profile gives none. The chosen Java's
  `bin` then comes first, also before the folders of a `PATH` an earlier step saved. With none chosen, `JAVA_HOME` and
  `PATH` are the login shell's.
- When the chosen folder is missing or holds no Java, the script is not stopped and no other Java is looked for.
  `JAVA_HOME` is the value as given, `PATH` does not change, and one line warns. So a script can install that Java there.
  A `./gradlew` in it most likely fails until it has, because Gradle checks that `JAVA_HOME` is a Java; it does so also
  where a Gradle step finds the same version in another folder and runs on that.
- `$JAVA_HOME` and `${JAVA_HOME}` in the script are read by bash when the step runs, and an escaped `\$JAVA_HOME` stays as
  written. In these places the value cibuild knows before the build starts is written in, as for any other variable, and
  does not follow a `set-java-version` step or what the script sets by sourcing a file or with `eval`:
  - in single quotes, in a here-document with a quoted delimiter, and for `{{getenv "JAVA_HOME"}}`;
  - anywhere inside a replacement, `${X/pattern/text}`, `${X//…}`, `${X/#…}` or `${X/%…}`
    (`${PATH/$JAVA_HOME\/bin:/}`): bash 3.2, a Mac's `/bin/bash`, cannot read a default in the pattern, and cibuild keeps
    the earlier text in the whole replacement. So a script that writes `"$JAVA_HOME"` there and also elsewhere can see two
    different Javas after a `set-java-version` step, or after it sourced its own, and fail where it passed before: a loop
    over `"$JAVA_HOME"/bin/*` with `${t/"$JAVA_HOME"\/bin/dest}`, for example. The other expansions
    (`${PATH#$JAVA_HOME/bin:}`, `${JDK:-$JAVA_HOME}`) are read;
  - for a `JAVA_HOME` that is a shell expression, is stored while `ci` was started with one (the text has the stored
    one, `JAVA_HOME` in the environment the one `ci` was started with), is written for bash to take apart, has no value,
    or has a part from outside the file that is not safe or is only known when the step runs (all below). So with
    `JAVA_HOME: $JDKS/21`, where `JDKS` has no value in the file, `$JAVA_HOME` in a script after a `set-java-version`
    step is still `$JDKS/21`, while `JAVA_HOME` in its environment and `java` on `PATH` are the chosen Java.

  On a pipeline that is not Linux, a `JAVA_HOME` that has no line in the file is never written in. On Linux with no
  `JAVA_HOME` anywhere, `$JAVA_HOME` in the script is `/usr/lib/jvm/java-17-openjdk`, and an escaped `\$JAVA_HOME` is
  empty (`bash -c "echo \$JAVA_HOME"`). When an earlier step saved an empty `JAVA_HOME` and `ci` was started with one,
  `$JAVA_HOME` in a later script is empty.
- A declared `JAVA_HOME` that bash reads otherwise written in than from a variable is written into the script, as for
  any other variable: one with a quote, a backslash, a brace, a leading `~`, or any sign but letters, digits, blanks and
  `_ . / : @ + , % -` in it, such as `/Applications/Android\ Studio.app/Contents/jbr/Contents/Home`. There `$JAVA_HOME`
  does not follow a later `set-java-version` step; `JAVA_HOME` in the environment and `PATH` do. In the environment such
  a value is used when it starts with `/` or `~/` (the home folder) and that very path, with its quotes and backslashes,
  holds a Java. Else it counts as not declared for a script, without a line in the log, because it names no folder as it
  stands. Written without quotes and backslashes, a path with a space works everywhere.
- A `JAVA_HOME` line with no value (`JAVA_HOME: ""`) declares none, and `$JAVA_HOME` written in the script then is what is
  known before the build starts, also after a `set-java-version` step: nothing on macOS, `/usr/lib/jvm/java-17-openjdk` on
  Linux. When `ci` was started with one, it is as if the line were not there. A `JAVA_HOME:` line with nothing after it
  declares none either, but `$JAVA_HOME` written in the script is then the text `null`.
- A variable of `envs` made from `$JAVA_HOME` (`TOOLS: $JAVA_HOME/bin`) keeps the value from before the build started,
  also after a `set-java-version` step.
- A `JAVA_HOME` under `envs` that is a shell expression is run where the script writes `$JAVA_HOME`, and nowhere else.
  Every bash `script` step then prints the line that says the value is not used, as the Gradle steps do: `java` and a
  `./gradlew` in the script run on the next of the four.
- The script may run what `JAVA_HOME` holds (`sh -c "$JAVA_HOME/bin/java"`), so where the declared value comes from
  counts. One that is all text of the pipeline file is used as it is: written out, or made of other `envs` that are, and
  of `$HOME`. One with a part from anywhere else is used only when the whole value, filled in, holds nothing but
  letters, digits and `_ . / : @ + , % -`. Otherwise it is never put in the script's environment. From anywhere else is:
  a branch, a tag or any other built-in, a stored value, the environment `ci` runs in (also through an `envs` line left
  empty), and what an earlier step saved, whatever the variable is called and however many `envs` are in between. So
  `JAVA_HOME: $JDKS/21` is not used by a script when `JDKS` is given to the build and holds a space; the Gradle steps
  still use it. When it is not used, the script has the next of the four, one line in its log says so without the value,
  and `$JAVA_HOME` written in the script is the declared value, as text, also after a `set-java-version` step.
- A declared `JAVA_HOME` that passes this check also comes first on `PATH`. So a pipeline that names its Java folder
  from text of the repository, for example the branch's name inside the checkout
  (`$CIBUILD_SOURCE_DIR/$CIBUILD_GIT_BRANCH`), runs that folder's tools first in its scripts, when it holds a
  `bin/java`.
- Not judged are the `JAVA_HOME` `ci` itself was started with and `HOME`, because who starts the build chooses them, and
  a `JAVA_HOME` an earlier step itself saved: it is passed on as it is, as it always was, so a step must not save text
  of the repository under that name. A declared `$HOME/jdks/21` is used also where the home folder's name holds a space.
- While a variable the declared value names is empty or not set at that step, the value counts as not declared yet for a
  script: `JAVA_HOME: $JDKS/21` before the step that saves `JDKS`. The script then has the next of the four, without a
  line in the log, and the declared one from the step on where every name has a value. That is for names cibuild has no
  value for before the build starts. A name the file leaves empty (`JDKS: ""`) is filled in with nothing at once when
  its line comes before the `JAVA_HOME` line, also when `JDKS` is given to `ci`: the value then stays `/21` for the
  whole build, and a script takes it for not declared throughout. Put the `JDKS` line after the `JAVA_HOME` line, or
  leave it out. The Gradle steps do not wait for a name: they use the value with nothing in its place.
- A `JAVA_HOME` of `/usr`, declared or given to `ci`, is not chosen for a script, on Linux and on macOS: `JAVA_HOME`,
  `PATH` and `$JAVA_HOME` in the script are as if it chose nothing, and one line in the log says so. On a Mac,
  `/usr/bin/java` runs the `java` of `JAVA_HOME`, so with `/usr` it never ends. One an earlier step saved is passed on.
- When the login profile makes `JAVA_HOME` read-only, the script runs with the profile's, and one line says so when
  another was chosen. When it makes `PATH` read-only, only `JAVA_HOME` is the chosen one, and one line says so.

This does not cover the other steps that run Gradle. Those have the `JAVA_HOME` of a `set-java-version` step before them.

**A `script` step that runs python, ruby or node** has every value an earlier step saved with `envman add` in its
environment, over what `ci` was started with, the later save winning. It also has the Java a bash `script` step has at that
place, by the rules above: in `JAVA_HOME`, and first on `PATH` when one was chosen. It differs in these points:

- It gets nothing of the login shell. The last of the four sources is left out: with no `JAVA_HOME` from the first three,
  it has none. A login profile an earlier step changed is not seen either.
- No shell runs it, and a saved value is put into its environment as it is: quotes, `$(…)`, backticks and line breaks
  arrive as saved. The script's text is handed over as written. `$JAVA_HOME` in that text is still the value known before
  the build starts; read `JAVA_HOME` from the environment instead.
- The interpreter is the one on the `PATH` `ci` was started with, also when an earlier step saved another `PATH`. What the
  script starts is looked up on the saved one.
- The whole environment, with what `ci` was started with, may take 256 KiB for saved values to be added to it; one value
  may take 128 KiB on Linux. When they do not all fit, the one that adds the most is left out first (of two that add as
  much, the one saved first) until the rest fits, and one line in the log names those left out. A larger environment keeps node from starting on
  macOS, and even this one leaves a node script there less room for functions that call themselves: about 5,700 calls deep
  where an empty environment allows 7,800.
- What the store holds is read a little differently than in a bash step: a value of `null` arrives empty; a broken entry
  is passed over alone. A key that is no name of a variable is left out, and so are the names bash keeps for itself
  (`UID`, `PPID`, `SHELLOPTS` and the like).
- When `ci` is started with a `JAVA_HOME`, a run whose only scripts are python, ruby or node now asks the login profile for
  its `JAVA_HOME` once, before the first step, as a run with a bash script does. The profile's variables do not reach these
  scripts. The lines that work out the Java have 20 seconds; after that the script runs without the chosen Java, and one
  line says so.
- With nothing saved and no `JAVA_HOME` declared or given, its environment is the one `ci` was started in, as before.

**The credentials a step requires.** The steps below read a credential from the environment when they run. When the
environment has none, they get the one given in the pipeline file's `envs` or stored as a secret (for the project, for
the workflow, or uploaded with `ci secrets upload`):

| Step | Names it gets | Given |
|---|---|---|
| `google-play-deploy`, `android-build-number` with `source: google-play` | `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON`, `GOOGLE_PLAY_ACCESS_TOKEN`, `GOOGLE_PLAY_ACCESS_TOKEN_URL` | together |
| `app-store-deploy`, `ios-build-number` with `source: app-store-connect` | `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`, `APPLE_API_KEY_PATH` | each on its own |
| `sign-apk` | `KEYSTORE_URL`, `KEYSTORE_PASSWORD`, `KEYSTORE_ALIAS` | together |
| `github-release` | `GITHUB_TOKEN` | |
| `sentry-symbols-upload` | `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT` | each on its own |
| `firebase-app-distribution-deploy` | `FIREBASE_APP_ID`, `FIREBASE_SERVICE_ACCOUNT_JSON` | each on its own |
| `crashlytics-symbols-upload` | `FIREBASE_APP_ID` | |
| `xcode-archive` with `signing_style: manual` | `APPLE_TEAM_ID` | |

- What the environment has wins: the environment of the build, and what an earlier step saved with `envman add`.
- Names given together are used only when the environment has none of them. With an access token in the environment and
  a key under `envs`, the token is used. With only `KEYSTORE_URL` in the environment, the other two are not taken from
  `envs`, and the step stops: give all three in one place.
- The three parts of an App Store Connect key may be in different places: with `APPLE_API_KEY_PATH` in the environment
  and the two ids under `envs`, the step has all three. They work only as a matching set, so Apple refuses parts of two
  different keys.
- A name set by an input is the one meant (`auth_token_var: MY_TOKEN`), and a value an input already gives is not asked
  for in the environment.
- The value goes to that step's process only. It is not in the step's script, the log, or what is saved for later steps.
- A value is text: nothing in it is run. One that is only a reference nothing fills in (`GITHUB_TOKEN: $GITHUB_TOKEN`
  with no such token anywhere) is no value.
- **Optional settings.** When a step gets at least one of the names above this way, it also gets the settings it reads
  only when they are there, each when the environment has none: `SENTRY_URL` (`sentry-symbols-upload`),
  `FIREBASE_TESTER_GROUPS` and `FIREBASE_RELEASE_NOTES` (`firebase-app-distribution-deploy`),
  `GOOGLE_PLAY_ACCESS_TOKEN_URL_AUTH` (when the token URL is given this way) and `APPLE_TEAM_ID` (`app-store-deploy`).
  When the environment has everything the step requires, these come from the environment alone: a `SENTRY_URL` only
  under `envs` is then not used.
- **A `SENTRY_URL` line without an address stops `sentry-symbols-upload`** when the step gets at least one of its names
  above this way, instead of sending the token to the public server: `SENTRY_URL: ""`, `SENTRY_URL:` with nothing after
  it, a reference that comes out empty (`$SECRET{MY_SERVER}` with no such secret stored), and one nothing fills in
  (`$MY_SERVER` with no such variable). An address in the environment, also one an earlier step saved with `envman add`,
  is used and the step goes on. With no `SENTRY_URL` line and no address anywhere, the upload goes to the public server,
  sentry.io. When the environment has the token, the organization and the project, the line is not looked at.
- A stored secret may also be a variable `CIBUILD_<NAME>` in the environment `ci` runs in (`CIBUILD_GITHUB_TOKEN` for
  `GITHUB_TOKEN`). It counts when there is no `.cibuild-secrets.json` and nothing uploaded with `ci secrets upload`.
- Each value is in the environment of the step's shell under a name that starts with `CIBUILD_GIVEN_CREDENTIAL_` until
  the login profile has run, so a program the profile starts inherits it. The step's own lines and tools do not see
  that name.
- With `set -x` in the login profile, the lines that hand the values over are not traced. The step's own lines are, as
  they always were, and print a credential they read, wherever it comes from.

These steps really publish, number or sign once they have the credential. That includes a step marked `is_skippable`
whose failure for want of it used to go unnoticed, and `ci run` without `--local` on a computer with a
`.cibuild-secrets.json`.

Apart from these names in these steps, nothing a step runs sees the pipeline file's `envs`: not a `script` step, not
Gradle, not fastlane.

## 4.1 Pipeline Metadata (`meta`)

Pipelines may declare infrastructure and platform hints under a top-level `meta:` block, keyed by `cibuild.io`:

```yaml
meta:
  cibuild.io:
    stack: macos-xcode-26.4         # Runner image / toolchain (informational)
    machine_type: standard          # standard | performance
    machine_type_id: m1-pro         # Specific machine configuration (optional)
    platform: ios                   # ios | android | kmm | other
    cachedBuild: true               # Auto-inject cache-pull/cache-push (see below)
```

| Field | Type | Description |
|---|---|---|
| `stack` | string | Runner image / toolchain hint (e.g. `macos-xcode-26.4`, `linux-docker-android-22.04`). |
| `machine_type` | `standard` \| `performance` | VM performance tier. |
| `machine_type_id` | string | Specific machine configuration (optional, advanced). |
| `platform` | `ios` \| `android` \| `kmm` \| `other` | Explicit app-platform declaration. Drives the `cachedBuild` cache technology selection. |
| `cachedBuild` | boolean | When `true`, cibuild auto-injects a `cache-pull@1.0.0` as the first step and a `cache-push@1.0.0` as the last step. Any manually written `cache-pull`/`cache-push` steps are stripped. The cache `technology` is picked from `platform`: `ios → ios`, `android → gradle`, `kmm → kmm`. |

Two optional fields sit directly under `meta`, beside the `cibuild.io` block:

```yaml
meta:
  generator: cibuild
  generator_version: "3.6.4"
  cibuild.io:
    stack: macos-xcode-26.4
```

They name the program that wrote the file and its version. cibuild adds them when it creates, imports or edits a pipeline file, and leaves a `generator` that names another program as it is. An import that cannot insert them without rewriting the file copies it unchanged and says so. Nothing requires them: a file without them works the same.

### Auto-injected caching via `cachedBuild`

The simplest way to add caching to a workflow — no need to add `cache-pull`/`cache-push` steps manually:

```yaml
meta:
  cibuild.io:
    platform: ios
    cachedBuild: true
workflows:
  primary:
    steps:
      - cocoapods-install@1.0.0
      - xcode-archive@1.0.0:
          inputs:
            project_path: MyApp.xcworkspace
            scheme: MyApp
            distribution_method: app-store
```

At runtime the workflow above is expanded to:

```yaml
- cache-pull@1.0.0:
    inputs: { technology: ios }      # auto-injected (Podfile.lock fallback → Package.resolved)
- cocoapods-install@1.0.0
- xcode-archive@1.0.0: { ... }
- cache-push@1.0.0:
    inputs: { technology: ios }      # auto-injected
```

## 4.2 Xcode destinations: `destination: "auto"`

All `xcode-*` steps that accept a `destination` input (`xcodebuild`, `xcode-test`, `xcode-build-for-test`, `xcode-test-without-building`, `xcode-build-for-simulator`) support the literal value `destination: "auto"`.

When set, cibuild shells out to `xcrun simctl list devices available --json` and selects:
- The highest installed iOS runtime, and
- The newest standard iPhone in that runtime: the highest model number, and at that number the plain model (`iPhone 18`) over every variant (`Pro Max`, `Pro`, `Plus`, `Air`, `e`, `mini`). With no plain model at the highest number, the newest plain model below it; with no plain model at all, the highest number, shortest name first. Names without a model number (`iPhone SE (3rd generation)`) come last.

It then constructs the canonical destination string `platform=iOS Simulator,OS=<version>,name=<iPhone N>` and passes it to `xcodebuild`, whose own log line (`Command line invocation: ...`) shows the device that ran. When no iPhone simulator is installed, the step fails: `Failed to resolve destination: auto — no iPhone simulator runtimes are installed. Install one via Xcode → Settings → Platforms.` Literal destination strings (e.g. `platform=iOS Simulator,OS=27.0,name=iPhone 18 Pro`) pass through unchanged in the build steps.

The two steps that run tests on a simulator, `xcode-test` and `xcode-test-without-building`, default to `auto`: with no `destination` (or a blank one) they resolve it as above. They used to default to a fixed device (`iPhone 14`, `iPhone 15`), which stopped the build with "Unable to find a device matching the provided destination specifier" once the installed simulators had moved on. The build steps keep their generic defaults (`generic/platform=iOS`, `generic/platform=iOS Simulator`), which name no device.

In the two test steps, a written destination that names an iPhone or iPad simulator (`platform=iOS Simulator` with `name=` and/or `OS=`, no `id=`) that isn't installed runs on the nearest installed one:

1. The kind of device is kept: an iPhone stays an iPhone, an iPad an iPad (no name: iPhone).
2. Nothing changes when it is installed: the name on the iOS written; with `OS=latest`, on the newest iOS; with no OS written, on any iOS; with no name, the iOS written.
3. iOS: the version written when it is installed, else the nearest higher one, else the nearest lower one. No OS or `OS=latest`: the newest.
4. Device, on that iOS: the same name when it is there; else the same variant (iPhone: plain, `Pro`, `Pro Max`, `Plus`, `e`, ...) at the nearest model number, the newer one at an equal distance (iPad: the same line, `Pro`, `Air`, `mini` or plain, and the same screen size, the newest of them); else the default device as for `auto` (for an iPad, the newest plain iPad).
5. The rest of the destination is kept; `name=` and `OS=` take the new values.

The step then prints one line before the tests start, for example: `The pipeline asks for iPhone 14 on iOS 18.2. It isn't installed here, so the tests run on iPhone 17 on iOS 26.4.` With `INVARN_RUNNER=1` it also prints `▸ INVARN_SIMULATOR_STAND_IN:{"asked":{"name":"iPhone 14","os":"18.2"},"used":{"name":"iPhone 17","os":"26.4"}}` (`asked.name`/`asked.os` are null when not written). When no simulator of that kind is installed, the step stops with one sentence, for example: `The pipeline asks for iPad (A16) on iOS 18.2, and no iPad is installed here to run the tests on.` When the list of installed simulators cannot be read, or the destination came from outside the pipeline file, the destination is passed through as written. `generic/...`, `id=...`, real devices and macOS, tvOS, watchOS and visionOS destinations are always passed through.

```yaml
- xcode-test@1.0.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyAppTests
      destination: "auto"          # resolved at runtime via xcrun simctl
```

Use `destination: "auto"` in curated templates that need to survive Apple's device-profile renames and Xcode updates. Validation requires `xcrun` only when the destination is `auto` (for `xcode-test` and `xcode-test-without-building`, also when it is left out); literal destinations have no extra requirement.

## 5. Step Catalog

Each heading gives a step's current version. A step has one implementation: naming its current version or any earlier one (`google-play-deploy@1.0.0`) runs the current step. Each step has a base version, the version it had when step versions started to be recorded; the base and everything before it need nothing new (what earlier versions added is described in the step's own text). **Versions** gives the base when it is not 1.0.0, then each version after the base and the variables it reads when set; every one of them is optional, so an unset value keeps the earlier behaviour. A step with no **Versions** line is at base 1.0.0 with nothing after it. A version of the step's own major number newer than its current one stops the pipeline before anything runs (`Unknown step version: <name>@<version>. This cibuild has <name> up to <current>; update cibuild, or ask for <current> or lower.`). Not refused, and run as the current step: a version with another major number (another tool's numbering, as in pipelines written for Bitrise), and every step of a pipeline that declares `default_step_lib_source`. A step name that is not in this catalog stops the pipeline before anything runs, and `ci validate` reports it (`Unknown step: <name>@<version> (step <n> of workflow '<workflow>'). This cibuild has no step with that name; check the spelling, or update cibuild.`). Skipped with a warning instead: any such step of a pipeline that declares `default_step_lib_source`, and a few Bitrise steps cibuild has a suggestion for (such as `npm`, `yarn`, `danger` and `deploy-to-bitrise-io`); the run then ends with `Completed, with <n> unsupported steps skipped.` The build log names the version each step ran (`[step_<n>] Step: <name>@<version>`) and the cibuild that ran the build (`cibuild <version>`).

<!-- BEGIN STEP CATALOG -->

### activate-ssh-key@1.0.0
**Platform:** All

> Sets up an SSH key for git authentication. Reads the private key from the SSH_RSA_PRIVATE_KEY environment variable, writes it to disk, and configures the SSH client for common git hosting providers. Skipped in local mode.

**Agent Notes:** Sets up SSH key for git authentication. Reads SSH_RSA_PRIVATE_KEY env var, writes to ~/.ssh/, configures SSH client for github.com, gitlab.com, bitbucket.org. ~ is the user's real home ($CIBUILD_USER_HOME when set, which ssh reads even when $HOME is a scratch folder); the ssh config is also written under $HOME when that differs. Skipped automatically in local mode. Use before git-clone if repo requires SSH auth.

**Requires:** commands: `ssh-agent`, `ssh-add`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| ssh_rsa_private_key | no | - | RSA private key content (reads SSH_RSA_PRIVATE_KEY env var if not set) |
| ssh_key_save_path | no | `~/.ssh/id_rsa` | Path where the SSH private key will be saved |

**Example:**
```yaml
- activate-ssh-key@1.0.0:
    inputs:
      ssh_rsa_private_key: "$SSH_RSA_PRIVATE_KEY"
```

---
### cache-pull@1.1.0
**Platform:** All

> Restores cached files from previous builds. Uses a cache key for content-based invalidation. Skipped in local mode.

**Agent Notes:** Restores cached files from previous builds. Skipped in local mode. Place early in workflow (after git-clone) to restore dependencies. Use the technology input for automatic configuration (cocoapods, carthage, spm, gradle, kmm, npm, yarn, dart). When technology is set, cache_key and cache_paths are ignored — the step auto-detects the lockfile and paths. For custom caching, set cache_key and cache_paths manually. To restore several caches in one step, list them under caches, each with its own cache_key, cache_paths and fallback_key_prefixes; caches is not combined with cache_key or technology. Each cache prints its own outcome line, in list order, and one cache that fails does not stop the others. Every cache key is scoped to the repository (its origin remote), so repositories never share caches. When cibuild itself runs with CIBUILD_CACHE_NAMESPACE set (1 to 64 lowercase letters, digits and '-'), that namespace is part of the scope as well, so the same repository gets separate caches in each namespace; a pipeline's own envs cannot change it.

**Versions:** base 1.1.0

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| caches | no | - | Several caches in one step, restored in list order: a list of maps, each with its own cache_key, cache_paths and fallback_key_prefixes (exactly the single-cache inputs). Not combined with cache_key or technology. An entry whose cache_key checksums a file the repository lacks is dropped; the step is skipped only when no entry is left |
| technology | no | - | Auto-configure cache for a technology: ios, cocoapods, carthage, spm, gradle, kmm, npm, yarn, dart |
| cache_key | no | - | Key used to identify the cache entry (ignored when technology is set) |
| cache_paths | no | - | Paths to restore from cache (ignored when technology is set) |
| fallback_key_prefixes | no | - | With cache_key: when the exact key misses, restore the newest cache of this project whose key starts with one of these prefixes (a string or a list, tried in order; a prefix ends at a '-'). A fallback restore is not an exact hit for cache-push's skip_on_exact_hit |
| is_debug_mode | no | `false` | Enable verbose debug logging |

**Example:**
```yaml
- cache-pull@1.1.0:
    inputs:
      technology: cocoapods
- cache-pull@1.1.0:
    inputs:
      caches:
        - cache_key: sourcepackages-$CIBUILD_STACK-{{checksum "$SPM_RESOLVED_PATH"}}
          fallback_key_prefixes:
            - sourcepackages-$CIBUILD_STACK
          cache_paths:
            - ~/Library/Developer/cibuild/cibuild-derived-data/build-app/SourcePackages
        - cache_key: compilecache-$CIBUILD_STACK
          cache_paths:
            - ~/Library/Developer/cibuild/compilation-cache
```

---
### cache-push@1.1.0
**Platform:** All

> Saves files to cache for future builds. Supports glob patterns and path identifiers for derived data and build directories. Skipped in local mode.

**Agent Notes:** Saves files to cache for future builds. Skipped in local mode. Place at end of workflow after build succeeds. Use the technology input for automatic configuration (cocoapods, carthage, spm, gradle, kmm, npm, yarn, dart). When technology is set, cache_key and cache_paths are ignored. For custom caching, set cache_key and cache_paths manually. Supports path identifiers: "derived_data:pattern", "builds:pattern". To save several caches in one step, list them under caches, each with its own cache_key, cache_paths, skip_on_exact_hit and ignore_check_on_paths; caches is not combined with cache_key or technology. skip_on_exact_hit is decided per cache: only the caches whose own key was an exact hit are skipped. Every cache key is scoped to the repository (its origin remote), so repositories never share caches. When cibuild itself runs with CIBUILD_CACHE_NAMESPACE set (1 to 64 lowercase letters, digits and '-'), that namespace is part of the scope as well, so the same repository gets separate caches in each namespace; a pipeline's own envs cannot change it.

**Versions:** base 1.1.0

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| caches | no | - | Several caches in one step, saved in list order: a list of maps, each with its own cache_key, cache_paths, skip_on_exact_hit and ignore_check_on_paths (fallback_key_prefixes is accepted and ignored, so one list serves both steps). Not combined with cache_key or technology |
| technology | no | - | Auto-configure cache for a technology: ios, cocoapods, carthage, spm, gradle, kmm, npm, yarn, dart |
| cache_key | no | - | Key used to identify the cache entry (ignored when technology is set) |
| cache_paths | no | - | Paths to save to cache (ignored when technology is set, supports glob patterns) |
| is_debug_mode | no | `false` | Enable verbose debug logging |
| ignore_check_on_paths | no | `false` | Skip change detection and always push cache |
| skip_on_exact_hit | no | `false` | With cache_key, over the cache daemon: skip the push when a cache-pull earlier in this build restored exactly this key. Leave off for caches that grow during the build (Gradle) |

**Example:**
```yaml
- cache-push@1.1.0:
    inputs:
      technology: cocoapods
- cache-push@1.1.0:
    inputs:
      caches:
        - cache_key: sourcepackages-$CIBUILD_STACK-{{checksum "$SPM_RESOLVED_PATH"}}
          skip_on_exact_hit: true
          cache_paths: [ ~/Library/Developer/cibuild/cibuild-derived-data/build-app/SourcePackages ]
        - cache_key: compilecache-$CIBUILD_STACK
          cache_paths: [ ~/Library/Developer/cibuild/compilation-cache ]
```

---
### crashlytics-symbols-upload@1.0.0
**Platform:** All

> Uploads the dSYMs of an iPhone archive to Firebase Crashlytics, so crash reports show readable stack traces, with Firebase's upload-symbols (as the Firebase iOS SDK 13.3.0 ships it, pinned by its sha256, kept in the user's cache folder, no admin rights). iPhone only: on Android the project's own Crashlytics Gradle plugin uploads the mapping file during the build, and a later upload would either repeat it or, when the plugin's upload is off, never match (the app then carries a blank mapping file id). So on an Android build the step downloads and uploads nothing, says so in one line and succeeds; it can stay in a workflow for either platform. Needs only the Firebase app id (FIREBASE_APP_ID, the same variable firebase-app-distribution-deploy reads), checked on both platforms; the tool takes no credential. A build with nothing to upload (no dSYMs, an app without Crashlytics) is told in one line and the step succeeds. Skipped in local mode.

**Agent Notes:** Place after the step that builds the app: xcode-archive on iPhone (the dSYM zip CIBUILD_DSYM_PATH, else CIBUILD_XCARCHIVE_PATH/dSYMs); symbols_path names another dSYM folder or zip. On an Android build it prints "On Android, the project's Crashlytics Gradle plugin uploads the mapping file during the build, so this step has nothing to do.", sets CIBUILD_CRASHLYTICS_SYMBOLS to none and succeeds, whatever the app id's platform and whether a mapping file exists. An empty or malformed FIREBASE_APP_ID fails on both platforms; an Android app id after an iPhone build fails. On a machine that is not a Mac, iPhone dSYMs (symbols_path with an iOS app id) fail: upload-symbols runs only on macOS. An app without FirebaseCrashlytics in it gets one line and a success. Any refusal fails the step with the tool's own words. After the upload it prints one line, "▸ INVARN_CRASHLYTICS_SYMBOLS_UPLOAD:" followed by a JSON object: status "uploaded", platform (iphone), kind (dsyms), app_id, file.

**Requires:** commands: `curl`, `node`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| app_id_var | no | `FIREBASE_APP_ID` | Variable holding the Firebase app id (1:<project number>:ios:<hex>); on an iPhone build it must be the iOS app's |
| symbols_path | no | - | The dSYMs to upload, a folder or zip. Default: $CIBUILD_DSYM_PATH, else the archive's dSYMs folder |

**Outputs:** `CIBUILD_CRASHLYTICS_SYMBOLS`

**Example:**
```yaml
- crashlytics-symbols-upload@1.0.0: {}
```

---
### fastlane@1.0.0
**Platform:** All

> Runs a fastlane lane with Gemfile/Bundler detection. Automatically uses bundle exec when a Gemfile with the fastlane gem is detected. Optionally updates the fastlane gem before execution. On a Mac it picks a Ruby that can run fastlane, not macOS's own Ruby 2.6, and the log names that Ruby and the fastlane version.

**Agent Notes:** Use after git-clone and any dependency installation steps. The lane input is required. If your Fastfile is not in the repo root, set work_dir to the parent directory of the fastlane directory. Provisioning profiles fastlane installs (match, sigh) land where xcodebuild reads them, even when $HOME is a scratch folder ($CIBUILD_USER_HOME names the real home). On a Mac, bundle install, bundle exec and the fastlane update run under the Ruby cocoapods-install picks: Homebrew's ruby@3.3, or Homebrew's ruby when Gemfile.lock (RUBY VERSION) or .ruby-version names its version. With neither, a Ruby 3 or newer first on PATH is used, and without one the step fails and says what it looked for. Gems go to a folder of the build's own. With no fastlane in the Gemfile, the newest one is installed on every build; set update_fastlane to false to run the fastlane the machine has, which is quicker and needs no Ruby. With fastlane in the Gemfile, false skips bundle install, so an earlier step must have installed the gems.

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| lane | yes | - | Fastlane lane to run |
| work_dir | no | - | Working directory (parent of fastlane directory) |
| update_fastlane | no | `true` | Before the run, install the newest fastlane, or run bundle install when the Gemfile names fastlane (true/false) |
| verbose_log | no | `no` | Enable verbose logging (yes/no) |
| enable_cache | no | `yes` | Enable collecting files to be included in build cache (yes/no) |

**Example:**
```yaml
- fastlane@1.0.0:
    inputs:
      lane: "ios release"
      work_dir: "./ios"
```

---
### file@1.0.0
**Platform:** All

> Writes a secret file (certificate, keystore, JSON key) to a target path at runtime. The file content is stored in .cibuild-secrets.json and base64-encoded into the generated script.

**Agent Notes:** Writes a secret file (certificate, keystore, JSON key) to a target path at runtime. Content is stored in .cibuild-secrets.json and base64-encoded into the generated script. Use for provisioning profiles, signing keys, service account files, etc.

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| target_path | yes | - | Destination path where the file will be written |
| var_name | yes | - | Environment variable name derived from the target filename |
| content | yes | - | File content (stored as a secret, base64-encoded at runtime) |

**Example:**
```yaml
- file@1.0.0:
    inputs:
      target_path: "$HOME/certs/distribution.p12"
      var_name: DISTRIBUTION_P12
      content: "$DISTRIBUTION_P12"
```

---
### firebase-app-distribution-deploy@1.0.0
**Platform:** All

> Sends the built app to testers through Firebase App Distribution, for Android (APK or app bundle) and iOS (ipa) alike: uploads the file to the Firebase app, waits until the service has processed it, sets the release notes when there are any, and hands the release to the tester groups when there are any. Calls the Firebase App Distribution REST API v1 itself with bash, curl and node: no Firebase command line tool and nothing installed. Needs the Firebase app id (FIREBASE_APP_ID) and a service account key (FIREBASE_SERVICE_ACCOUNT_JSON, a secret); both are checked before anything is uploaded. Release notes over 16384 characters are refused before the upload. Skipped in local mode.

**Agent Notes:** Place after the step that makes the app file: gradle-build on Android (CIBUILD_APK_PATH, else CIBUILD_AAB_PATH), xcode-archive with an ad hoc or development export on iOS (CIBUILD_IPA_PATH). The app id's platform (…:android:… or …:ios:…) decides which file is taken; app_path names another. An app bundle needs the Firebase project linked to Google Play; the step asks first and says so in plain words. Tester groups (FIREBASE_TESTER_GROUPS) are group aliases from the console's Testers & Groups page, separated by commas, spaces or lines; with none the release is uploaded and handed to no one, and the log says so. Release notes: the text in FIREBASE_RELEASE_NOTES, else the file at release_notes_path, else none; a missing notes file is no notes. Nothing is made from commits. Any refusal fails the step with the service's own words. After the upload it prints one line, "▸ INVARN_FIREBASE_APP_DISTRIBUTION_UPLOAD:" followed by a JSON object: status "uploaded", app_id, release_id, version, build_version, result (created, updated or unmodified), console_url, testing_url and groups (the groups it was handed to; empty when none). The line is printed also when the notes or groups are refused after the upload. The key and the access token never reach the log, a command line or a file outside the step's private folder, which is removed on every exit.

**Requires:** commands: `curl`, `node`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| app_id_var | no | `FIREBASE_APP_ID` | Variable holding the Firebase app id (1:<project number>:android:<hex> or 1:<project number>:ios:<hex>) |
| service_account_json_var | no | `FIREBASE_SERVICE_ACCOUNT_JSON` | Secret holding the service account key JSON; its account needs the Firebase App Distribution Admin role |
| groups_var | no | `FIREBASE_TESTER_GROUPS` | Variable holding the tester group aliases, separated by commas, spaces or lines. Empty: the release is uploaded and handed to no one |
| release_notes_var | no | `FIREBASE_RELEASE_NOTES` | Variable holding the release notes text (at most 16384 characters). Empty: the file at release_notes_path, else no notes |
| release_notes_path | no | - | A file of release notes, read when the notes variable is empty. A missing file means no notes |
| app_path | no | - | The app file to upload. Default: $CIBUILD_IPA_PATH for an iOS app; $CIBUILD_APK_PATH, else $CIBUILD_AAB_PATH, for an Android app |

**Outputs:** `CIBUILD_FIREBASE_RELEASE_ID`, `CIBUILD_FIREBASE_RELEASE_URL`, `CIBUILD_FIREBASE_TESTING_URL`

**Example:**
```yaml
- firebase-app-distribution-deploy@1.0.0: {}
```

---
### flutter-build@1.0.0
**Platform:** All

> Builds a Flutter project for iOS, Android, or both. Supports APK, AAB, .app, and .xcarchive output types with configurable build params.

**Agent Notes:** Use after flutter-installer and git-clone. Set platform to ios, android, or both. For iOS, the build uses --no-codesign by default — use certificate-installer and xcode-archive for signed builds.

**Requires:** commands: `flutter` | steps: `flutter-installer`, `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Flutter project |
| platform | no | `both` | Platform to build: ios | android | both |
| additional_build_params | no | - | Additional flutter build parameters |
| ios_output_type | no | `app` | iOS output type: app | archive |
| android_output_type | no | `apk` | Android output type: apk | appbundle |
| ios_additional_params | no | `--release` | Additional iOS build params |
| android_additional_params | no | `--release` | Additional Android build params |
| is_debug_mode | no | `false` | Enable debug mode for verbose logs (true/false) |

**Outputs:** `CIBUILD_APK_PATH`, `CIBUILD_AAB_PATH`, `CIBUILD_APP_DIR_PATH`

**Example:**
```yaml
- flutter-build@1.0.0:
    inputs:
      platform: "android"
      android_output_type: "appbundle"
```

---
### flutter-installer@1.0.0
**Platform:** All

> Installs or activates a Flutter SDK version. Clones the Flutter repo, switches to the requested channel or tag, runs flutter precache and flutter doctor.

**Agent Notes:** Use before flutter-build or flutter-test. Specify a channel (stable, beta, master) or a specific version tag (e.g. 3.16.0).

**Requires:** commands: `git`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| version | no | `stable` | Flutter SDK version or channel (stable, beta, master, or specific version) |
| installation_path | no | `$HOME/flutter` | Path to install the Flutter SDK |

**Outputs:** `CIBUILD_FLUTTER_SDK_PATH`

**Example:**
```yaml
- flutter-installer@1.0.0:
    inputs:
      version: "stable"
```

---
### flutter-test@1.0.0
**Platform:** All

> Runs flutter test with optional code coverage collection. Exports the coverage file path for downstream steps.

**Agent Notes:** Use after flutter-installer and git-clone. Enable coverage with generate_code_coverage_files to produce lcov.info.

**Requires:** commands: `flutter` | steps: `flutter-installer`, `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Flutter project |
| additional_params | no | - | Additional flutter test parameters |
| generate_code_coverage_files | no | `false` | Enable coverage collection (true/false) |

**Outputs:** `CIBUILD_FLUTTER_COVERAGE_PATH`

**Example:**
```yaml
- flutter-test@1.0.0:
    inputs:
      generate_code_coverage_files: "true"
```

---
### generate-changelog@1.0.0
**Platform:** All

> Generates a changelog from git commit history since the last tag. Ignores merge commits. Falls back to all commits if no tags exist.

**Agent Notes:** Use after git-clone. The changelog is written to a file and exported as CIBUILD_CHANGELOG. Useful before github-release or deploy steps.

**Requires:** commands: `git` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| changelog_path | no | `./CHANGELOG.md` | Path to write the changelog file |
| working_dir | no | `.` | Working directory containing the git repo |

**Outputs:** `CIBUILD_CHANGELOG`

**Example:**
```yaml
- generate-changelog@1.0.0:
    inputs:
      changelog_path: "./artifacts/CHANGELOG.md"
```

---
### git-clone@1.0.0
**Platform:** All

> Locates the source checkout already on disk and records its commit as environment variables. Does not perform a clone — on a runner the dispatched commit is checked out before any step runs; locally it is your working copy.

**Agent Notes:** Does NOT clone and there is no longer any reason to include it. Every variable it exports is already set by cibuild at startup from the same checkout (CIBUILD_SOURCE_DIR, CIBUILD_GIT_COMMIT and the GIT_CLONE_COMMIT_* family), every step that uses CIBUILD_SOURCE_DIR falls back to the current directory, and the commit hash, author and subject are printed in the run banner of every build whether or not this step is present. All inputs are ignored — setting any of them raises a validation warning naming it. Omit the step. On a runner the checkout is always shallow (depth 1) and recurses submodules; it carries no LFS objects, no tags and no history beyond the dispatched commit. That is a runner property, not something this step can change.

**Requires:** commands: `git`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| repository | no | `$GIT_REPOSITORY_URL` | Ignored — no clone is performed; the checkout already exists |
| clone_url | no | - | Ignored — Bitrise's name for `repository`, accepted so a migrated step still parses |
| branch | no | `$GIT_BRANCH or main` | Ignored — on a runner the dispatched ref is checked out, not this value |
| clone_depth | no | `0` | Ignored — no clone is performed; a runner checkout is always depth 1 |
| clone_into_dir | no | `.` | Ignored — the checkout location is not chosen by this step |

**Outputs:** `CIBUILD_SOURCE_DIR`, `GIT_CLONE_COMMIT_HASH`, `CIBUILD_GIT_COMMIT`, `GIT_CLONE_COMMIT_AUTHOR_NAME`, `GIT_CLONE_COMMIT_AUTHOR_EMAIL`, `GIT_CLONE_COMMIT_COMMITER_NAME`, `GIT_CLONE_COMMIT_COMMITER_EMAIL`, `GIT_CLONE_COMMIT_MESSAGE_SUBJECT`, `GIT_CLONE_COMMIT_MESSAGE_BODY`

**Example:**
```yaml
- git-clone@1.0.0: {}
```

---
### github-release@1.1.0
**Platform:** All

> Creates a GitHub release with optional artifact attachments. Supports draft and pre-release, a title, notes from body or a changelog file, and files to attach. When the tag already has a published release the step stops, naming it. Since 1.1.0 it calls the code host's REST API itself (curl and node): no command line tool for the code host, nothing installed, the same on a Mac and on Linux. With files to attach, the release is made as a draft and published once every file is attached; a refused file removes it again. Since 1.1.0 the tag is put on the commit the build checked out (git-clone's GIT_CLONE_COMMIT_HASH, else the checkout's HEAD), not on the default branch's head. A tag that already exists on that commit (a build started by pushing the tag) is used as it is; one on another commit stops the step before anything is published. Since 1.1.0 no notes means no notes: with no body (absent or empty) and no changelog_path the release is published with an empty body, and the code host is not asked to generate notes. 1.0.0 asked for generated notes then; generate_notes true asks for them again.

**Agent Notes:** Use after generate-changelog or at the end of a release workflow. Requires GITHUB_TOKEN environment variable or api_token input; the token is read when the step runs and never printed. Skipped in local mode.

**Versions:** base 1.0.0, then 1.1.0

**Requires:** commands: `curl`, `node` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| repository_url | no | - | GitHub repository (owner/repo, or its address). Read from the checkout's origin remote if not set. |
| tag | yes | - | Release tag name |
| name | no | - | Release title (defaults to tag) |
| body | no | - | Release body / notes, sent as written ($NAME or ${NAME} alone is read when the step runs). Empty or absent: no notes |
| changelog_path | no | - | Path to changelog file to use as body (alternative to body) |
| draft | no | `false` | Create as draft release (true/false) |
| pre_release | no | `false` | Mark as pre-release (true/false) |
| files_to_upload | no | - | File paths to attach as release assets (newline-separated; $VARIABLES are read when the step runs; a file that is not there is named and left out) |
| api_token | no | `$GITHUB_TOKEN` | GitHub API token, or the variable that holds it ($NAME), read when the step runs |
| generate_notes | no | `false` | Ask the code host to generate notes from commits when there is no body and no changelog_path (true/false) |

**Outputs:** `CIBUILD_RELEASE_URL`

**Example:**
```yaml
- github-release@1.1.0:
    inputs:
      tag: "v1.0.0"
      name: "Release 1.0.0"
      changelog_path: "./CHANGELOG.md"
      files_to_upload: |
        ./artifacts/app-release.apk
        ./artifacts/app-release.ipa
```

---
### script@1.0.0
**Platform:** All

> Executes an arbitrary script using the specified runner. Supports bash, python, ruby, node, or any interpreter available on the system.

**Agent Notes:** Execute arbitrary bash/python/ruby/node scripts. Use for custom build logic not covered by other steps. Set runner_bin to python/ruby/node for non-bash scripts. A bash script that installs a provisioning profile under $HOME/Library installs it where xcodebuild reads it, even when $HOME is a scratch folder ($CIBUILD_USER_HOME names the real home). A bash script has the Java the Gradle steps run on, in JAVA_HOME and on PATH: the one of an earlier set-java-version step, else of the pipeline file's envs, else the one ci was started with, else the login shell's. A python, ruby or node script has every value earlier steps saved with envman add in its environment (os.environ, ENV, process.env), and the same Java, but nothing of the login shell; it cannot save values itself with envman.

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| content | yes | - | The script content to execute |
| working_dir | no | - | Working directory for script execution |
| runner_bin | no | `bash` | Interpreter binary to run the script |

**Example:**
```yaml
- script@1.0.0:
    inputs:
      content: |
        echo "Hello from CI"
        npm install
        npm test
```

---
### sentry-symbols-upload@1.0.0
**Platform:** All

> Uploads the crash symbols the build already made to Sentry, so crash reports show readable stack traces: the R8 / ProGuard mapping file of an Android build, or the dSYMs of an iPhone archive. Runs Sentry's own command line tool (sentry 4.8.0), pinned by version and by the sha256 Sentry's release registry lists for each machine's file, downloaded from downloads.sentry-cdn.com into the user's cache folder, no admin rights. Needs a Sentry auth token (SENTRY_AUTH_TOKEN, a secret), the organization slug (SENTRY_ORG) and the project slug (SENTRY_PROJECT); SENTRY_URL names a self-hosted server. All are checked before anything is downloaded. A build that made no symbols (no minification on Android, no dSYMs on iPhone) is told in one line and the step succeeds. Skipped in local mode.

**Agent Notes:** Place after the step that builds the app: gradle-build on Android (the mapping file it keeps, CIBUILD_MAPPING_PATH), xcode-archive on iPhone (the dSYM zip CIBUILD_DSYM_PATH, else CIBUILD_XCARCHIVE_PATH/dSYMs). The platform is taken from what the build steps handed on; symbols_path names another mapping file, dSYM folder or zip. Android: the mapping is uploaded under the ProGuard UUID the app carries (io.sentry.ProguardUuids in assets/sentry-debug-meta.properties, written by Sentry's Gradle plugin), read from the built APK or app bundle; when the app carries none, under the UUID of the mapping's content, and the log says so. iPhone: the dSYMs are uploaded and the step waits up to 300 seconds for Sentry to process them. Any refusal fails the step with Sentry's own words: a token Sentry does not take, a token without permission, an unknown organization or project, a file Sentry cannot use. After the upload it prints one line, "▸ INVARN_SENTRY_SYMBOLS_UPLOAD:" followed by a JSON object: status "uploaded", platform (android or iphone), kind (mapping or dsyms), org, project, file, and uuids when the app carried them. The token reaches the tool in its environment only, never a command line, a file or the log.

**Requires:** commands: `curl`, `node`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| auth_token_var | no | `SENTRY_AUTH_TOKEN` | Secret holding the Sentry auth token (an organization token, scope org:ci) |
| org_var | no | `SENTRY_ORG` | Variable holding the Sentry organization slug |
| project_var | no | `SENTRY_PROJECT` | Variable holding the Sentry project slug |
| url_var | no | `SENTRY_URL` | Variable holding the address of a self-hosted Sentry server. Not set: sentry.io. A line for it under envs that gives no address stops the step when a credential comes from envs or a stored secret |
| symbols_path | no | - | The symbols to upload. Default: $CIBUILD_MAPPING_PATH on Android; $CIBUILD_DSYM_PATH, else the archive's dSYMs folder, on iPhone |

**Outputs:** `CIBUILD_SENTRY_SYMBOLS`

**Example:**
```yaml
- sentry-symbols-upload@1.0.0: {}
```

---
### slack@1.0.0
**Platform:** All

> Sends a Slack notification via an incoming webhook. Supports custom message text, channel override, and color-coded attachments. Skipped in local mode.

**Agent Notes:** Sends Slack notification via webhook. Skipped in local mode. Typically the last step in a workflow (often with is_always_run: true). webhook_url and channel can be set via SLACK_WEBHOOK_URL and SLACK_CHANNEL env vars/secrets.

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| webhook_url | yes | - | Slack incoming webhook URL |
| channel | no | - | Slack channel to post to (overrides webhook default) |
| text | no | - | Plain text message content |
| message | no | - | Rich message content (attachment text) |
| color | no | `good` | Attachment sidebar color (good, warning, danger, or hex) |

**Example:**
```yaml
- slack@1.0.0:
    is_always_run: true
    inputs:
      webhook_url: "$SLACK_WEBHOOK_URL"
      channel: "#builds"
      text: "Build finished: $CIBUILD_BUILD_STATUS"
      color: "good"
```

---
### app-store-deploy@1.1.0
**Platform:** iOS

> Uploads an IPA to App Store Connect or TestFlight using fastlane deliver. Requires Apple API key credentials for authentication. Never prompts and never waits for Apple's processing. After a successful upload it prints one result line with the version, build number, bundle id and the app's App Store Connect id. Automatically skipped when running in local mode.

**Agent Notes:** Uploads IPA to App Store Connect / TestFlight using fastlane deliver. Requires Apple API key credentials (APPLE_API_KEY_ID, APPLE_API_ISSUER_ID, APPLE_API_KEY_PATH as secrets). Use after xcode-archive. Skipped automatically in local mode since App Store uploads are not meaningful outside CI. The upload is non-interactive (--force, nothing on stdin) and does not wait for processing unless submit_for_review is yes. When submit_for_review is no (TestFlight only) it passes --run_precheck_before_submit false and --skip_app_version_update true, unless options sets either flag. After a successful upload the log carries one line `▸ INVARN_APP_STORE_UPLOAD:{"status":"uploaded","version":"…","build_number":"…","bundle_id":"…","app_id":"…"}`; version and build number are read from the ipa's main app, and app_id is the app_id input or $APP_STORE_APP_ID, else looked up once by bundle id with the same API key (its TestFlight page is https://appstoreconnect.apple.com/apps/<app_id>/testflight). Any field that cannot be read is left out; a failed lookup never fails the step. A failed upload prints no such line and fails the step with fastlane's reason in the log.

**Versions:** base 1.1.0

**Requires:** commands: `fastlane` | steps: `xcode-archive`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| ipa_path | no | `$CIBUILD_IPA_PATH` | Path to the IPA file to upload |
| api_key_id | no | - | App Store Connect API Key ID |
| api_issuer | no | - | App Store Connect API Issuer ID |
| api_key_path | no | - | Path to the .p8 private key file for App Store Connect API |
| team_id | no | - | Apple Developer team ID |
| app_id | no | - | App Store Connect app ID; defaults to $APP_STORE_APP_ID, else looked up by bundle id after the upload |
| bundle_id | no | - | App bundle identifier (e.g. com.example.MyApp); defaults to $APP_BUNDLE_ID, else read from the ipa |
| platform | no | `ios` | Platform to upload for (ios, appletvos, osx) |
| skip_metadata | no | `yes` | Skip uploading metadata (yes/no) |
| skip_screenshots | no | `yes` | Skip uploading screenshots (yes/no) |
| submit_for_review | no | `no` | Automatically submit the build for review after upload (yes/no) |
| options | no | - | Additional options passed to fastlane deliver |
| verbose_log | no | `no` | Enable verbose logging for fastlane (yes/no) |

**Example:**
```yaml
- app-store-deploy@1.1.0:
    inputs:
      ipa_path: build/ipa/MyApp.ipa
      api_key_id: "ABC123"
      api_issuer: "def456-gh78-ij90"
      api_key_path: ./AuthKey.p8
      submit_for_review: "no"
```

---
### carthage@1.0.0
**Platform:** iOS

> Runs a Carthage command (bootstrap, update, or build) to download and build iOS/macOS dependencies. Supports GitHub access token to avoid rate limits and additional Carthage options.

**Agent Notes:** Use for managing Carthage dependencies. Place after git-clone. Prefer bootstrap over update for reproducible builds and caching. Pass --platform ios via carthage_options to speed up builds.

**Requires:** commands: `carthage` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| carthage_command | no | `bootstrap` | Carthage command to run (bootstrap, update, or build) |
| carthage_options | no | - | Additional options for the carthage command (e.g. --platform ios) |
| github_access_token | no | - | GitHub personal access token to avoid rate limiting |
| verbose | no | `false` | Enable verbose Carthage logging |

**Example:**
```yaml
- carthage@1.0.0:
    inputs:
      carthage_command: bootstrap
      carthage_options: "--platform ios --use-xcframeworks"
```

---
### certificate-installer@1.1.0
**Platform:** iOS

> Installs Apple code signing certificates (.p12) and provisioning profiles into a macOS keychain for Xcode builds. Each certificate and profile may be given as base64 contents, as a plain local path, as a file:// path or as a link; several are allowed. By default the step creates its own temporary keychain and adds it to the keychain search list without making it the default keychain.

**Agent Notes:** Use before xcode-archive or any step that requires code signing. Maps from Bitrise certificate-and-profile-installer step. Base64 contents are written into the script and decoded on the machine: no download and no file step. Certificates are installed base64 ones first, then certificate_url ones, and certificate_passphrase is matched to them in that order. provisioning_profiles_base64 takes one profile per line. An input that is left out is read from the variable its description names when the pipeline has it, and is otherwise empty; nothing is installed when nothing is given. Provisioning profiles are installed by UUID to ~/Library/MobileDevice/Provisioning Profiles/ and ~/Library/Developer/Xcode/UserData/Provisioning Profiles/, where ~ is the user's real home ($CIBUILD_USER_HOME when set, which xcodebuild reads even when $HOME is a scratch folder), and also under $HOME when that differs. The keychain used is exported as CIBUILD_KEYCHAIN_PATH.

**Versions:** base 1.1.0

**Requires:** commands: `security`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| certificate_base64 | no | - | Base64 contents of .p12 certificate(s), pipe-separated; read from $IOS_SIGNING_CERTIFICATE_BASE64 when left out |
| certificate_url | no | - | Certificate file(s), pipe-separated: a link, a file:// path or a plain local path; read from $CIBUILD_CERTIFICATE_URL when left out |
| certificate_passphrase | no | - | Certificate passphrase(s), pipe-separated: base64 certificates first, then certificate_url ones; read from $CIBUILD_CERTIFICATE_PASSPHRASE, else $IOS_SIGNING_CERTIFICATE_PASSWORD, when left out |
| provisioning_profiles_base64 | no | - | Base64 contents of provisioning profiles, one profile per line; read from $IOS_SIGNING_PROFILES_BASE64 when left out |
| provisioning_profile_url | no | - | Provisioning profile file(s), pipe-separated: a link, a file:// path or a plain local path; read from $CIBUILD_PROVISION_URL when left out |
| keychain_path | no | - | Keychain to install into; when left out, a new temporary keychain |
| keychain_password | no | - | Keychain password; read from $CIBUILD_KEYCHAIN_PASSWORD when left out, else a random one |
| note | no | - | Lines printed first in the step's log, as given (for example what was made for this build); read from $CIBUILD_SIGNING_NOTE when left out |
| verbose | no | `false` | Enable verbose logging |

**Outputs:** `CIBUILD_KEYCHAIN_PATH`

**Example:**
```yaml
- certificate-installer@1.1.0:
    inputs:
      certificate_base64: "$IOS_SIGNING_CERTIFICATE_BASE64"
      certificate_passphrase: "$IOS_SIGNING_CERTIFICATE_PASSWORD"
      provisioning_profiles_base64: "$IOS_SIGNING_PROFILES_BASE64"
```

---
### cocoapods-install@1.0.0
**Platform:** iOS

> Runs CocoaPods pod install or pod update to install iOS/macOS dependencies. Auto-detects Gemfile and uses bundle exec when cocoapods gem is present. Determines working directory from source_root_path or CIBUILD_SOURCE_DIR.

**Agent Notes:** Use for installing CocoaPods dependencies. Place after git-clone. If the project uses a Gemfile with cocoapods, the step automatically runs bundle exec pod install. Use command: update to update all pods.

**Requires:** commands: `pod` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| command | no | `install` | CocoaPods command to run (install or update) |
| source_root_path | no | `$CIBUILD_SOURCE_DIR` | Directory containing the Podfile |
| podfile_path | no | - | Explicit path to Podfile (overrides source_root_path) |
| verbose | no | `false` | Enable verbose CocoaPods logging |

**Example:**
```yaml
- cocoapods-install@1.0.0:
    inputs:
      command: install
      source_root_path: "."
```

---
### export-xcarchive@1.0.0
**Platform:** iOS

> Exports an IPA from an existing .xcarchive file using xcodebuild -exportArchive. Supports development, app-store, ad-hoc, and enterprise distribution methods; Xcode is sent their current names (debugging, app-store-connect, release-testing), which are accepted as input too.

**Agent Notes:** Use after xcode-archive or any step that produces a .xcarchive. Allows creating multiple IPA exports from the same archive with different distribution methods. Automatic code signing is not supported — use certificate-installer before this step.

**Requires:** commands: `xcodebuild`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| archive_path | yes | `$CIBUILD_XCARCHIVE_PATH` | Path to .xcarchive file |
| product | no | `app` | Product to export: app | app-clip |
| distribution_method | no | `development` | Export method: development | ad-hoc | app-store | enterprise, or the current names debugging | release-testing | app-store-connect. Xcode is always sent the current name. |
| compile_bitcode | no | `yes` | Recompile from bitcode for non-App Store (yes/no) |
| upload_bitcode | no | `yes` | Include bitcode for App Store (yes/no) |
| export_options_plist_content | no | - | Custom ExportOptions.plist content (overrides generated plist) |
| verbose_log | no | `no` | Enable verbose logging (yes/no) |

**Outputs:** `CIBUILD_IPA_PATH`, `CIBUILD_DSYM_PATH`

**Example:**
```yaml
- export-xcarchive@1.0.0:
    inputs:
      archive_path: "$CIBUILD_XCARCHIVE_PATH"
      distribution_method: "ad-hoc"
```

---
### ios-archive@1.0.0
**Platform:** iOS

> Creates an IPA file from a .app bundle by packaging it into the standard Payload/ directory structure and zipping the result. This is a lightweight archiving step that does not invoke xcodebuild archive or handle code signing and export options.

**Agent Notes:** Creates an IPA from a .app bundle by zipping into Payload/ structure. Use after the xcodebuild step that produces a .app in the build products directory. For the full archive+export flow with code signing and ExportOptions.plist generation, use xcode-archive instead.

**Requires:** commands: `zip`, `xcodebuild` | steps: `xcodebuild`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| app_path | yes | - | Path to the .app bundle to package into an IPA |
| output_path | no | `artifacts` | Directory where the IPA file will be written |
| output_name | no | - | Custom file name for the generated IPA (without extension) |

**Example:**
```yaml
- ios-archive@1.0.0:
    inputs:
      app_path: build/Build/Products/Release-iphoneos/MyApp.app
      output_path: artifacts
```

---
### ios-build-number@1.1.0
**Platform:** iOS

> Sets the build number the archive gets, from one of two sources: the next number after the highest one already uploaded to App Store Connect for the app's current version (the version name ios-version-name set, when it ran before), or a number it is given. Off by default. No project file is edited and the marketing version is never changed: the number is handed to xcode-archive, which passes it to Xcode as the CURRENT_PROJECT_VERSION build setting, so projects with a generated Info.plist get it too.

**Agent Notes:** Place before xcode-archive, and after ios-version-name when that is used. Nothing happens unless source is set: source off (default) leaves the project's own build number. source app-store-connect reads the app target's bundle id and version from the project's build settings (project_path, scheme, configuration; a version written plainly in the Info.plist wins over MARKETING_VERSION). When ios-version-name ran before it and set a version name (CIBUILD_ARCHIVE_VERSION_NAME), that name is the version instead, since it is the one the ipa carries; the log says which version was numbered for and where it came from (this holds for every pinned version). It asks App Store Connect with the API key app-store-deploy uses (APPLE_API_KEY_ID, APPLE_API_ISSUER_ID, APPLE_API_KEY_PATH) for every build uploaded for that version, and uses the next number after the highest (1 when none; a dotted number goes up in its last part). Any failed lookup stops the step with a plain message and never guesses. It is not asked in local mode. source given uses build_number as it is (default $CIBUILD_BUILD_NUMBER, the build's own number). An Info.plist that writes CFBundleVersion as a plain number rather than $(CURRENT_PROJECT_VERSION) keeps that number.

**Versions:** base 1.1.0

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| source | no | `off` | off (the project's own number stands) | app-store-connect (the next number after the highest uploaded for the app's current version, or for the version name ios-version-name set; 1 when none) | given (build_number as it is) |
| build_number | no | `$CIBUILD_BUILD_NUMBER` | given: the build number to use (up to three whole numbers joined by dots, or one $VARIABLE) |
| project_path | no | - | app-store-connect: path to the .xcodeproj or .xcworkspace whose build settings hold the app's bundle id and version |
| scheme | no | - | app-store-connect: the scheme whose app target is read |
| configuration | no | `Release` | app-store-connect: build configuration to read the build settings of |
| api_key_id | no | - | app-store-connect: App Store Connect API key ID; defaults to $APPLE_API_KEY_ID |
| api_issuer | no | - | app-store-connect: API key issuer UUID; defaults to $APPLE_API_ISSUER_ID |
| api_key_path | no | - | app-store-connect: base64-encoded (or PEM) .p8 key content; defaults to $APPLE_API_KEY_PATH |

**Outputs:** `CIBUILD_ARCHIVE_BUILD_NUMBER`

**Example:**
```yaml
- ios-build-number@1.0.0:
    inputs:
      source: app-store-connect
      project_path: MyApp.xcworkspace
      scheme: MyApp
- ios-build-number@1.0.0:
    inputs:
      source: given
      build_number: "$CIBUILD_BUILD_NUMBER"
```

---
### ios-resign@1.0.0
**Platform:** iOS

> Signs a finished ipa again with another certificate and other provisioning profiles, without building the app again (for example to add a tester's phone to an ad hoc build). The app and every nested target in it (app extensions, a watch app, an App Clip, frameworks and libraries) are signed again, innermost first, and the entitlements follow the new profiles. The new ipa is written to the deploy folder, where artifacts are collected.

**Agent Notes:** Run certificate-installer first: it installs the certificate and the profiles this step signs with. Give one appId=ProfileName line for the app and one for each nested app target (provisioning_profiles; read from IOS_SIGNING_PROFILE_LINES when left out); each profile is found among the installed ones by name. The certificate is signing_identity, or else the installed one of the profiles' team: Development when the app's profile allows debugging, Distribution otherwise (CIBUILD_KEYCHAIN_PATH is searched when set). Every app target is checked before anything is signed, and the step stops naming the target when its bundle id has no line, the named profile is not installed, is for another app id or has expired, or the target uses an entitlement (or an app group, iCloud container or other listed value) the new profile does not allow. The new entitlements are the profile's, with wildcards settled from the app's own values moved to the new team. The app id and version are never changed. The new ipa's path is published as CIBUILD_RESIGNED_IPA_PATH; ipa_path defaults to the CIBUILD_IPA_PATH xcode-archive publishes.

**Requires:** commands: `codesign`, `security`, `unzip`, `zip` | steps: `certificate-installer`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| ipa_path | no | `$CIBUILD_IPA_PATH` | The ipa to sign again |
| provisioning_profiles | no | - | 'appId=ProfileName' lines, one for the app and one for each nested app target (extensions, watch app); the profiles must be installed (certificate-installer). Defaults to $IOS_SIGNING_PROFILE_LINES |
| signing_identity | no | - | Certificate to sign with (its name or SHA-1); default the installed certificate of the profiles' team, Development for a profile that allows debugging, Distribution otherwise |
| output_name | no | - | Name of the new ipa, without .ipa; default '<name of the ipa>-resigned'. Written to the deploy folder |

**Outputs:** `CIBUILD_RESIGNED_IPA_PATH`

**Example:**
```yaml
- certificate-installer@1.1.0:
    inputs:
      certificate_base64: "$IOS_SIGNING_CERTIFICATE_BASE64"
      certificate_passphrase: "$IOS_SIGNING_CERTIFICATE_PASSWORD"
      provisioning_profiles_base64: "$IOS_SIGNING_PROFILES_BASE64"
- ios-resign@1.0.0:
    inputs:
      ipa_path: build/MyApp.ipa
      provisioning_profiles: |
        com.example.myapp=MyApp Ad Hoc
        com.example.myapp.widget=MyApp Widget Ad Hoc
      output_name: MyApp-testers
```

---
### ios-version-name@1.0.0
**Platform:** iOS

> Sets the version name (the marketing version users see) the archive gets. Empty leaves the project's own. No project file is edited and the build number is never changed: the version is handed to xcode-archive, which passes it to Xcode as the MARKETING_VERSION build setting, so projects with a generated Info.plist get it too, and writes it into the archived app when its Info.plist gives its own version.

**Agent Notes:** Place before xcode-archive. version_name is a version or one $VARIABLE holding it; empty (left out, or a variable holding nothing) leaves the project's own version and publishes nothing. A version is up to three whole numbers joined by dots (2.5.0), as CFBundleShortVersionString allows; anything else stops the step with a plain reason. An Info.plist that writes CFBundleShortVersionString as a plain value rather than $(MARKETING_VERSION) gets the name too: xcode-archive writes it into the archived app (and its app extensions that hold a version) before the export signs it, never into the checkout. Pair with ios-build-number to set the build number; each leaves the other alone. Place it before ios-build-number: App Store Connect is then asked about this version's builds, the version the ipa carries.

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| version_name | no | - | The version name to use (up to three whole numbers joined by dots, e.g. 2.5.0), or one $VARIABLE; empty leaves the project's own |

**Outputs:** `CIBUILD_ARCHIVE_VERSION_NAME`

**Example:**
```yaml
- ios-version-name@1.0.0:
    inputs:
      version_name: "$IOS_VERSION_NAME"
```

---
### ota-install@1.0.0
**Platform:** iOS

> Generates a manifest.plist and prints the install link for over-the-air (OTA) iOS app installation via the itms-services:// protocol. The IPA and manifest must be hosted at user-provided HTTPS URLs.

**Agent Notes:** Generates manifest.plist and prints the install link for OTA distribution via itms-services://. The IPA and manifest must be hosted at user-provided HTTPS URLs. Use after xcode-archive. Optionally renders a QR code in the terminal if qrencode is installed, drawn on the build machine; the install link is never sent to an outside service. The generated manifest.plist references the ipa_url so the device can download and install the build directly. The QR image output is kept for compatibility and is always empty.

**Requires:** steps: `xcode-archive`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| ipa_url | yes | - | Public HTTPS URL where the IPA will be hosted |
| manifest_url | no | - | Public HTTPS URL where the manifest.plist will be hosted; derived from ipa_url if omitted |
| bundle_id | yes | - | CFBundleIdentifier of the app (e.g. com.example.MyApp) |
| bundle_version | yes | - | CFBundleShortVersionString of the app (e.g. 1.0.0) |
| title | yes | - | Display title shown during OTA installation |
| ipa_path | no | - | Local path to the IPA file (used for metadata extraction) |
| output_dir | no | `.ci/artifacts` | Directory where manifest.plist is written |

**Outputs:** `CIBUILD_PUBLIC_INSTALL_PAGE_QR_CODE_IMAGE_URL`

**Example:**
```yaml
- ota-install@1.0.0:
    inputs:
      ipa_url: "https://builds.example.com/MyApp-1.0.0.ipa"
      bundle_id: com.example.MyApp
      bundle_version: "1.0.0"
      title: "MyApp Beta"
```

---
### set-ios-version@1.0.0
**Platform:** iOS

> Directly edits an Info.plist file to set CFBundleVersion and/or CFBundleShortVersionString using PlistBuddy. Use when you need precise control over which Info.plist to modify.

**Agent Notes:** Use when you need to directly modify a specific Info.plist file. For project-level versioning via agvtool, prefer set-xcode-build-number. Requires info_plist_file path.

**Requires:** commands: `/usr/libexec/PlistBuddy` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| info_plist_file | yes | - | Path to the Info.plist file |
| bundle_version | no | - | CFBundleVersion (build number) to set |
| bundle_version_short | no | - | CFBundleShortVersionString (marketing version) to set |

**Outputs:** `CIBUILD_APP_VERSION`, `CIBUILD_APP_BUILD`

**Example:**
```yaml
- set-ios-version@1.0.0:
    inputs:
      info_plist_file: "MyApp/Info.plist"
      bundle_version: "42"
      bundle_version_short: "1.2.0"
```

---
### set-xcode-build-number@1.0.0
**Platform:** iOS

> Updates the Xcode project build number (CFBundleVersion or CURRENT_PROJECT_VERSION) and optionally the marketing version (CFBundleShortVersionString). Uses agvtool with PlistBuddy fallback.

**Agent Notes:** Use before xcode-archive or xcodebuild to set the build number. Supports build_version_offset for auto-incrementing. Defaults to using $CIBUILD_BUILD_NUMBER if build_version is not set.

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | no | - | Path to .xcodeproj or .xcworkspace |
| scheme | no | - | Xcode scheme name |
| target | no | - | Xcode target name (optional) |
| build_version | no | `$CIBUILD_BUILD_NUMBER` | Build number to set (CFBundleVersion) |
| build_version_offset | no | - | Offset added to build_version |
| build_short_version_string | no | - | Marketing version (CFBundleShortVersionString) |

**Outputs:** `CIBUILD_BUNDLE_VERSION`

**Example:**
```yaml
- set-xcode-build-number@1.0.0:
    inputs:
      build_version: "$CIBUILD_BUILD_NUMBER"
      build_short_version_string: "2.1.0"
```

---
### swiftlint@1.2.0
**Platform:** iOS

> Runs SwiftLint on the project with configurable reporter, strict mode, and support for linting only changed files. Since 1.1.0 the log names the SwiftLint version before linting (a "Tools: SwiftLint <version>" line), and a run with violations that break the build still writes its report, sets its outputs and says so before the step ends with SwiftLint's own exit code. The build breaks exactly when SwiftLint exits non-zero: an error does, warnings alone do not unless strict mode is on (the input, or the project's .swiftlint.yml). The number of violations, from SwiftLint's own summary line, is published as CIBUILD_SWIFTLINT_VIOLATION_COUNT; with quiet mode SwiftLint prints no summary, a line says the number is not known and the output is not set. Since 1.2.0 the report gives every file as a path from the repository root, for every reporter; the log says which settings were used ("SwiftLint rules: .swiftlint.yml", or "defaults" when the linting path has no .swiftlint.yml) and the totals ("SwiftLint found 3 violations: 1 error, 2 warnings"); and a clean run's report, empty before with a reporter that prints one line per violation, says "SwiftLint found 0 violations".

**Agent Notes:** Use after git-clone to lint Swift source files. Requires SwiftLint installed (brew install swiftlint). Supports .swiftlint.yml config.

**Versions:** base 1.0.0, then 1.1.0, 1.2.0

**Requires:** commands: `swiftlint` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| linting_path | no | `.` | Path where SwiftLint should lint |
| lint_range | no | `all` | Range of linting: all | changed |
| lint_config_file | no | - | Path to .swiftlint.yml config |
| reporter | no | `xcode` | Reporter style (xcode, json, html, junit, csv, etc.) |
| strict | no | `no` | Use strict mode — warnings become errors (yes/no) |
| quiet | no | `no` | Suppress status logs (yes/no) |

**Outputs:** `CIBUILD_SWIFTLINT_REPORT`, `CIBUILD_SWIFTLINT_REPORT_PATH`, `CIBUILD_SWIFTLINT_VIOLATION_COUNT`

**Example:**
```yaml
- swiftlint@1.2.0:
    inputs:
      linting_path: "./Sources"
      reporter: "json"
      strict: "yes"
```

---
### ui-fidelity-render@1.0.0
**Platform:** iOS

> Renders parameterless SwiftUI views from a SwiftPM package to PNGs using SwiftUI's ImageRenderer on a macOS runner — no app build, no simulator. Screens and their reference images are read at runtime from .ci/inputs/params.json ({ "screens": { "<ViewTypeName>": "<referenceFileBasename>" } }); reference files live at .ci/inputs/<basename>.

**Agent Notes:** Requires the Swift toolchain on the runner. The step synthesizes a throwaway SwiftPM harness with one executable target per screen, so a broken screen (unknown view type, unavailable init) fails alone with a structured VIEW_COMPILE_FAILED error while other screens still render; a package that does not build for macOS marks every screen RENDER_UNSUPPORTED. Outputs inside the artifacts dir: ui-fidelity/rendered/<Screen>.png, ui-fidelity/references/<Screen>.png (one copy per screen, even for shared references), and protocol-result.json (renderer "imagerenderer-spm", one entry per screen in params.json order, relative paths only; always written, even on failure — with an empty screens array when params.json is absent or malformed). Exit code is non-zero iff any screen is not "rendered"; an empty screens object therefore exits zero. With package_source "inputs" the package is not read from the checkout: ship a single package.tar.gz in the run-inputs directory (.ci/inputs/package.tar.gz) holding a self-contained SwiftPM package with Package.swift at its root. The step extracts it to a scratch directory, discovers the library target from the manifest when target is omitted (exactly one library product required), then builds and renders exactly as in repo mode. Archive problems surface as per-build structured errors, distinct from per-screen ones and recorded as a top-level error object in protocol-result.json while every screen entry is still written and the step exits non-zero: PACKAGE_ARCHIVE_MISSING (no package.tar.gz), PACKAGE_ARCHIVE_INVALID (unreadable, unsafe member paths, or not a single package root), PACKAGE_MANIFEST_MISSING (no Package.swift at the root), PACKAGE_ARCHIVE_TOO_LARGE (extracted bytes over 32 MiB), and PACKAGE_TARGET_UNRESOLVED (no single library product to import).

**Requires:** commands: `swift` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| package_source | no | `repo` | Where the SwiftPM package comes from: 'repo' (package_path in the checkout) or 'inputs' (package.tar.gz shipped in the run-inputs directory) |
| package_path | no | - | Path to the user's SwiftPM package containing the screens. Required when package_source is 'repo' (the default); ignored with 'inputs' |
| target | no | - | SPM library product to import in the render harness. Required when package_source is 'repo'; optional with 'inputs', where it is discovered from the shipped manifest when exactly one library product exists |
| render_size | no | `393x852` | Render size in device points, "<width>x<height>" |
| scale | no | `2` | Display scale factor applied to the render |

**Example:**
```yaml
- ui-fidelity-render@1.0.0:
    inputs:
      package_path: "./MyAppPackage"
      target: "MyAppViews"
      render_size: "393x852"
      scale: 2
```

---
### xcode-archive@1.1.0
**Platform:** iOS

> Runs the full xcodebuild archive and export flow, producing a signed IPA, an xcarchive, and dSYM files. Handles ExportOptions.plist generation, code-signing configuration, and bitcode settings automatically.

**Agent Notes:** Full archive+export flow. Use after git-clone and dependency installation steps (cocoapods-install, spm-resolve, etc.). For App Store distribution, set distribution_method to app-store. The step auto-generates ExportOptions.plist unless export_options_plist_content is provided explicitly. Follow with app-store-deploy for App Store / TestFlight uploads, or ota-install for ad-hoc OTA distribution. To sign with a certificate and profiles instead of an API key (the only route for an enterprise account), run certificate-installer first and set automatic_code_signing to installed-files: every app and app extension target is signed manually with the profile named for its bundle id in provisioning_profiles, whatever signing style the project itself uses, and Swift package and other non-app targets are handed no profile. An app target with no profile line stops the step naming the target. team_id, provisioning_profiles and distribution_method are read from IOS_SIGNING_TEAM_ID, IOS_SIGNING_PROFILE_LINES and IOS_SIGNING_EXPORT_KIND when left out. automatic_code_signing apple-id is refused. A build number set by an earlier ios-build-number step (CIBUILD_ARCHIVE_BUILD_NUMBER) is handed to Xcode as the CURRENT_PROJECT_VERSION build setting; no project file is edited. Without one the project's own build number stands. A version name set by an earlier ios-version-name step (CIBUILD_ARCHIVE_VERSION_NAME) is handed to Xcode as the MARKETING_VERSION build setting the same way, and written into the main app's Info.plist (and its app extensions that hold a version) inside the xcarchive when the archived app gives another version, as an Info.plist that writes its version as plain text does; the export signs it again and the project is not edited. Without one the project's own version stands. An install export (enterprise, ad-hoc / release-testing, development / debugging) adds the URL scheme invarn-<bundle id> to the main app's Info.plist inside the xcarchive before the export signs it, so an install page can open the installed app; the project is not edited, the app's own URL types are kept, and nothing is added when the app already has a scheme that names it. App Store / TestFlight exports never get it.

**Versions:** base 1.1.0

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | yes | - | Path to the .xcodeproj or .xcworkspace file |
| scheme | yes | - | Xcode scheme to archive |
| configuration | no | `Release` | Build configuration (e.g. Debug, Release) |
| distribution_method | no | `development` | Export distribution method: development, ad-hoc, app-store, enterprise, or the current names debugging, release-testing, app-store-connect. Xcode is always sent the current name. Read from $IOS_SIGNING_EXPORT_KIND when left out. |
| perform_clean_action | no | `no` | Whether to run xcodebuild clean before archiving |
| automatic_code_signing | no | `off` | Code signing method: off (unsigned archive, no IPA), api-key (an App Store Connect API key), or installed-files (a certificate and one profile per app id installed before this step; every app target is signed manually whatever the project sets, no API key). apple-id is not supported. |
| team_id | no | - | Apple team id; read from $IOS_SIGNING_TEAM_ID, else $APPLE_TEAM_ID, when left out |
| signing_identity | no | - | installed-files: the certificate to sign with (its name or SHA-1); when left out, the installed certificate of the team that fits distribution_method (Development for development, Distribution otherwise) |
| compile_bitcode | no | `yes` | Whether to compile bitcode (yes/no) |
| upload_bitcode | no | `yes` | Whether to include bitcode in the exported archive (yes/no) |
| xcconfig_content | no | `COMPILER_INDEX_STORE_ENABLE = NO` | Extra xcconfig settings applied during archive |
| xcodebuild_options | no | - | Additional flags passed directly to xcodebuild |
| export_options_plist_content | no | - | Custom ExportOptions.plist XML content; overrides auto-generation |
| signing_style | no | `automatic` | Signing style for auto-generated ExportOptions.plist with api-key: automatic | manual (installed-files is always manual). Ignored when export_options_plist_content is provided. |
| provisioning_profiles | no | - | Newline-separated 'appId=ProfileName' lines, one per app and app extension target. Needed for installed-files (read from $IOS_SIGNING_PROFILE_LINES when left out) and for signing_style manual (which reads APPLE_TEAM_ID at run time). |
| output_dir | no | `build/ipa` | Directory where the IPA and dSYM are written (the archive is written outside it) |
| artifact_name | no | - | Custom base name for the exported artifacts |

**Outputs:** `CIBUILD_IPA_PATH`, `CIBUILD_XCARCHIVE_PATH`, `CIBUILD_DSYM_PATH`

**Example:**
```yaml
- certificate-installer@1.1.0: {}
- xcode-archive@1.1.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyApp
      distribution_method: enterprise
      automatic_code_signing: installed-files
      team_id: ABCDE12345
      provisioning_profiles: |
        com.example.app=MyApp Distribution
        com.example.app.widget=MyApp Widget Distribution
- xcode-archive@1.1.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyApp
      distribution_method: app-store
      automatic_code_signing: api-key
      output_dir: build/ipa
```

---
### xcode-build-for-simulator@1.0.0
**Platform:** iOS

> Builds an iOS/tvOS/watchOS app for the simulator using xcodebuild. Produces a .app bundle that can be deployed to a simulator or uploaded to services like Appetize.io for browser-based testing.

**Agent Notes:** Use when you need a simulator .app build (not an IPA). Place after git-clone and dependency steps. For a simulator destination the app is ad-hoc signed by default (CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO), which needs no team, certificate or profile and keeps its entitlements, so keychain access groups and app groups work on the simulator. Any other destination builds with CODE_SIGNING_ALLOWED=NO. For device builds, use xcodebuild instead.

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | yes | - | Path to .xcodeproj or .xcworkspace |
| scheme | yes | - | Xcode scheme name |
| configuration | no | - | Build configuration (e.g. Debug) |
| destination | no | `generic/platform=iOS Simulator` | Simulator destination specifier |
| perform_clean_action | no | `no` | Run clean before build (yes/no) |
| xcconfig_content | no | - | Extra xcconfig settings. Given, they replace the default: ad-hoc signing (CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO) for a simulator destination, CODE_SIGNING_ALLOWED=NO for any other |
| xcodebuild_options | no | - | Additional xcodebuild flags |
| output_dir | no | `build` | Directory for build artifacts |

**Outputs:** `CIBUILD_APP_DIR_PATH`

**Example:**
```yaml
- xcode-build-for-simulator@1.0.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyApp
      destination: "generic/platform=iOS Simulator"
```

---
### xcode-build-for-test@1.0.0
**Platform:** iOS

> Runs xcodebuild build-for-testing to compile the app and its tests without executing them. Produces an .xctestrun file that can be used by xcode-test-without-building to run tests separately, e.g. on a real device or via a third-party testing service.

**Agent Notes:** Use when you want to build tests separately from running them. Produces an .xctestrun file consumed by xcode-test-without-building. Place after git-clone and dependency steps. Set destination to generic/platform=iOS Simulator for simulator tests or generic/platform=iOS for device tests.

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | yes | - | Path to .xcodeproj or .xcworkspace |
| scheme | yes | - | Xcode scheme name |
| configuration | no | `Debug` | Build configuration (e.g. Debug) |
| destination | no | `generic/platform=iOS Simulator` | Xcodebuild destination specifier |
| test_plan | no | - | Test Plan to build for (leave empty for all) |
| xcconfig_content | no | - | Extra xcconfig settings applied during the build |
| xcodebuild_options | no | - | Additional xcodebuild flags |
| output_dir | no | `build` | Directory for build artifacts |

**Outputs:** `CIBUILD_TEST_BUNDLE_PATH`, `CIBUILD_XCTESTRUN_FILE_PATH`

**Example:**
```yaml
- xcode-build-for-test@1.0.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyApp
      configuration: Debug
      destination: "generic/platform=iOS Simulator"
```

---
### xcode-project-generate@1.0.0
**Platform:** iOS

> Generates the Xcode project when the project uses a project generator: XcodeGen (project.yml) or Tuist (Project.swift, Workspace.swift, Tuist.swift or a Tuist/ folder). Does nothing, with one line, when the project has neither. When both are present, Tuist is used and the log says so. The step brings its own pinned tools: XcodeGen 2.49.1 and Tuist 4.220.1, downloaded from each tool's release page, checked against the sha256 pinned in the step, unpacked under the user's cache folder (no admin rights) and reused by later builds on the same machine. A version the project pins for itself (mise, .tool-versions, Mintfile, .tuist-version) is named in the log and not used. Tuist runs `tuist install` then `tuist generate --no-open --cache-profile none`, with no Tuist token in its environment: no sign-in, no account, no binary cache.

**Agent Notes:** Plumbing for iPhone workflows: place it first, before cocoapods-install, cache-pull and any xcode step, and pass the same project_path the xcode steps use ($PROJECT_PATH); its folder is where project.yml or the Tuist manifest is looked for. Safe in every iPhone workflow: a project with no generator file gets "nothing to generate" and a success. Use generator: xcodegen to choose XcodeGen when a project has both.

**Requires:** commands: `curl`, `shasum`, `unzip`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | no | - | A .xcodeproj/.xcworkspace whose folder holds project.yml or the Tuist manifest (it need not exist yet). For an app in a subfolder. |
| source_root_path | no | - | The folder that holds project.yml or the Tuist manifest. Wins over project_path. |
| generator | no | `auto` | auto (Tuist when a Tuist manifest is there, else XcodeGen when project.yml is there, else nothing), xcodegen, or tuist |

**Outputs:** `CIBUILD_GENERATED_PROJECT_PATH`

**Example:**
```yaml
- xcode-project-generate@1.0.0:
    inputs:
      project_path: $PROJECT_PATH
```

---
### xcode-test@1.0.0
**Platform:** iOS

> Runs xcodebuild test to execute unit tests and UI tests for an Xcode project or workspace. Supports test plans, code coverage collection, and custom simulator destinations. Tests always run on one simulator (parallel testing off): Xcode's parallel simulator clones can run out of memory. Before the tests start, the step starts the simulator they run on and waits until it is ready, so the first tests do not run on a simulator still starting; if that fails or takes over 10 minutes, the step says so and runs the tests anyway. When the tests fail, Xcode's full test results (screenshots, screen tree, logs) are kept as one zip, <name>-test-results.xcresult.zip; unzip it and open it in Xcode. A passing build keeps nothing extra.

**Agent Notes:** Use for running unit and UI tests. Runs xcodebuild test. Leave destination out (or write auto) to run on the newest standard iPhone simulator on the newest iOS installed. A written simulator that isn't installed runs on the nearest installed one, and the step says so. Place after git-clone and any dependency-installation steps. This step does not produce build artifacts (only the test results zip when tests fail); use xcodebuild or xcode-archive for that purpose.

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | yes | - | Path to the .xcodeproj or .xcworkspace file |
| scheme | yes | - | Xcode scheme whose tests should run |
| destination | no | `auto` | Xcodebuild destination for the test run. auto (the default) runs on the newest standard iPhone (the plain model, not Pro, Pro Max, Plus, Air or e) on the newest iOS installed, and fails when none is installed. A written iPhone or iPad simulator that is installed runs as written; one that isn't runs on the nearest installed one (same kind of device, the nearest iOS), and the step says so in one line before the tests start. Other destinations (generic/..., id=..., a device, other platforms) are passed to xcodebuild as is. |
| test_plan | no | - | Name of the Xcode test plan to execute |
| is_code_coverage_enabled | no | `false` | Whether to collect code coverage data during the test run |

**Outputs:** `CIBUILD_XCRESULT_PATH`

**Example:**
```yaml
- xcode-test@1.0.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyAppTests
      destination: auto
      is_code_coverage_enabled: "true"
```

---
### xcode-test-without-building@1.0.0
**Platform:** iOS

> Runs xcodebuild test-without-building to execute pre-compiled tests from an .xctestrun file. Use after xcode-build-for-test to split build and test phases, or to test on real devices. Tests always run on one simulator (parallel testing off): Xcode's parallel simulator clones can run out of memory. Before the tests start, the step starts the simulator they run on and waits until it is ready, so the first tests do not run on a simulator still starting; if that fails or takes over 10 minutes, the step says so and runs the tests anyway. When the tests fail, Xcode's full test results (screenshots, screen tree, logs) are kept as one zip, <name>-test-results.xcresult.zip; unzip it and open it in Xcode. A passing build keeps nothing extra. When the pipeline does not write xctestrun and no earlier step compiled tests in the build, the step says "No compiled tests to run. Skipping the test run." and passes, running nothing. A written xctestrun that is empty or names a file that is not there still stops the step.

**Agent Notes:** Use after xcode-build-for-test. Left out, xctestrun is the file xcode-build-for-test compiled (CIBUILD_XCTESTRUN_FILE_PATH); when no step compiled tests, the step passes and runs nothing. A written xctestrun must name an existing file. Supports test filtering via only_testing/skip_testing and test repetition modes.

**Requires:** commands: `xcodebuild` | steps: `xcode-build-for-test`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| xctestrun | no | `$CIBUILD_XCTESTRUN_FILE_PATH` | Path to .xctestrun file (defaults to $CIBUILD_XCTESTRUN_FILE_PATH; left out with no compiled tests, the step passes and runs nothing; written, it must name an existing file) |
| destination | no | `auto` | Xcodebuild destination for the test run. auto (the default) runs on the newest standard iPhone (the plain model, not Pro, Pro Max, Plus, Air or e) on the newest iOS installed, and fails when none is installed. A written iPhone or iPad simulator that is installed runs as written; one that isn't runs on the nearest installed one (same kind of device, the nearest iOS), and the step says so in one line before the tests start. Other destinations (generic/..., id=..., a device, other platforms) are passed to xcodebuild as is. |
| only_testing | no | - | Test identifiers to run (newline-separated) |
| skip_testing | no | - | Test identifiers to skip (newline-separated) |
| test_repetition_mode | no | `none` | Repeat mode: none | until_failure | retry_on_failure | up_until_maximum_repetitions |
| maximum_test_repetitions | no | `3` | Max repetitions when using a test repetition mode |
| xcodebuild_options | no | - | Additional xcodebuild flags. Flags that turn on or size parallel testing (-parallel-testing-enabled, -parallel-testing-worker-count, -maximum-parallel-testing-workers) are left out: tests run on one simulator. |

**Outputs:** `CIBUILD_XCRESULT_PATH`

**Example:**
```yaml
- xcode-test-without-building@1.0.0:
    inputs:
      xctestrun: "$CIBUILD_XCTESTRUN_FILE_PATH"
      destination: auto
```

---
### xcodebuild@1.0.0
**Platform:** iOS

> Runs xcodebuild to compile an Xcode project or workspace without producing an archive or exportable artifact. Useful for verifying that the project builds successfully, running incremental builds during development, or as a prerequisite step before ios-archive.

**Agent Notes:** Use for building without archiving. For creating a distributable IPA, use xcode-archive instead. Place after git-clone and any dependency-installation steps (e.g. cocoapods-install, spm-resolve). The step invokes xcodebuild build, so it does not produce an .xcarchive or IPA.

**Requires:** commands: `xcodebuild` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_path | yes | - | Path to the .xcodeproj or .xcworkspace file |
| scheme | yes | - | Xcode scheme to build |
| configuration | no | `Release` | Build configuration (e.g. Debug, Release) |
| destination | no | `generic/platform=iOS` | Xcodebuild destination specifier |
| xcconfig_content | no | - | Extra xccconfig settings applied during the build |
| output_dir | no | `build` | Directory where derived data / build products are written |
| is_clean_build | no | `false` | Whether to run a clean build (xcodebuild clean build) |

**Example:**
```yaml
- xcodebuild@1.0.0:
    inputs:
      project_path: MyApp.xcworkspace
      scheme: MyApp
      configuration: Release
      destination: "generic/platform=iOS"
```

---
### android-build@1.1.0
**Platform:** Android

> Alternative Android build step that accepts higher-level inputs (variant, module, build_type) instead of a direct gradle_task. Uses the same executor as gradle-build. Requires JAVA_HOME to be set. When JAVA_HOME names a folder that does not exist and that Java is not found elsewhere, the step stops. A JAVA_HOME the pipeline file declares under envs is used, unless an earlier step set one. Else the JAVA_HOME ci was started with is, also when the login profile sets another. Since 1.1.0 it signs the build from a keystore handed to it (keystore_base64, keystore_password, key_alias, key_password, each read from its ANDROID_SIGNING_ variable when left out) through Gradle's injected signing properties, so the project needs no signing block. With no keystore it signs nothing, as 1.0.0 did. Since 1.1.0 build_type aab builds an app bundle (bundle<Variant>, the variant defaulting to release; an explicit gradle_task still wins), and the mapping.txt R8 wrote for the built app is copied to the artifacts and exported as CIBUILD_MAPPING_PATH. A version code published by android-build-number (CIBUILD_ANDROID_VERSION_CODE) is set on every output of every application variant through an init script outside the checkout; no project file is edited and the version name is unchanged. When android-build-number publishes CIBUILD_ANDROID_VERSION_CODE_RULE higher (its google-play source), each output gets the higher of that code and its own, and one log line says which won. A version name published by android-version-name (CIBUILD_ANDROID_VERSION_NAME) is set on every output of every application variant the same way, through its own init script outside the checkout; no project file is edited and the version code is unchanged. Without one the project's own version name stands.

**Agent Notes:** Alternative to gradle-build that accepts higher-level inputs (variant, module, build_type) instead of direct gradle_task. Same executor as gradle-build under the hood. To sign, hand a keystore (keystore_base64 or ANDROID_SIGNING_KEYSTORE_BASE64) with its password and key alias; nothing handed means an unsigned step, as 1.0.0.

**Versions:** base 1.1.0

**Requires:** steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| variant | no | `release` | Build variant (e.g. release, debug, demoDebug), its own capitals kept in the task name |
| module | no | `app` | Gradle module to build |
| build_type | no | `apk` | Output type: apk or aab (aab runs :<module>:bundle<Variant>) |
| gradle_task | no | - | Custom Gradle task (overrides variant/build_type) |
| gradle_options | no | - | Additional Gradle command-line options |
| keystore_base64 | no | - | The keystore to sign with (.jks or .keystore), base64. Read from ANDROID_SIGNING_KEYSTORE_BASE64 when left out. With no keystore the build is not signed by this step, as in 1.0.0. The keystore reaches Gradle as the android.injected.signing.* properties, so the project needs no signing block; it is written to a temporary file outside the checkout and the artifacts and removed when Gradle is done |
| keystore_password | no | - | The keystore's password. Read from ANDROID_SIGNING_KEYSTORE_PASSWORD when left out; needed with a keystore. Handed to Gradle through the environment, never on a command line |
| key_alias | no | - | The alias of the key to sign with. Read from ANDROID_SIGNING_KEY_ALIAS when left out; needed with a keystore |
| key_password | no | - | The key's password. Read from ANDROID_SIGNING_KEY_PASSWORD when left out; the keystore's password when that is unset too |

**Outputs:** `CIBUILD_APK_PATH`, `CIBUILD_AAB_PATH`, `CIBUILD_MAPPING_PATH`

**Example:**
```yaml
- android-build@1.1.0:
    inputs:
      project_location: "."
      variant: "release"
      module: "app"
      build_type: "apk"
```

---
### android-build-for-ui-testing@1.0.0
**Platform:** Android

> Builds both the app APK and the test APK for Android instrumented (UI) tests. Runs assembleVariant and assembleVariantAndroidTest gradle tasks.

**Agent Notes:** Use when you need both an app APK and a test APK for running instrumented tests (e.g. via Firebase Test Lab or a connected device). Place after set-java-version and git-clone.

**Requires:** steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| module | no | `app` | Module to build (e.g. app) |
| variant | no | `Debug` | Build variant (e.g. Debug, Release) |
| arguments | no | - | Additional Gradle arguments |

**Outputs:** `CIBUILD_APK_PATH`, `CIBUILD_TEST_APK_PATH`

**Example:**
```yaml
- android-build-for-ui-testing@1.0.0:
    inputs:
      module: app
      variant: Debug
```

---
### android-build-number@1.2.0
**Platform:** Android

> Sets the version code the Android build gets, from one of two sources: the next code after the highest one already uploaded to Google Play for the package, or a number it is given. Off by default. A Google Play code never undoes a higher one the project sets itself: the build gets the higher of the two, and the log says which won. No project file is edited and the version name is never changed: the code is handed to gradle-build, which passes it to the Android Gradle plugin through an init script outside the checkout.

**Agent Notes:** Place before gradle-build. Nothing happens unless source is set: source off (default) leaves the project's own version code. source google-play signs in to the Google Play Developer API with the service account key google-play-deploy uses (GOOGLE_PLAY_SERVICE_ACCOUNT_JSON, or service_account_json_var / service_account_json_key_path; with no key, a fresh access token from the URL in GOOGLE_PLAY_ACCESS_TOKEN_URL, else the one in GOOGLE_PLAY_ACCESS_TOKEN), opens an edit for package_name, reads every bundle, APK and track release in it, deletes the edit again (nothing is changed on Google Play) and uses the next code after the highest (1 when none), or the project's own version code for the variant when that is higher (gradle-build compares them and logs one line naming which won; this holds for every pinned version). Any failed lookup stops the step with a plain reason, Google's own words added when it gave some; it never guesses. It is not asked in local mode. source given uses version_code as it is (default $CIBUILD_BUILD_NUMBER, the build's own number). A version code is a whole number from 1 to 2100000000. gradle-build sets it on every output of every application variant.

**Versions:** base 1.2.0

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| source | no | `off` | off (the project's own version code stands) | google-play (the next code after the highest uploaded to Google Play for package_name, 1 when none; the project's own when that is higher) | given (version_code as it is) |
| version_code | no | `$CIBUILD_BUILD_NUMBER` | given: the version code to use (a whole number from 1 to 2100000000, or one $VARIABLE) |
| package_name | no | - | google-play: the app's package name (e.g. com.example.app), or one $VARIABLE |
| service_account_json_var | no | `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | google-play: the variable holding the Google Play service account key JSON |
| service_account_json_key_path | no | - | google-play: path to the service account key file; wins over service_account_json_var |
| access_token_var | no | `GOOGLE_PLAY_ACCESS_TOKEN` | google-play: the variable holding a short-lived access token for the androidpublisher scope; used only when no key is given |
| access_token_url_var | no | `GOOGLE_PLAY_ACCESS_TOKEN_URL` | google-play: the variable holding a URL that returns a fresh access token (POST with the bearer in access_token_url_auth_var; JSON with access_token). Asked right before Google Play when no key is given; when it gives none, the token in access_token_var is used |
| access_token_url_auth_var | no | `GOOGLE_PLAY_ACCESS_TOKEN_URL_AUTH` | google-play: the variable holding the bearer credential for access_token_url_var |

**Outputs:** `CIBUILD_ANDROID_VERSION_CODE`, `CIBUILD_ANDROID_VERSION_CODE_RULE`

**Example:**
```yaml
- android-build-number@1.2.0:
    inputs:
      source: google-play
      package_name: com.example.app
- android-build-number@1.2.0:
    inputs:
      source: given
      version_code: "$CIBUILD_BUILD_NUMBER"
```

---
### android-lint@1.0.0
**Platform:** Android

> Runs Android lint checks via Gradle. Useful for catching code quality issues, potential bugs, and style violations in Android projects. When JAVA_HOME names a folder that does not exist and that Java is not found elsewhere, the step stops. A JAVA_HOME the pipeline file declares under envs is used, unless an earlier step set one. Else the JAVA_HOME ci was started with is, also when the login profile sets another.

**Agent Notes:** Runs Android lint checks via Gradle. Add to PR workflows for code quality.

**Requires:** commands: `java` | steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| module | no | `app` | Gradle module to lint |
| variant | no | `debug` | Build variant to lint (e.g. debug, release, demoDebug). On a project with flavors, a plain build type lints the first variant of that type Gradle lists |

**Example:**
```yaml
- android-lint@1.0.0:
    inputs:
      project_location: "."
      module: "app"
      variant: "debug"
```

---
### android-unit-test@1.0.0
**Platform:** Android

> Runs Android unit tests via Gradle. Supports filtering to run specific test classes or methods using Gradle test filter patterns. When JAVA_HOME names a folder that does not exist and that Java is not found elsewhere, the step stops. A JAVA_HOME the pipeline file declares under envs is used, unless an earlier step set one. Else the JAVA_HOME ci was started with is, also when the login profile sets another.

**Agent Notes:** Runs Android unit tests via Gradle. Add to PR and primary workflows. test_filter accepts Gradle test filter pattern (e.g. "com.example.MyTest").

**Requires:** commands: `java` | steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| module | no | `app` | Gradle module to test |
| variant | no | `debug` | Build variant to test (e.g. debug, release) |
| test_filter | no | - | Gradle test filter pattern (e.g. com.example.MyTest) |

**Example:**
```yaml
- android-unit-test@1.0.0:
    inputs:
      project_location: "."
      module: "app"
      variant: "debug"
      test_filter: "com.example.MyTest"
```

---
### android-version-name@1.0.0
**Platform:** Android

> Sets the version name (what users see) the Android build gets. Empty leaves the project's own. No project file is edited and the version code is never changed: the name is handed to gradle-build, which sets it on every output of every application variant through an init script outside the checkout.

**Agent Notes:** Place before gradle-build (or android-build). version_name is a name or one $VARIABLE holding it; empty (left out, or a variable holding nothing) leaves the project's own version name and publishes nothing. A name is a letter or digit first, then letters, digits, dots, dashes, underscores, plus signs, spaces or parentheses, at most 100 characters (2.5.0, 2.5.0-beta1, 2.5.0 (318)); anything else stops the step with a plain reason. Pair with android-build-number to set the version code; each leaves the other alone.

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| version_name | no | - | The version name to use (a letter or digit first, then letters, digits, dots, dashes, underscores, plus signs, spaces or parentheses; at most 100 characters), or one $VARIABLE; empty leaves the project's own |

**Outputs:** `CIBUILD_ANDROID_VERSION_NAME`

**Example:**
```yaml
- android-version-name@1.0.0:
    inputs:
      version_name: "$ANDROID_VERSION_NAME"
```

---
### apk-info@1.0.0
**Platform:** Android

> Extracts APK metadata using aapt/aapt2. Exports package name, version code, version name, min SDK, and target SDK as environment variables. Auto-detects APK in build/outputs/apk/ if apk_path is not specified.

**Agent Notes:** Extracts APK metadata using aapt/aapt2. Auto-detects APK in build/outputs/apk/ if apk_path not specified. Use after gradle-build.

**Requires:** commands: `aapt or aapt2` | steps: `gradle-build`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| apk_path | no | - | Path to the APK file (auto-detected if not specified) |

**Outputs:** `APK_FILE_PATH`, `APK_PACKAGE_NAME`, `APK_VERSION_CODE`, `APK_VERSION_NAME`, `APK_MIN_SDK`, `APK_TARGET_SDK`

**Example:**
```yaml
- apk-info@1.0.0:
    inputs:
      apk_path: "./app/build/outputs/apk/release/app-release.apk"
```

---
### change-android-versioncode-and-versionname@1.0.0
**Platform:** Android

> Updates versionCode and versionName in build.gradle via sed before build. Supports Kotlin DSL (.kts) auto-detection. Can increment versionCode from the current value using version_code_offset.

**Agent Notes:** Updates versionCode/versionName in build.gradle via sed before build. Supports Kotlin DSL (.kts) auto-detection. version_code_offset can increment from current value. Place before gradle-build.

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| build_gradle_path | yes | `$PROJECT_LOCATION/app/build.gradle` | Path to the build.gradle file |
| new_version_name | no | - | New version name to set (e.g. 1.2.3) |
| new_version_code | no | - | New version code to set (e.g. 42) |
| version_code_offset | no | - | Offset to add to the current version code |

**Outputs:** `ANDROID_VERSION_CODE`, `ANDROID_VERSION_NAME`

**Example:**
```yaml
- change-android-versioncode-and-versionname@1.0.0:
    inputs:
      build_gradle_path: "./app/build.gradle"
      new_version_name: "1.2.3"
      new_version_code: "42"
```

---
### detekt@1.1.0
**Platform:** Android

> Runs detekt Kotlin static analysis via the Gradle detekt task. Supports module-level and project-level analysis with additional Gradle arguments. Since 1.1.0 it says how many issues Detekt found: one line per module and one total line, read from the reports Detekt writes under each module's build/reports/detekt/ (detekt.xml, else detekt.sarif). Issues in the project's baseline are not in the reports and are not counted. The count is printed when the run breaks too, and the step still ends with Gradle's own result. The total is published as CIBUILD_DETEKT_ISSUE_COUNT. When Detekt wrote no report (reports switched off in the project), a line says the count is not known and the output is not set.

**Agent Notes:** Use after git-clone and set-java-version. Requires the detekt Gradle plugin configured in the project. Maps from Bitrise android-detekt step.

**Versions:** base 1.0.0, then 1.1.0

**Requires:** steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| module | no | - | Module to run detekt on (e.g. app) |
| report_path_pattern | no | `*/build/reports/detekt/detekt*.html` | Glob pattern to find report files |
| arguments | no | - | Additional Gradle arguments |

**Outputs:** `CIBUILD_DETEKT_ISSUE_COUNT`

**Example:**
```yaml
- detekt@1.1.0:
    inputs:
      project_location: "."
      module: "app"
      arguments: "--stacktrace"
```

---
### google-play-deploy@1.2.0
**Platform:** Android

> Uploads a signed app bundle (AAB) or APK to a Google Play track through the Google Play Developer API, in one edit: upload, the mapping file when the build kept one, the track's release, commit. Needs only bash, curl and node. Requires a Google Play service account key as a secret, or a short-lived access token for the Google Play Developer API. Skipped in local mode.

**Agent Notes:** Place after gradle-build (build_type aab for a bundle). Signs in with the service account key in GOOGLE_PLAY_SERVICE_ACCOUNT_JSON (or service_account_json_var / service_account_json_key_path); with no key it uses a short-lived access token, so no key has to exist: a fresh one from the URL in GOOGLE_PLAY_ACCESS_TOKEN_URL (access_token_url_var, asked right before the upload with the bearer in GOOGLE_PLAY_ACCESS_TOKEN_URL_AUTH), else the one in GOOGLE_PLAY_ACCESS_TOKEN (access_token_var). Opens an edit for package_name, uploads the bundle or APK (CIBUILD_AAB_PATH / CIBUILD_APK_PATH, or app_path), uploads CIBUILD_MAPPING_PATH for the version code when present, sets the release on track (default alpha; use internal for internal testing) and commits. Any refusal fails the step with Google's own words and deletes the edit, so nothing is half-published. After a successful upload it prints one line: "▸ INVARN_GOOGLE_PLAY_UPLOAD:" followed by a JSON object with status "uploaded" and, when known, package, version, version_code (the code Google answered) and track. dry_run validates the edit and deletes it instead of committing. The key and the access token never reach the log. Skipped in local mode.

**Versions:** base 1.2.0

**Requires:** commands: `curl`, `node` | steps: `gradle-build`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| artifact_type | no | `apk` | Which build output to upload first: 'aab' (the app bundle) or 'apk'. A file found by app_path is uploaded as a bundle when it ends in .aab, else as an APK. |
| service_account_json_var | no | `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | Env var name containing the service account JSON |
| service_account_json_key_path | no | - | Path to the service account JSON key file; wins over service_account_json_var |
| access_token_var | no | `GOOGLE_PLAY_ACCESS_TOKEN` | Env var name containing a short-lived access token for the androidpublisher scope; used only when no key is given |
| access_token_url_var | no | `GOOGLE_PLAY_ACCESS_TOKEN_URL` | Env var name containing a URL that returns a fresh access token (POST with the bearer in access_token_url_auth_var; JSON with access_token). Asked right before Google Play when no key is given; when it gives none, the token in access_token_var is used |
| access_token_url_auth_var | no | `GOOGLE_PLAY_ACCESS_TOKEN_URL_AUTH` | Env var name containing the bearer credential for access_token_url_var |
| package_name | yes | - | Android application package name (e.g. com.example.app), or one $VARIABLE |
| app_path | no | - | Path to the APK or AAB file to upload (one per line; the first that exists). Default: the file the build exported |
| track | no | `alpha` | Google Play track (internal, alpha, beta, production, or a closed testing track's name) |
| user_fraction | no | - | Fraction of users for a staged rollout (e.g. 0.1); the release status becomes inProgress unless status is given |
| status | no | - | Release status: completed (default), draft, halted or inProgress |
| update_priority | no | `0` | In-app update priority of the release (0-5; 0 leaves it unset) |
| whatsnews_dir | no | - | Directory of release notes: one file per language named whatsnew-<language> (e.g. whatsnew-en-US) |
| mapping_file | no | `$CIBUILD_MAPPING_PATH` | Path to the R8/ProGuard mapping file, uploaded for the version code when the file exists |
| retry_without_sending_to_review | no | `false` | When Google Play refuses the commit (HTTP 400), commit again without sending the changes for review (changesNotSentForReview) |
| ack_bundle_installation_warning | no | `false` | Acknowledge Google Play's warning about a large bundle's install size (ackBundleInstallationWarning) |
| dry_run | no | `false` | Validate the edit and delete it instead of committing; nothing is published |
| verbose_log | no | `false` | Print Google Play's HTTP code for each call |

**Example:**
```yaml
- google-play-deploy@1.2.0:
    inputs:
      package_name: "com.example.myapp"
      artifact_type: "aab"
      track: "internal"
      service_account_json_var: "GOOGLE_PLAY_SERVICE_ACCOUNT_JSON"
```

---
### gradle-build@1.1.0
**Platform:** Android

> Builds an Android project with Gradle. Auto-detects and makes gradlew executable. Locates and exports APK/AAB paths after a successful build. Requires JAVA_HOME to be set. When JAVA_HOME names a folder that does not exist and that Java is not found elsewhere, the step stops. A JAVA_HOME the pipeline file declares under envs is used, unless an earlier step set one. Else the JAVA_HOME ci was started with is, also when the login profile sets another. Since 1.1.0 it signs the build from a keystore handed to it (keystore_base64, keystore_password, key_alias, key_password, each read from its ANDROID_SIGNING_ variable when left out) through Gradle's injected signing properties, so the project needs no signing block. With no keystore it signs nothing, as 1.0.0 did. Since 1.1.0 build_type aab builds an app bundle (bundle<Variant>, the variant defaulting to release; an explicit gradle_task still wins), and the mapping.txt R8 wrote for the built app is copied to the artifacts and exported as CIBUILD_MAPPING_PATH. A version code published by android-build-number (CIBUILD_ANDROID_VERSION_CODE) is set on every output of every application variant through an init script outside the checkout; no project file is edited and the version name is unchanged. When android-build-number publishes CIBUILD_ANDROID_VERSION_CODE_RULE higher (its google-play source), each output gets the higher of that code and its own, and one log line says which won. A version name published by android-version-name (CIBUILD_ANDROID_VERSION_NAME) is set on every output of every application variant the same way, through its own init script outside the checkout; no project file is edited and the version code is unchanged. Without one the project's own version name stands.

**Agent Notes:** Builds Android project with Gradle. Auto-detects and makes gradlew executable. Locates and exports APK/AAB paths after build. Use set-java-version before this step. To sign, hand a keystore (keystore_base64 or ANDROID_SIGNING_KEYSTORE_BASE64) with its password and key alias; nothing handed means an unsigned step, as 1.0.0.

**Versions:** base 1.1.0

**Requires:** steps: `git-clone`, `set-java-version`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| project_location | no | `.` | Root directory of the Android project |
| build_type | no | `Release` | Build type (e.g. Release, Debug), or aab for an app bundle: bundle<Variant> |
| variant | no | - | Build variant (e.g. release, debug, prodRelease); names the assemble task, or the bundle task when build_type is aab |
| gradle_task | no | - | Gradle task to execute (overrides build_type). Left out: assembleRelease, assembleDebug for Debug, bundle<Variant> for aab |
| gradle_options | no | - | Additional Gradle command-line options |
| keystore_base64 | no | - | The keystore to sign with (.jks or .keystore), base64. Read from ANDROID_SIGNING_KEYSTORE_BASE64 when left out. With no keystore the build is not signed by this step, as in 1.0.0. The keystore reaches Gradle as the android.injected.signing.* properties, so the project needs no signing block; it is written to a temporary file outside the checkout and the artifacts and removed when Gradle is done |
| keystore_password | no | - | The keystore's password. Read from ANDROID_SIGNING_KEYSTORE_PASSWORD when left out; needed with a keystore. Handed to Gradle through the environment, never on a command line |
| key_alias | no | - | The alias of the key to sign with. Read from ANDROID_SIGNING_KEY_ALIAS when left out; needed with a keystore |
| key_password | no | - | The key's password. Read from ANDROID_SIGNING_KEY_PASSWORD when left out; the keystore's password when that is unset too |

**Outputs:** `CIBUILD_APK_PATH`, `CIBUILD_AAB_PATH`, `CIBUILD_MAPPING_PATH`

**Example:**
```yaml
- gradle-build@1.1.0:
    inputs:
      project_location: "."
      build_type: "Release"
      gradle_task: "assembleRelease"
```

---
### install-missing-android-tools@1.0.0
**Platform:** Android

> Verifies and auto-detects ANDROID_HOME, makes gradlew executable, and validates that Gradle works correctly. Ensures the Android build environment is properly configured.

**Agent Notes:** Verifies/auto-detects ANDROID_HOME, makes gradlew executable, validates Gradle works. Place after git-clone and set-java-version, before gradle-build.

**Requires:** steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| gradlew_path | no | `./gradlew` | Path to the Gradle wrapper script |

**Example:**
```yaml
- install-missing-android-tools@1.0.0:
    inputs:
      gradlew_path: "./gradlew"
```

---
### set-java-version@1.0.0
**Platform:** Android

> Sets JAVA_HOME for Android builds by detecting the installed Java version. Searches Homebrew, Android Studio JBR, java_home utility, and Linux paths to locate the correct JDK installation. A version that is not installed stops the build, and the message names an installed one to ask for instead, if the project builds with it.

**Agent Notes:** Sets JAVA_HOME for Android builds. Searches Homebrew, Android Studio JBR, java_home utility, Linux paths. Must be placed before gradle-build or any Gradle-based step. A bash script step after it has the same Java, in JAVA_HOME and as the java on PATH.

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| java_version | no | `17` | Java version to use (e.g. 11, 17, 21) |

**Outputs:** `JAVA_HOME`

**Example:**
```yaml
- set-java-version@1.0.0:
    inputs:
      java_version: "17"
```

---
### sign-apk@1.1.0
**Platform:** Android

> Signs APK or AAB files using apksigner or jarsigner with zipalign. Supports keystore from URL or local file path. Auto-detects signing tool if not specified. Since 1.1.0 the keystore can be handed as base64 (keystore_base64), and each left-out keystore input is read from the ANDROID_SIGNING_ variable gradle-build reads. zipalign and apksigner are found under $ANDROID_HOME/build-tools when they are not on PATH. An app bundle is always signed with jarsigner. The artifacts keep the signed file only, and CIBUILD_APK_PATH / CIBUILD_AAB_PATH name it. Passwords reach the signer through the environment, never on a command line.

**Agent Notes:** Use after gradle-build to sign the generated APK/AAB when the build itself is not signed (gradle-build 1.1.0 can sign through Gradle instead). Hand a keystore as keystore_base64 or keystore_url, with keystore_password and keystore_alias; left out, they are read from ANDROID_SIGNING_KEYSTORE_BASE64, ANDROID_SIGNING_KEYSTORE_PASSWORD and ANDROID_SIGNING_KEY_ALIAS, then from KEYSTORE_URL, KEYSTORE_PASSWORD and KEYSTORE_ALIAS. By default it signs the APK and the bundle the build exported. A step that finds nothing to sign fails.

**Versions:** base 1.1.0

**Requires:** commands: `zipalign` | steps: `gradle-build`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| android_app | no | - | Path(s) to APK or AAB files (pipe-separated). Left out: the APK and the bundle the build exported ($CIBUILD_APK_PATH and $CIBUILD_AAB_PATH) |
| keystore_base64 | no | - | The keystore to sign with (.jks or .keystore), base64. Read from ANDROID_SIGNING_KEYSTORE_BASE64 when left out and keystore_url is not given. Written to a temporary file outside the checkout and the artifacts and removed when the step ends |
| keystore_url | no | - | Keystore file URL or local path (file://...). Read from KEYSTORE_URL when neither it nor a base64 keystore is given |
| keystore_password | no | - | Keystore password. Read from ANDROID_SIGNING_KEYSTORE_PASSWORD, then KEYSTORE_PASSWORD, when left out. Handed to the signer through the environment, never on a command line |
| keystore_alias | no | - | Key alias inside the keystore. Read from ANDROID_SIGNING_KEY_ALIAS, then KEYSTORE_ALIAS, when left out |
| private_key_password | no | - | Private key password. Read from ANDROID_SIGNING_KEY_PASSWORD when left out; defaults to keystore_password |
| page_align | no | `automatic` | Page alignment for .so files: automatic | true | false |
| signer_tool | no | `automatic` | Signing tool for an APK: automatic | apksigner | jarsigner. An app bundle is always signed with jarsigner |
| output_name | no | - | Custom output artifact name (without extension). Default: the input's name, without a trailing -unsigned, plus -signed |
| verbose_log | no | `false` | Enable verbose logging |

**Outputs:** `CIBUILD_SIGNED_APK_PATH`, `CIBUILD_SIGNED_AAB_PATH`, `CIBUILD_APK_PATH`, `CIBUILD_AAB_PATH`

**Example:**
```yaml
- sign-apk@1.1.0:
    inputs:
      keystore_base64: "$ANDROID_SIGNING_KEYSTORE_BASE64"
      keystore_password: "$ANDROID_SIGNING_KEYSTORE_PASSWORD"
      keystore_alias: "$ANDROID_SIGNING_KEY_ALIAS"
```

---
### ui-fidelity-render-android@1.0.0
**Platform:** Android

> Renders parameterless Jetpack Compose wrappers from a self-contained Gradle project to PNGs via Roborazzi + Robolectric on the JVM — no device, no emulator — on a macOS runner. Screens and their reference images are read at runtime from .ci/inputs/params.json ({ "screens": { "<ScreenName>": "<referenceFileBasename>" } }); reference files live at .ci/inputs/<basename>.

**Agent Notes:** Ship the render project as a single package.tar.gz in the run-inputs directory (.ci/inputs/package.tar.gz): a self-contained Gradle project with a settings.gradle(.kts) at its root that carries its own Compose / Roborazzi / Robolectric dependencies (resolved from the runner's pre-baked caches). The step extracts it to a scratch directory, runs the Roborazzi record task (default recordRoborazziDebug) once from the project root, then locates each screen's Roborazzi golden (recorded from a test method named render<ScreenName> as build/outputs/roborazzi/...render<ScreenName>.png, or a flat <ScreenName>.png), trims it to its content, writes a reference-sized aligned copy, and reports dimensions — the same post-processing as the iOS render. Outputs inside the artifacts dir: ui-fidelity/rendered/<Screen>.png, ui-fidelity/references/<Screen>.png, ui-fidelity/aligned/<Screen>.png, and protocol-result.json (renderer "roborazzi-robolectric", one entry per screen in params.json order, relative paths only; always written, even on failure — with an empty screens array when params.json is absent or malformed). The result payload and artifact layout match the iOS render step, so the same download/compare flow works unchanged; the step renders and pairs the render with the reference, it does not score. Exit code is non-zero iff the archive was invalid or any screen is not "rendered". One Gradle module is one compile unit, so a wrapper compile error cannot be isolated to one screen: a build failure marks every screen RENDER_UNSUPPORTED with the sanitized Gradle diagnostic, while a screen whose PNG is absent after a successful build is RENDER_FAILED on its own. Archive problems are top-level structured errors recorded as a top-level error object while every screen entry is still written and the step exits non-zero: ANDROID_ARCHIVE_MISSING (no package.tar.gz), ANDROID_ARCHIVE_INVALID (unreadable, unsafe member paths, or not a single project root), ANDROID_ARCHIVE_TOO_LARGE (extracted bytes over 64 MiB), and ANDROID_PROJECT_ROOT_MISSING (no settings.gradle(.kts) at the project root).

**Requires:** commands: `swift`, `tar` | steps: `git-clone`

**Inputs:**
| Name | Required | Default | Description |
|------|----------|---------|-------------|
| scale | no | `2` | Display scale factor used when reporting logical points; must match the density qualifier the render test pins (xhdpi = 2) |
| gradle_task | no | `recordRoborazziDebug` | Gradle task that records the Roborazzi PNGs, run from the project root so Gradle resolves it in whichever module declares it |

**Example:**
```yaml
- ui-fidelity-render-android@1.0.0:
    inputs:
      scale: 2
      gradle_task: "recordRoborazziDebug"
```

---
<!-- END STEP CATALOG -->

## 6. Common Patterns

### iOS CI Workflow

Full iOS pipeline with auto-injected caching (via `cachedBuild`), CocoaPods, testing, archiving, and deployment. The `destination: "auto"` value picks the newest installed iPhone simulator at runtime:

```yaml
format_version: '1'
meta:
  cibuild.io:
    stack: macos-xcode-26.4
    machine_type: standard
    platform: ios
    cachedBuild: true               # auto-injects cache-pull/cache-push (technology: ios)
app:
  envs:
    - WORKSPACE_PATH: MyApp.xcworkspace
    - SCHEME: MyApp
workflows:
  primary:
    steps:
      - activate-ssh-key@1.0.0
      - cocoapods-install@1.0.0
      - xcode-test@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            destination: "auto"
      - xcode-archive@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            distribution_method: app-store
      - app-store-deploy@1.0.0
      - slack@1.0.0:
          is_always_run: true
          inputs:
            webhook_url: "$SLACK_WEBHOOK_URL"
            channel: "#builds"
            text: "iOS build finished: $CIBUILD_BUILD_STATUS"
```

### iOS Pull Request Workflow

Lint, test, and build for review — with CocoaPods caching and QR code for testers:

```yaml
  pull-request:
    steps:
      - activate-ssh-key@1.0.0
      - cache-pull@1.0.0:
          inputs:
            technology: cocoapods
      - cocoapods-install@1.0.0
      - swiftlint@1.0.0:
          is_skippable: true
          inputs:
            strict: "yes"
      - xcode-test@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            destination: "auto"
            is_code_coverage_enabled: "true"
      - xcode-archive@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            distribution_method: development
      - ota-install@1.0.0:
          inputs:
            ipa_url: "$CIBUILD_IPA_PATH"
            bundle_id: com.example.MyApp
            bundle_version: "1.0.0"
            title: "MyApp PR Build"
      - cache-push@1.0.0:
          inputs:
            technology: cocoapods
```

### iOS Release Workflow

Version bump, manual code signing, archive, and App Store upload. The `signing_style: manual` + `provisioning_profiles` inputs produce an ExportOptions.plist with explicit profile-to-bundle-id mappings:

```yaml
  release:
    envs:
      - VERSION_NUMBER: "1.2.0"
    steps:
      - activate-ssh-key@1.0.0
      - cocoapods-install@1.0.0
      - certificate-installer@1.0.0:
          inputs:
            certificate_url: "$DISTRIBUTION_CERTIFICATE_URL"
            certificate_passphrase: "$DISTRIBUTION_CERTIFICATE_PASSPHRASE"
            provisioning_profile_url: "$PROVISIONING_PROFILE_URL"
            keychain_password: "$KEYCHAIN_PASSWORD"
      - set-xcode-build-number@1.0.0:
          inputs:
            project_path: MyApp.xcworkspace
            scheme: $SCHEME
            build_short_version_string: "$VERSION_NUMBER"
            build_version: "$CIBUILD_BUILD_NUMBER"
      - xcode-archive@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            distribution_method: app-store
            automatic_code_signing: "off"
            signing_style: "manual"
            provisioning_profiles: |
              com.example.MyApp=MyApp AppStore
              com.example.MyApp.NotificationService=MyApp NSE AppStore
      - app-store-deploy@1.0.0:
          inputs:
            api_key_id: "$APPLE_API_KEY_ID"
            api_issuer: "$APPLE_API_ISSUER_ID"
            api_key_path: "$APPLE_API_KEY_PATH"
```

### iOS Parallel Test Execution

Build test bundle once, run on multiple simulators in parallel:

```yaml
  build-for-test:
    steps:
      - cocoapods-install@1.0.0
      - xcode-build-for-test@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            destination: "generic/platform=iOS Simulator"

  test-iphone:
    steps:
      - xcode-test-without-building@1.0.0:
          inputs:
            xctestrun: "$CIBUILD_XCTESTRUN_FILE_PATH"
            destination: "auto"

  test-ipad:
    steps:
      - xcode-test-without-building@1.0.0:
          inputs:
            xctestrun: "$CIBUILD_XCTESTRUN_FILE_PATH"
            # auto picks an iPhone. For an iPad, name one the machine has
            # installed (xcrun simctl list devices available).
            destination: "platform=iOS Simulator,name=<installed iPad simulator>"
```

### Android CI Workflow

Full Android pipeline with auto-injected Gradle caching (via `cachedBuild`), lint, unit tests, and deployment:

```yaml
format_version: '1'
meta:
  cibuild.io:
    stack: linux-docker-android-22.04
    platform: android
    cachedBuild: true               # auto-injects cache-pull/cache-push (technology: gradle)
app:
  envs:
    - PROJECT_LOCATION: .
    - MODULE: app
    - VARIANT: debug
workflows:
  primary:
    steps:
      - activate-ssh-key@1.0.0
      - set-java-version@1.0.0:
          inputs:
            java_version: "17"
      - install-missing-android-tools@1.0.0
      - android-unit-test@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            module: $MODULE
            variant: $VARIANT
      - android-lint@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            module: $MODULE
            variant: $VARIANT
      - gradle-build@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            gradle_task: assembleRelease
      - google-play-deploy@1.0.0:
          inputs:
            package_name: com.example.myapp
            track: internal
      - slack@1.0.0:
          is_always_run: true
          inputs:
            webhook_url: "$SLACK_WEBHOOK_URL"
            channel: "#builds"
            text: "Android build finished: $CIBUILD_BUILD_STATUS"
```

### Android Pull Request Workflow

Lint, unit tests, and Detekt static analysis — with Gradle caching:

```yaml
  pull-request:
    steps:
      - cache-pull@1.0.0:
          inputs:
            technology: gradle
      - set-java-version@1.0.0:
          inputs:
            java_version: "17"
      - android-lint@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            module: $MODULE
            variant: debug
      - detekt@1.0.0:
          is_skippable: true
          inputs:
            project_location: $PROJECT_LOCATION
      - android-unit-test@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            module: $MODULE
            variant: debug
      - cache-push@1.0.0:
          inputs:
            technology: gradle
```

### Android Release Workflow

Next version code, signed bundle, upload to Google Play's internal testing track. This is the release workflow `ci init` writes (with `android-build-number` added): the signing values and the Play key are secrets scoped to `release`, and nothing is written into the checkout.

```yaml
  release:
    envs:
      - ANDROID_SIGNING_KEYSTORE_BASE64: ""    # ci secrets add ANDROID_SIGNING_KEYSTORE_BASE64 -w release
      - ANDROID_SIGNING_KEYSTORE_PASSWORD: ""  # ci secrets add ANDROID_SIGNING_KEYSTORE_PASSWORD -w release
      - ANDROID_SIGNING_KEY_ALIAS: ""          # ci secrets add ANDROID_SIGNING_KEY_ALIAS -w release
      - ANDROID_SIGNING_KEY_PASSWORD: ""       # ci secrets add ANDROID_SIGNING_KEY_PASSWORD -w release
      - GOOGLE_PLAY_SERVICE_ACCOUNT_JSON: ""   # ci secrets add GOOGLE_PLAY_SERVICE_ACCOUNT_JSON -w release
    steps:
      - set-java-version@1.0.0:
          inputs:
            java_version: "17"
      - android-build-number@1.0.0:
          inputs:
            source: google-play
            package_name: com.example.myapp
      - gradle-build@1.1.0:                  # signs from the ANDROID_SIGNING_* names
          inputs:
            project_location: $PROJECT_LOCATION
            build_type: aab
            variant: release
      - google-play-deploy@1.1.0:            # key from GOOGLE_PLAY_SERVICE_ACCOUNT_JSON
          inputs:
            package_name: com.example.myapp
            artifact_type: aab
            track: internal
```

### Android UI Testing

Build app and test APKs for instrumented testing:

```yaml
  ui-tests:
    steps:
      - set-java-version@1.0.0:
          inputs:
            java_version: "17"
      - android-build-for-ui-testing@1.0.0:
          inputs:
            project_location: $PROJECT_LOCATION
            module: $MODULE
            variant: debug
```

### Flutter Build + Test + Release

Full Flutter pipeline: install SDK, test with coverage, build for both platforms, create GitHub release:

```yaml
format_version: '1'
meta:
  cibuild.io:
    stack: macos-xcode-26.4
app:
  envs:
    - FLUTTER_PROJECT: .
workflows:
  primary:
    steps:
      - flutter-installer@1.0.0:
          inputs:
            version: stable
      - flutter-test@1.0.0:
          inputs:
            project_location: $FLUTTER_PROJECT
            generate_code_coverage_files: "true"
      - flutter-build@1.0.0:
          inputs:
            project_location: $FLUTTER_PROJECT
            platform: both
            android_output_type: appbundle
            ios_output_type: archive
      - generate-changelog@1.0.0:
          inputs:
            changelog_path: "./artifacts/CHANGELOG.md"
      - github-release@1.0.0:
          inputs:
            tag: "v1.0.0"
            name: "Release 1.0.0"
            changelog_path: "./artifacts/CHANGELOG.md"
            files_to_upload: |
              $CIBUILD_AAB_PATH
      - slack@1.0.0:
          is_always_run: true
          inputs:
            webhook_url: "$SLACK_WEBHOOK_URL"
            text: "Flutter build finished: $CIBUILD_BUILD_STATUS"
```

### Fastlane-Based iOS Workflow

Use Fastlane lanes for build and deployment:

```yaml
  fastlane-release:
    steps:
      - activate-ssh-key@1.0.0
      - cache-pull@1.0.0:
          inputs:
            technology: cocoapods
      - cocoapods-install@1.0.0
      - fastlane@1.0.0:
          inputs:
            lane: "ios release"
            work_dir: "."
            verbose_log: "true"
      - cache-push@1.0.0:
          inputs:
            technology: cocoapods
```

### iOS Nightly Build

Dual-build: App Store release for TestFlight + development build for testers:

```yaml
  nightly:
    steps:
      - activate-ssh-key@1.0.0
      - cocoapods-install@1.0.0
      - set-xcode-build-number@1.0.0:
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            build_version: "$CIBUILD_BUILD_NUMBER"
      - xcode-archive@1.0.0:
          title: "Archive for App Store"
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            distribution_method: app-store
      - app-store-deploy@1.0.0
      - xcode-archive@1.0.0:
          title: "Archive for Testing"
          inputs:
            project_path: $WORKSPACE_PATH
            scheme: $SCHEME
            distribution_method: development
      - ota-install@1.0.0:
          inputs:
            ipa_url: "$CIBUILD_IPA_PATH"
            bundle_id: com.example.MyApp
            bundle_version: "1.0.0"
            title: "MyApp Nightly"
      - slack@1.0.0:
          is_always_run: true
          inputs:
            webhook_url: "$SLACK_WEBHOOK_URL"
            channel: "#nightly"
            text: "Nightly build ready"
```

### Android Nightly Build

Dual-build: AAB for internal Play Store track + APK for testers:

```yaml
  nightly:
    steps:
      - activate-ssh-key@1.0.0
      - set-java-version@1.0.0:
          inputs:
            java_version: "17"
      - change-android-versioncode-and-versionname@1.0.0:
          inputs:
            build_gradle_path: "$PROJECT_LOCATION/app/build.gradle"
            new_version_name: "1.0.0"
            new_version_code: "$CIBUILD_BUILD_NUMBER"
      - gradle-build@1.0.0:
          title: "Build AAB for Play Store"
          inputs:
            project_location: $PROJECT_LOCATION
            gradle_task: bundleRelease
      - sign-apk@1.0.0:
          inputs:
            keystore_url: "file://./release.keystore"
            keystore_password: "$KEYSTORE_PASSWORD"
            keystore_alias: "$KEYSTORE_ALIAS"
      - google-play-deploy@1.0.0:
          inputs:
            package_name: com.example.myapp
            track: internal
      - gradle-build@1.0.0:
          title: "Build APK for Testing"
          inputs:
            project_location: $PROJECT_LOCATION
            gradle_task: assembleDebug
      - slack@1.0.0:
          is_always_run: true
          inputs:
            webhook_url: "$SLACK_WEBHOOK_URL"
            channel: "#nightly"
            text: "Android nightly build ready"
```

## 7. Secrets

Set secrets via CLI: `ci secrets add <KEY>` (global) or `ci secrets add <KEY> -w <workflow>` (workflow-scoped).

File-based secrets (keystores, certificates, JSON keys) use the `file` step — content is base64-encoded in `.cibuild-secrets.json` and decoded at runtime.
