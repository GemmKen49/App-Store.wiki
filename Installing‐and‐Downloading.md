Installing and Downloading

This page explains how OmniStore downloads and installs Android applications.

1. Installing Applications

To install an application:

1. Open Search.
2. Find the application you want to install.
3. Open its application page.
4. Tap Install.
5. Wait for the download and installation process.
6. Confirm the installation through Android when prompted.

OmniStore uses Android's installation system. Users must approve each installation manually.

2. Installation Permissions

Android requires permission for OmniStore to install applications.

To enable this permission:

1. Open OmniStore's Settings.
2. Select Allow installs.
3. Enable the requested permission in Android settings.

Android may still display an installation confirmation for every application.

3. Installation Process

OmniStore processes installations through a foreground service.

Important behaviour:

- Only one installation runs at a time.
- Android handles the actual installation confirmation.
- Each installation requires user approval.
- Tapping the installation notification can bring up Android's confirmation screen if it does not appear automatically.

4. Manual Downloads

The Manual download option downloads an APK file to the device without immediately installing it.

This is useful when users want to keep an APK locally or install it later.

Manual downloads are different from the installation process initiated through the application's primary Install action.

5. Interrupted Downloads

OmniStore preserves download progress when the hosting server supports resuming interrupted downloads.

If the server does not support resuming, the download may need to restart.

6. Wi-Fi-Only Downloads

The Wi-Fi only setting restricts application downloads to Wi-Fi connections.

If a download or installation is paused because a suitable connection is unavailable, OmniStore retries:

- Hourly.
- When OmniStore is opened again.

7. Unsupported Formats

OmniStore does not support:

- ".apks" application bundles.
- ".xapk" application bundles.
- OBB expansion files.

Supported downloads must provide suitable APK files.

8. Older Application Versions

Android normally refuses to install an older application version over a newer installed version.

To install an older version, uninstall the newer version first.

Warning: Uninstalling an application deletes its locally stored data.

See "[Version History](https://github.com/GemmKen49/App-Store/wiki/Version-History)" (Version-History) for more information.

Related Pages

- "[Managing Apps](https://github.com/GemmKen49/App-Store/wiki/Managing-Apps)" (Managing-Apps)
- "[Version History](https://github.com/GemmKen49/App-Store/wiki/Version-History)" (Version-History)
- "[Settings](https://github.com/GemmKen49/App-Store/wiki/Settings)" (Settings)

Previous: "[Managing Apps](https://github.com/GemmKen49/App-Store/wiki/Managing-Apps)" (Managing-Apps)
Next: "[Version History](https://github.com/GemmKen49/App-Store/wiki/Version-History)" (Version-History)