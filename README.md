# NEXORA

NEXORA is a planned Android launcher experience for Minecraft: Java Edition.

> **Current status:** this repository is at the engine-integration stage. It does not yet contain a branded, installable NEXORA APK. The first milestone is to build and validate the Android Java Edition runtime that NEXORA will customize.

## Runtime foundation

NEXORA is intended to use [AngelAuraMC/Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android) as its Minecraft Java runtime foundation rather than reimplementing the JVM, rendering stack, version installer, and mod-loader support from scratch.

The upstream project documents Android builds with:

```bash
git clone --recursive https://github.com/AngelAuraMC/Amethyst-Android.git
cd Amethyst-Android
./gradlew :app_pojavlauncher:assembleDebug
```

The upstream README reports support for Minecraft Java versions and Fabric/Forge modding. Compatibility still needs to be tested on the target device before NEXORA can make any device-specific claims.

## NEXORA milestones

- [ ] Build and test the upstream Android runtime in CI.
- [ ] Establish a maintained NEXORA fork/overlay and preserve all upstream license notices.
- [ ] Apply NEXORA branding and launcher navigation.
- [ ] Add independent profiles (PvP / Survival / Custom) with per-profile game version, loader, mods, and settings.
- [ ] Add profile-aware mod management and Fabric installation flow.
- [ ] Add graphics, controls, and HUD/visual settings.
- [ ] Test installation, login, game launch, and performance on supported Android devices.
- [ ] Publish a signed release APK only after the above tests pass.

## Build validation

The workflow in `.github/workflows/build-engine-validation.yml` builds the upstream Amethyst Android project and stores its debug APK as a CI artifact. **That artifact is an upstream engine validation build, not a NEXORA-branded launcher release.**

## Licensing

Amethyst is licensed under GNU LGPLv3. NEXORA must retain applicable notices, comply with LGPLv3 when distributing modified binaries, and separately respect the licenses of bundled components. See the upstream [LICENSE](https://github.com/AngelAuraMC/Amethyst-Android/blob/v3_openjdk/LICENSE) and dependency notices before redistribution.

## Links

- Runtime source: https://github.com/AngelAuraMC/Amethyst-Android
- Runtime build instructions: https://github.com/AngelAuraMC/Amethyst-Android#building


## Build validation
The Android engine validation workflow installs both Java 8 (for legacy subproject toolchains) and Java 17 (for the Android Gradle build). It builds the upstream Amethyst runtime as a separate validation artifact; this is not yet a branded NEXORA APK.


Engine build validation now uses Android API 37 to satisfy the runtime library metadata requirement.


The CI build now targets Android API 36.1 using the minor API level setting, while installing the available Android 36 platform package. This avoids relying on an unavailable `platforms;android-37` SDK package.
