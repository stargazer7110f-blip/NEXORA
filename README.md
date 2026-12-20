# NEXORA

NEXORA is an Android launcher project for Minecraft: Java Edition, designed around separate PvP, Survival, and Custom game profiles.

## Current state

The repository builds an Android Minecraft Java runtime from [Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android), with NEXORA package identity and launcher changes applied during CI.

A buildable APK exists, but this is still an early NEXORA fork/overlay, **not a finished Lunar Client replacement**. The target-device launch, login, graphics, HUD, and full gameplay compatibility still need hands-on testing.

## Implemented in the NEXORA overlay

- NEXORA application label and package ID: `com.nexora.client`.
- PvP, Survival, and Custom profile presets stored in the launcher's profile database.
- Separate game directories for each preset (`NEXORA/PvP`, `NEXORA/Survival`, and `NEXORA/Custom`). This separates saves, options, resource packs, and mods.
- A shortcut to the selected profile's mods directory.
- A direct Fabric loader installation entry point using the upstream Fabric installer.
- Existing upstream profile editor for selecting a Minecraft version, game directory, renderer, Java runtime, JVM arguments, and touch-control layout.
- Existing upstream mod-loader installation flows, including Fabric and other loaders supported by the runtime.

The profile-aware mod enable/disable panel is being added and must pass CI before it is considered validated.

## Still in development

- Test Fabric installation and game launch on the target Android device.
- Complete and validate profile-aware mod management.
- NEXORA-specific graphics/performance presets.
- A dedicated HUD/visual settings experience.
- A more complete NEXORA home screen and onboarding.
- Release signing and distribution after functional testing.

## Build

GitHub Actions runs `.github/workflows/build-engine-validation.yml`. It checks out the upstream Amethyst runtime, applies the NEXORA overlay, builds the Android debug APK, verifies its package identity, and uploads the APK as an Actions artifact.

A successful CI build verifies compilation and package metadata only. It does **not** prove that Minecraft launches correctly on every device or that all planned NEXORA features are complete.

## Runtime foundation and licensing

The runtime is based on [AngelAuraMC/Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android). Amethyst is licensed under GNU LGPLv3. Distributed modified binaries must retain applicable notices and comply with LGPLv3, including source-code obligations where applicable. Third-party components retain their own licenses.

- [Amethyst source](https://github.com/AngelAuraMC/Amethyst-Android)
- [Amethyst license](https://github.com/AngelAuraMC/Amethyst-Android/blob/v3_openjdk/LICENSE)
