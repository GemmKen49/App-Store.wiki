<h1>OmniStore User Guide</h1>
<h2>1. Introduction</h2>
<p>OmniStore allows users to search, download, install, and manage Android applications from multiple sources, including Google Play, F-Droid, GitHub, and direct APK links.</p>
<p>This guide explains how to configure OmniStore, manage applications, check for updates, and use its available features.</p>
<h2>2. Getting Started</h2>
<h3>2.1. Installation Permissions</h3>
<p>Before installing applications through OmniStore, Android must allow installations from the app.</p>
<ol>
<li>Open <strong>Settings</strong> in OmniStore.</li>
<li>Navigate to <strong>Allow installs</strong>.</li>
<li>Enable the installation permission.</li>
<li>When prompted by Android, confirm each application installation.</li>
</ol>
<p>Android requires user confirmation for every installation. OmniStore cannot silently install applications.</p>
<h3>2.2. Google Play Setup</h3>
<p>OmniStore supports downloading free applications from Google Play using a separate Google account.</p>
<ol>
<li>Open the Google Play sign-in option.</li>
<li>Enter the email address of a spare Google account.</li>
<li>Tap <strong>Sign in with Google</strong>.</li>
<li>Complete the sign-in process on Google's authentication page.</li>
<li>Review and accept the request by tapping <strong>I agree</strong>.</li>
</ol>
<p><strong>Important Notes:</strong></p>
<ul>
<li>A separate Google account is strongly recommended. Do not use your primary Google account.</li>
<li>Google Play services are not required.</li>
<li>Only free applications, or applications already owned by the signed-in account, can be downloaded.</li>
<li>Google Play search retrieves information from the public Play Store website before looking up application details using the signed-in account.</li>
</ul>
<h3>2.3. F-Droid Setup</h3>
<p>OmniStore supports F-Droid repositories and verifies their index signatures before using their contents.</p>
<ul>
<li>Repository indexes are cached for six hours.</li>
<li>A manual synchronization forces a new index check.</li>
<li>Additional third-party repositories can be configured through Settings.</li>
</ul>
<h3>2.4. GitHub Setup</h3>
<p>OmniStore retrieves the latest stable GitHub release containing a suitable APK.</p>
<ul>
<li>GitHub API responses are cached for five minutes.</li>
<li>When the API rate limit is reached, OmniStore falls back to the public release page for installation and update checks.</li>
<li>The fallback method does not verify the APK against GitHub's published file checksum.</li>
<li>Signing in to GitHub increases the available API rate limit.</li>
</ul>
<h3>2.5. Using Direct Links</h3>
<p>OmniStore also supports direct APK links and web pages containing APK download links.</p>
<ol>
<li>Copy the APK URL or webpage address.</li>
<li>Paste it into the <strong>Search</strong> field.</li>
<li>Open the corresponding application page.</li>
</ol>
<p>For applications already installed from GitHub or a direct link, use <strong>Link an installed app</strong> from the application's page menu to associate the installed application with OmniStore.</p>
<h2>3. Searching and Browsing Applications</h2>
<h3>3.1. Searching Applications</h3>
<p>OmniStore supports application discovery through its available sources:</p>
<ul>
<li><strong>Google Play:</strong> Searches the public Play Store website and retrieves application details using the signed-in account.</li>
<li><strong>F-Droid:</strong> Searches indexed applications from configured repositories.</li>
<li><strong>GitHub:</strong> Retrieves suitable APK files from the latest stable releases.</li>
<li><strong>Direct Links:</strong> Accepts APK URLs and webpages containing APK download links.</li>
</ul>
<h3>3.2. Opening Application Pages</h3>
<p>Tap an application from either <strong>Search</strong> or <strong>My apps</strong> to open its application page.</p>
<p>Depending on the application's installation status, the available primary actions include:</p>

Application Status | Available Actions
-- | --
Not installed | Track and Install
Installed | Uninstall and Update/Open


<hr />
<p><em>End of OmniStore User Guide.</em></p>
OmniStore User Guide

1. Introduction

OmniStore allows users to search, download, install, and manage Android applications from multiple sources, including Google Play, F-Droid, GitHub, and direct APK links.

This guide explains how to configure OmniStore, manage applications, check for updates, and use its available features.

2. Getting Started

2.1. Installation Permissions

Before installing applications through OmniStore, Android must allow installations from the app.

1. Open Settings in OmniStore.
2. Navigate to Allow installs.
3. Enable the installation permission.
4. When prompted by Android, confirm each application installation.

Android requires user confirmation for every installation. OmniStore cannot silently install applications.

2.2. Google Play Setup

OmniStore supports downloading free applications from Google Play using a separate Google account.

1. Open the Google Play sign-in option.
2. Enter the email address of a spare Google account.
3. Tap Sign in with Google.
4. Complete the sign-in process on Google's authentication page.
5. Review and accept the request by tapping I agree.

Important Notes:

- A separate Google account is strongly recommended. Do not use your primary Google account.
- Google Play services are not required.
- Only free applications, or applications already owned by the signed-in account, can be downloaded.
- Google Play search retrieves information from the public Play Store website before looking up application details using the signed-in account.

2.3. F-Droid Setup

OmniStore supports F-Droid repositories and verifies their index signatures before using their contents.

- Repository indexes are cached for six hours.
- A manual synchronization forces a new index check.
- Additional third-party repositories can be configured through Settings.

2.4. GitHub Setup

OmniStore retrieves the latest stable GitHub release containing a suitable APK.

- GitHub API responses are cached for five minutes.
- When the API rate limit is reached, OmniStore falls back to the public release page for installation and update checks.
- The fallback method does not verify the APK against GitHub's published file checksum.
- Signing in to GitHub increases the available API rate limit.

2.5. Using Direct Links

OmniStore also supports direct APK links and web pages containing APK download links.

1. Copy the APK URL or webpage address.
2. Paste it into the Search field.
3. Open the corresponding application page.

For applications already installed from GitHub or a direct link, use Link an installed app from the application's page menu to associate the installed application with OmniStore.

3. Searching and Browsing Applications

3.1. Searching Applications

OmniStore supports application discovery through its available sources:

- Google Play: Searches the public Play Store website and retrieves application details using the signed-in account.
- F-Droid: Searches indexed applications from configured repositories.
- GitHub: Retrieves suitable APK files from the latest stable releases.
- Direct Links: Accepts APK URLs and webpages containing APK download links.

3.2. Opening Application Pages

Tap an application from either Search or My apps to open its application page.

Depending on the application's installation status, the available primary actions include:

Application Status| Available Actions
Not installed| Track and Install
Installed| Uninstall and Update/Open

The additional actions are available through the ⋮ menu.

3.3. Application Page Menu

The application page menu provides the following operations:

Option| Description
Manual download| Downloads an APK file without installing it immediately.
App info| Displays Android application information.
Version history| Displays available application versions.
Reinstall| Reinstalls the application.
Check for update| Manually checks for available updates.
Ignore this version| Skips the currently available version until a newer version appears.
Link an installed app| Associates an already installed application with OmniStore.
Remove| Removes the application from the relevant OmniStore list.
Include in the nightly check| Controls whether the application is included in scheduled update checks.

An application excluded from the nightly check can still be checked manually using Check for update.

4. Application Information and Previews

4.1. GitHub Application Previews

For GitHub-hosted applications, OmniStore retrieves preview images from the project's README file.

- Very long README files are shortened.
- Preview availability depends on whether the project README contains suitable images.
- Direct APK links do not provide application descriptions, changelogs, or previews.

4.2. Picture Viewer

When viewing application preview images:

- Tap the image to hide or display the viewer controls.
- Pinch to zoom in or out.
- Double-tap to zoom.
- Tap Download to save the image to "Pictures/OmniStore".

5. Version History and Manual Downloads

5.1. Viewing Version History

Open an application's page and select Version history.

Available versions are grouped by their version series.

For example, version series "1.2" may contain:

- 1.2.3
- 1.2.2
- 1.2.1

Tap a version to view its available APK files.

Supported sources include:

Source| Version Availability
F-Droid repositories| Up to ten versions
GitHub releases| Available releases
Webpages| APK files listed on the webpage
Google Play| Requires the version code

5.2. Downloading and Installing Older Versions

Android normally prevents installing an older application version over a newer installed version.

To install an older version:

1. Open the application's version history.
2. Select the desired version.
3. View its available APK files.
4. Download or select the desired APK.
5. If Android rejects the installation because a newer version is installed, uninstall the existing application first.
6. Install the downloaded older version.

Warning: Uninstalling an application deletes its locally stored application data.

If a newer version was previously skipped, OmniStore continues ignoring that version until another newer version becomes available.

5.3. Manual Download vs. Version History

These two features have different behaviours:

- Manual download: Downloads the APK file to the phone without immediately installing it.
- Version history: Allows users to select a version and proceed with downloading and installation.

5.4. Application Permissions

F-Droid provides application permission information through its repository metadata.

For applications from other sources, users can download the APK and inspect its permissions separately.

6. Managing Applications

6.1. My Apps

The My apps section contains applications tracked by OmniStore.

Users can manage installed applications, check for updates, and initiate bulk update operations.

6.2. Update All

The Update all feature queues every available application update.

Updates are processed one at a time, and Android still requires individual confirmation for each installation.

6.3. Import Installed Applications

OmniStore can import applications already installed on the device.

1. Open the relevant import option.
2. Allow OmniStore to inspect installed applications if prompted.
3. OmniStore matches the installed applications against configured F-Droid repositories.
4. If signed in to Google Play, it also attempts to match applications against the account.

Privacy Note: When Google Play matching is enabled, application package names are sent to Google.

7. Automatic Update Checks

7.1. Nightly Update Checks

OmniStore automatically checks applications in My apps for updates at 1:00 AM.

If an application source is unreachable or the device is powered off, OmniStore retries:

- Hourly when a check cannot be completed.
- Shortly after the device restarts.

When updates are found, OmniStore sends a notification.

Important: Nightly checks only notify users about available updates. Applications are never installed automatically.

7.2. Required Background Permissions

For scheduled update checks to function properly:

1. Enable notifications for OmniStore.
2. Open Android's application settings.
3. Locate the battery or background activity settings.
4. Enable Allow background activity.

Force-stopping OmniStore cancels its scheduled update checks until the application is opened again.

7.3. Nightly Check on Wi-Fi Only

The Nightly check on Wi-Fi only setting restricts scheduled update checks to unmetered network connections.

- When no suitable connection is available, checks are postponed.
- OmniStore retries hourly.
- Check now bypasses this network restriction.
- Applications individually excluded from nightly checks remain excluded when using Check now.

7.4. Wi-Fi Only Downloads

The Wi-Fi only setting applies to application downloads.

If a download or installation is paused because a suitable connection is unavailable, OmniStore retries hourly or when the application is opened again.

8. Downloads and Installation Management

8.1. Installation Process

Application installations are handled through an Android foreground service.

- Only one installation runs at a time.
- Android displays its own installation confirmation.
- Users must approve each installation manually.

If the Android installation confirmation does not appear, tap the corresponding OmniStore notification to bring up the installation process.

8.2. Interrupted Downloads

OmniStore preserves download progress when the hosting server supports download resumption.

If the server does not support resuming, the download may need to restart.

9. Third-Party F-Droid Repositories

OmniStore allows users to add additional F-Droid repositories.

9.1. Adding a Repository

1. Open Settings.
2. Navigate to F-Droid repositories.
3. Paste the repository address.
4. Save the repository configuration.
5. Synchronize the repository to retrieve and verify its index.

Repository addresses ending with "?fingerprint=..." are supported and understood by OmniStore.

9.2. Repository Compatibility

Third-party repositories must publish the current F-Droid index format using "entry.jar".

Very old repository formats are not supported.

OmniStore verifies repository index signatures before using repository data.

10. Backup and Restore

OmniStore supports backing up and restoring selected application settings.

10.1. Backup

The backup includes:

- Tracked application list.
- Configured F-Droid repositories.
- Wi-Fi-only download setting.

Sign-in information and authentication credentials are not included.

10.2. Restore

When restoring a backup:

- Missing application entries are added.
- Existing entries are retained.
- Existing settings are not overwritten unnecessarily.
- Sign-in information must be configured again separately.

11. GitHub Authentication

GitHub authentication increases the available API rate limit.

OmniStore supports two authentication methods.

11.1. Personal Access Token

1. Open "[GitHub Personal Access Token Creation](https://github.com/settings/tokens/new)" (https://github.com/settings/tokens/new).
2. Create a new token.
3. Do not assign any scopes or additional permissions.
4. Copy the generated token.
5. Paste it into OmniStore's GitHub sign-in section.

11.2. OAuth Device Flow

Alternatively, users can configure GitHub OAuth authentication.

1. Open "[GitHub OAuth Application Settings](https://github.com/settings/applications/new)" (https://github.com/settings/applications/new).
2. Create a new OAuth application.
3. Enter any application name.
4. Set both the homepage URL and authorization callback URL to your repository's address.
5. Enable Enable Device Flow.
6. Save the OAuth application.
7. Copy the generated client ID.
8. Paste the client ID into OmniStore.

A client secret is not required.

12. Google Play Authentication Backup

If the in-app Google authentication page is blocked or unavailable, users can manually obtain an AAS token using "apkeep".

12.1. Generating an AAS Token

1. Use a computer with "apkeep" available.
2. Follow the instructions in the "[apkeep Google Play Usage Guide](https://docs.rs/crate/apkeep/1.0.0/source/USAGE-google-play.md)" (https://docs.rs/crate/apkeep/1.0.0/source/USAGE-google-play.md).
3. Generate the required AAS token.
4. Copy the token.
5. Open OmniStore's Google Play authentication settings.
6. Select Use an AAS token instead.
7. Paste the generated token.

This provides an alternative authentication method when the in-app sign-in page cannot be accessed.

13. Limitations

OmniStore has the following limitations:

- No silent installations: Android requires user confirmation for every application installation.
- No automatic installations: Scheduled update checks only notify users; they do not install updates automatically.
- No OBB expansion files: Applications requiring separate OBB expansion files are not supported.
- No APK bundles: ".apks" and ".xapk" formats are not supported.
- No private GitHub repositories: Only publicly accessible GitHub releases are supported.

14. Troubleshooting

Issue| Possible Explanation / Solution
Installation permission denied| Enable Allow installs in OmniStore settings and confirm Android's permission request.
Android installation prompt does not appear| Tap the corresponding installation notification.
GitHub requests are rate limited| Sign in with GitHub to increase the API rate limit.
GitHub APK checksum is unavailable| OmniStore may be using its public release page fallback because of API rate limiting.
F-Droid repository cannot synchronize| Verify the repository address and ensure it supports the current "entry.jar" index format.
Nightly checks do not run| Enable notifications and background activity. Ensure OmniStore has not been force-stopped.
Downloads remain paused| Check the Wi-Fi-only setting and network availability. Reopen OmniStore to trigger another retry.
Older application version cannot be installed| Uninstall the newer version first. Note that this deletes application data.
Google Play authentication fails| Try the manual AAS token method if the in-app authentication page is inaccessible.

---

End of OmniStore User Guide.