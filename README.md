# android-apk-compiler

A central workflow that compiles Android projects from Google AI Studio into APKs.
This repo contains only the workflow. Code, secrets, and APKs stay in each project's own repo.

## Connect a new project

`main` belongs to AI Studio. The build setup lives on a separate `apk-build` branch.

1. Publish the Android project from AI Studio to a GitHub repo (`main`).
2. Create an `apk-build` branch from `main`.
3. On that branch, copy `templates/build-apk.yml` to `.github/workflows/build-apk.yml` and push.

## Build a new APK

1. Push changes from AI Studio to `main`.
2. Merge `main` into `apk-build` (never the other way around). The build starts automatically.
3. Download the APK from the run page, under **Artifacts** (kept for 7 days).

The template builds a debug APK. Set `build-type: release` for a release APK.

## Secrets

Set these in the project repo. All of them are optional for debug builds. Release builds need the last three.

| Secret | Purpose |
|---|---|
| `ENV_FILE` | Full content of the `.env` file |
| `RELEASE_KEYSTORE_BASE64` | Release keystore encoded in base64. The key alias must be `upload` |
| `STORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Key password |

Values in `.env` may be embedded in the APK and can be extracted by others. Do not put private keys there.

## Limitations

- Supports only native Android (Kotlin) projects with an `app` module, not AI Studio web apps.
- If the project repo is public, other GitHub users can download the APKs from Artifacts.
