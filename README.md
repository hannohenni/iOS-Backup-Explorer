# iPhone Backup Explorer

A privacy-focused Progressive Web App for browsing and decrypting encrypted local iPhone backups created by Finder on macOS or Apple Devices on Windows.

The application runs entirely in the browser. The backup folder and password are processed locally; there is no upload endpoint, telemetry, account sign-in, or server-side decryption.

## Application source

The complete PWA source archive is stored as base64 fragments under `.source/` because GitHub's file API does not accept binary files directly. The GitHub Pages workflow joins the fragments, reconstructs the compressed archive, extracts it, and publishes the app.

To unpack manually:

```bash
cat .source/archive.b64.part-* | base64 --decode > iphone-backup-explorer.tar.xz
tar -xJf iphone-backup-explorer.tar.xz
```

## Deploy with GitHub Pages

A GitHub Actions workflow in `.github/workflows/pages.yml` reconstructs and publishes the PWA on pushes to `main`.

1. Open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The workflow will publish the app on pushes to `main`.

After deployment, visit:

https://hannohenni.github.io/iOS-Backup-Explorer/

## Recommended browser

Chrome or Edge on macOS is recommended for the native folder picker and streaming exports. Safari has a folder-upload fallback with more limited support for large backups.

## Important

This project has not been validated against every iOS backup version. Test with a copy of your encrypted backup and keep the original unchanged. Decrypted exports may contain highly sensitive personal data.

The app is an independent browser adaptation based on the decryption algorithms in [jsharkey13/iphone_backup_decrypt](https://github.com/jsharkey13/iphone_backup_decrypt). It is not affiliated with Apple or the original project author. See the included project archive for license notices.
