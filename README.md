# CBTA Video Downloader

This repository is part of the historical development lineage of Cambodian Blind Tech Access (CBTA) media tools.

## Repository contents

- `CBTA-Video-Downloader.zip` — archived project source package.
- `CBTA-Media-Center-Step205-Volume-Balance-Controls-.zip` — historical CBTA Media Center Step205 source archive.
- `build.gradle.kts`, `settings.gradle.kts`, and `gradle.properties` — Gradle configuration files at the repository root.
- `.github/workflows/android-build.yml` — GitHub Actions workflow.

## Important project distinction

The Step205 archive is a historical baseline artifact. This repository must not be treated as the current CBTA Media Center source repository. The active CBTA Media Center project is maintained separately in the private repository:

- [CBTA Media Center](https://github.com/Phavid/CBTA-Media-Center)

Keep historical archives intact. Do not replace or delete them when preparing newer source snapshots.

## Root-level structure review

The current `main` branch tree contains the files listed above, but does not show an `app/` directory or Android source tree at the repository root. The root `settings.gradle.kts` includes an `:app` module and names the project `CBTA-Media-Center`, not `CBTA-Video-Downloader`.

The current workflow unpacks `CBTA-Video-Downloader.zip` into a temporary directory, searches the extracted archive for `settings.gradle.kts`, and attempts to build the extracted project. Therefore, the archive's internal structure is essential to determining whether this workflow can succeed.

These are source-layout observations only. The ZIP has not been extracted or inspected in this review, and the workflow has not been executed here. Do not infer that the Android project is complete or buildable from the presence of these configuration files.

## Build and verification

Before changing the workflow or source, inspect the ZIP contents and confirm that it contains a valid Gradle project with the expected `:app` module. Review dependencies and workflow results before building an APK. Report source review, automated tests, APK build, emulator testing, real-device testing, and TalkBack testing separately.

## Accessibility

The project lineage aims to support blind and visually impaired users. Any future changes should preserve TalkBack compatibility and accessible Android controls.
