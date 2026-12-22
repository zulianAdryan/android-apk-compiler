# android-apk-compiler

Workflow terpusat untuk meng-compile project Android dari Google AI Studio menjadi APK.
Repo ini hanya berisi workflow. Kode, secret, dan APK tetap berada di repo masing-masing project.

## Menyambungkan project baru

1. Publish project Android dari AI Studio ke repo GitHub.
2. Salin `templates/build-apk.yml` ke `.github/workflows/build-apk.yml` di repo project.
3. Push ke `main`, atau jalankan manual dari tab **Actions**.
4. Unduh APK dari halaman run, bagian **Artifacts** (tersimpan 7 hari).

## Secret (di repo project, semuanya opsional untuk debug)

| Secret | Kegunaan |
|---|---|
| `ENV_FILE` | Isi lengkap file `.env` |
| `RELEASE_KEYSTORE_BASE64` | Keystore release dalam base64, alias key harus `upload` |
| `STORE_PASSWORD` | Password keystore |
| `KEY_PASSWORD` | Password key |

Nilai di `.env` bisa ikut tertanam di APK dan dapat diekstrak orang lain. Jangan isi dengan kunci rahasia.

## Batasan

- Hanya project Android native (Kotlin) dengan module `app`, bukan app web AI Studio.
- Jika repo project public, APK di Artifacts bisa diunduh pengguna GitHub lain.
