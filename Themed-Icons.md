Themed Icons is a feature that adapt app icons to the launcher's color scheme:

<img src="https://user-images.githubusercontent.com/15646950/156931583-3b7cd6c4-1f32-468b-8913-cfe4302e96ac.png" width="300">
<br>
<img src="https://user-images.githubusercontent.com/15646950/156931582-dc7cb295-48d5-424a-b2c1-abc519ee6487.png" width="300">

It was first introduced by Google on Android 12. Unfortunately, Google did not provide an official API for third party app developers to support themed icons in their apps (this will change in Android 13) but hardcoded all the themed icons directly into the Pixel Launcher. This means: only Google icons are supported and there is no official way for third party launchers to use these icons. Kvæsitso still offers support for themed icons (go to Settings > Appearance > Themed Icons to enable it). However it does not include any hardcoded icons so you need to install certain additional packages to make this feature work. These additional packages are:

- [Pixel Launcher](https://play.google.com/store/apps/details?id=com.google.android.apps.nexuslauncher), to provide Themed Icons for most of the Google apps and system apps
  - If the Pixel launcher is not already preinstalled on your device, you can also install [this package](https://github.com/MM2-0/fdroid/blob/main/fdroid/repo/de.mm20.launcher2.themedicons_1.apk) instead, which includes the same icons extracted from the Pixel Launcher.
- [Lawnicons](https://github.com/LawnchairLauncher/lawnicons), a community effort to provide themed icons for third party apps, started by the Lawnchair developers

Kvæsitso automatically detects which of these packages are installed. You might need to restart the launcher or disable/re-enable the Themed Icons feature again to detect newly installed packages.