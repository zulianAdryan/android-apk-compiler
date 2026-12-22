# android-apk-compiler

A central workflow that compiles Android projects from Google AI Studio into APKs.
This repo contains only the workflow. Code, secrets, and APKs stay in each project's own repo.

## Connect a new project

1. Publish the Android project from AI Studio to a GitHub repo.
2. Copy `templates/build-apk.yml` to `.github/workflows/build-apk.yml` in the project repo.
3. Push to `main`, or run it manually from the **Actions** tab.
4. Download the APK from the run page, under **Artifacts** (kept for 7 days).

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
