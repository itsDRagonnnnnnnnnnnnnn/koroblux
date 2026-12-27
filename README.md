# Koroblux GitHub APK build

This is a **best-effort Android resource rebrand workflow**, not a recovered game project.

## Setup
1. Create a GitHub repository named `Koroblux`.
2. Upload the original authorized `Rokori.apk` into the repository root. The filename must be exactly `Rokori.apk`.
3. Upload this folder's contents to the repository (including `.github/workflows/build-koroblux.yml`).
4. In GitHub, open **Actions** → **Build Koroblux APK** → **Run workflow**.
5. When it finishes, open the run and download the `Koroblux-APK` artifact.

## Important limitations
- This workflow attempts to replace `Rokori` text in decoded Android XML resources and rebuild/sign the APK.
- It does **not** change text or branding inside compiled native libraries (for example `libroblox.so`), remote servers, downloaded game content, or encrypted/packed assets.
- It does not guarantee the app will install or run after rebuilding. Test on a spare device and keep the original APK.
- The generated APK uses a temporary debug signing key. It will not update an existing Rokori installation signed with a different key; uninstalling the original may be required, which can erase local app data. Do not uninstall unless your data is backed up.
- This does not create a new Roblox-like game or grant rights to redistribute third-party engine/client code. Only use it if you have permission to modify and distribute the APK and all included components.

## Branding asset
`branding/koroblux-logo.png` is the supplied Koroblux logo. The workflow keeps it in the repository but does not automatically replace launcher/splash artwork because the correct resource mapping has not been identified.
