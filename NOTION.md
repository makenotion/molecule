# Notion's Molecule fork

This fork applies the [frame resume fix](https://github.com/makenotion/molecule/pull/1)
to upstream 2.3.0. It prevents duplicate frames from overflowing the output buffer
in `moleculeFlow` with immediate recomposition. Return to upstream once a release
includes this fix.

## Build and publish

Use JDK 17 or newer and Android SDK 37. Set `ANDROID_HOME` to your SDK directory.

```sh
./gradlew :molecule-runtime:jvmTest :molecule-runtime:publishAndroidReleasePublicationToMavenLocal :molecule-runtime:publishJvmPublicationToMavenLocal :molecule-runtime:publishKotlinMultiplatformPublicationToMavenLocal
```

JitPack runs the commands in `jitpack.yml` and publishes the Android, JVM, and
root multiplatform artifacts. Other platforms are not published.

Consume `com.github.makenotion.molecule:molecule-runtime:<commit>` from
`https://jitpack.io`, pinning a full commit SHA. Redirect transitive
`app.cash.molecule` dependencies to the matching JitPack artifacts at the same
commit so both runtimes do not appear on the classpath.
