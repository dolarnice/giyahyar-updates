# GiyahYar Updates

This public repository contains update metadata for the GiyahYar Android app.
The application source code and signing keys must never be stored here.

## Update manifest

The app reads the current release metadata from:

`https://raw.githubusercontent.com/dolarnice/giyahyar-updates/main/latest.json`

The manifest is initialized with version code `0` and no published channels.
It does not announce an update until a real release is published and the
manifest is updated with its actual version information.

## Release workflow

1. Build and test the APK from the private application repository.
2. Sign the APK with the existing production signing key.
3. Publish the matching version in each distribution channel that is ready:
   Bazaar, Myket, and direct download.
4. Upload the direct-download APK as an asset of a GitHub Release. Do not
   commit APK binaries to this repository's Git history.
5. Calculate the APK's SHA-256 checksum.
6. Update `latest.json` only after the relevant download destinations are live.
   Add only ready channels to `publishedChannels` and set their
   `published` values to `true`.
7. Verify the manifest, download links, checksum, and availability from an
   Iranian internet connection before announcing the release.

## Manifest fields

- `schemaVersion`: manifest format version.
- `appId`: Android application ID.
- `versionCode`, `versionName`: actual Android release version.
- `releaseDate`: release date in ISO 8601 format.
- `minAndroidVersionCode`: minimum Android API level required by this release.
- `minSupportedVersionCode`: oldest app version allowed to continue.
- `forceUpdate`: whether the app must require an update.
- `releaseNotes`: concise user-facing Persian release notes.
- `publishedChannels`: channels whose release is actually available.
- `channels`: channel-specific store or direct-download destinations.
- `sha256`: SHA-256 checksum of the direct APK.

Do not set placeholder or estimated release values. Keep unpublished channel
URLs empty, and do not enable forced updates until compatibility and rollout
have been verified.
