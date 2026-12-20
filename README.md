# 👋🧩 HelioFloxZ · Morphe Patches

A community-facing collection of Morphe patches maintained by **HelioFloxZ**. This repository contains patches for supported Android apps, with compatibility details and source code available for anyone to inspect.

## ❓ About

This is my personal Morphe patch source. Each patch is developed for a specific app and version, so compatibility can vary between releases and devices.

### How to use these patches

**Recommended:** Add this repository directly in Morphe Manager using the button below.

<a href="https://morphe.software/add-source?github=HelioFloxZ/bestest-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

Or open Morphe Manager and manually add this source:

`https://github.com/HelioFloxZ/bestest-patches`

After adding the source:

1. Open the repository's patch list in Morphe Manager.
2. Check the supported app and version shown for the patch.
3. Select the patch you want and follow Morphe Manager's prompts.
4. Install and test the patched app.

**Important:** Always keep a copy of the original app and your important data. A patch marked experimental may not work on other app versions or devices. Do not assume a patch is compatible just because the app has the same name.

## 🩹 Patches list

<!-- PATCHES_START -->
> **[v1.0.0-dev.1](https://github.com/HelioFloxZ/bestest-patches/releases/tag/v1.0.0-dev.1)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`dev`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**2 patches** across **2 apps**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**Google Phone**](PATCHES.md#google-phone-comgoogleandroiddialer) | 1 | `experimental 251.0.1043207106-publicbeta-downloadable` | [`com.google.android.dialer`](https://play.google.com/store/apps/details?id=com.google.android.dialer) |
| 2 | [**XYZ app**](PATCHES.md#xyz-app-comexampleapp) | 1 | `2.0.0`, `1.0.2` | [`com.example.app`](https://play.google.com/store/apps/details?id=com.example.app) |
<!-- PATCHES_END -->

See [PATCHES.md](PATCHES.md) for the generated patch details and supported versions.

## 🧪 Compatibility and safety

- Check the exact app version before applying a patch.
- Experimental patches are version-specific and may stop working after an app update.
- Google Phone call-recording availability can still depend on Google's country, device, and feature eligibility checks.
- Follow local laws and make sure everyone on a call is appropriately informed before recording.
- If a patch causes problems, remove the patched app and reinstall the original version.

## 🐛 Issues and contributions

Found a bug or compatibility issue? Open a GitHub issue and include:

- The patch name.
- The target app version and package name.
- Your Android version and device model.
- The error message or a clear description of what happened.

Please do not include private call recordings, phone numbers, account details, or other personal information in issue reports.

## 🛠️ Building locally

1. Clone this repository.
2. Run `./gradlew buildAndroid`.
3. Find the generated `.mpp` file in `patches/build/libs/patches-*.mpp`.
4. Add the built patch bundle to Morphe Manager and test it with the matching app version.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for build and patching guidance.

## 📜 License

UserXYZ Patches are licensed under the [GNU General Public License v3.0](LICENSE).
