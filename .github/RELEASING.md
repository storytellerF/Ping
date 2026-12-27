# Android releases

Publish a GitHub Release for the tag to trigger the Release APK build. Configure the
`SIGNING_KEY` (Base64 keystore), `ALIAS`, `STORE_PASSWORD`, and `KEY_PASSWORD` repository secrets
before publishing. The build job restores the keystore, signs the APK, and saves it as the
`ping-apk` Actions artifact. The upload job attaches the APK to the published release and replaces
any same-named asset on reruns.

Pull requests and pushes to `main` run debug unit tests. Only pushes to `main` save the Gradle cache.
Release builds start from the tag and may restore Gradle caches without saving them.

Pushes to `main` build the Alpha APK and upload it as an Actions artifact. The Alpha APK
is signed when the signing secrets are configured. If the signing key is absent, the Alpha
artifact is unsigned and must be signed before installation.
