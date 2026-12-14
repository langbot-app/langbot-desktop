# LangBot Desktop

Release repository for **LangBot Desktop (beta)**, the Windows and macOS launcher that installs and runs [LangBot](https://github.com/langbot-app/LangBot) on your own computer.

- **Download:** <https://langbot.app/desktop>, served by the `download.langbot.app` mirror. You can also use this repository's [Releases](https://github.com/langbot-app/langbot-desktop/releases).
- **Source:** [`langbot-app/LangBot` → `desktop/`](https://github.com/langbot-app/LangBot/tree/master/desktop)
- **Need your bot online 24/7?** The desktop app only runs while your computer is on. [LangBot Cloud](https://cloud.langbot.app) runs it for you.

The beta is not code-signed yet. See the download page for how to open it the first time.

## Releasing

1. Set `langbot_ref` in `source.json` to the LangBot commit to build. Its `desktop/src-tauri/tauri.conf.json` `version` must equal the tag without `v`.
2. Publish a GitHub Release tagged `vX.Y.Z[-beta.N]`. Mark beta builds as pre-release.
3. `release.yml` builds and uploads:
   - `LangBot-Desktop-<version>-macos-arm64.dmg`
   - `LangBot-Desktop-<version>-macos-x64.dmg`
   - `LangBot-Desktop-<version>-windows-x64-setup.exe`
   - `checksums.txt`
   - for in-app updates (sources with the updater, v0.1.0-beta.3 and later): `LangBot-Desktop-<version>-macos-arm64.app.tar.gz`, `LangBot-Desktop-<version>-macos-x64.app.tar.gz` and `updater.json`, the manifest with each package's URL and signature (Windows updates with the installer above)
4. The `langbot-landing-page` mirror job (hourly) publishes the files to `https://download.langbot.app/desktop/` and updates `desktop/latest.json` and `desktop/updater.json`. Installed apps learn about the release from `desktop/updater.json`, so in-app updates start once the mirror job has run.

### Update signing key

Update packages are signed with a Tauri updater key (minisign, not OS code signing). The workflow reads it from two repository secrets: `TAURI_SIGNING_PRIVATE_KEY` (the private key file's content) and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`. The public key is `plugins.updater.pubkey` in LangBot's `desktop/src-tauri/tauri.conf.json`, compiled into every app.

Keep a backup of the private key and password. If they are lost, or the key is replaced, apps already installed reject every later update and users have to reinstall by hand.

To rebuild an existing release, run the workflow manually with its tag.
