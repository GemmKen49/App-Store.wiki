<h1>Searching for Apps</h1>
<p>OmniStore supports searching for applications from multiple sources. This page explains how to find applications and open their information pages.</p>
<h2>1. Searching for Applications</h2>
<p>Open the <strong>Search</strong> section and enter the name of the application you want to find.</p>
<p>Available search sources include Google Play and F-Droid.</p>
<h3>Google Play Search</h3>
<p>Google Play search retrieves information from the public Google Play website before looking up application names using the signed-in Google account.</p>
<p>Google Play services are not required.</p>
<p>However, downloading applications is restricted to:</p>
<ul>
<li>Free applications.</li>
<li>Applications already owned by the signed-in account.</li>
</ul>
<p>Refer to <a href="Google-Play">Google Play</a> for account configuration instructions.</p>
<h3>F-Droid Search</h3>
<p>F-Droid search uses the indexes from configured repositories.</p>
<p>Repository indexes are:</p>
<ul>
<li>Signature-checked before use.</li>
<li>Cached for six hours.</li>
<li>Rechecked when a manual synchronization is performed.</li>
</ul>
<h3>GitHub Applications</h3>
<p>OmniStore retrieves suitable APK files from the newest stable GitHub release.</p>
<p>GitHub responses are cached for five minutes.</p>
<p>When the GitHub API rate limit is reached, OmniStore uses the public release page as a fallback for installation and update checks.</p>
<p>This fallback does not provide GitHub's file checksum verification.</p>
<p>See <a href="GitHub-Integration">GitHub Integration</a> for more information.</p>
<h2>2. Opening Direct Links</h2>
<p>OmniStore supports direct APK URLs and webpages containing APK download links.</p>
<p>To open a link:</p>
<ol>
<li>Copy the APK URL or webpage address.</li>
<li>Open <strong>Search</strong>.</li>
<li>Paste the link into the search field.</li>
<li>Open the resulting application page.</li>
</ol>
<p>GitHub and web links also support filtering by file name.</p>
<h2>3. Linking Already Installed Applications</h2>
<p>Applications previously installed from GitHub or a direct link can be associated with OmniStore.</p>
<ol>
<li>Open the application's page.</li>
<li>Open the <strong>⋮</strong> menu.</li>
<li>Select <strong>Link an installed app</strong>.</li>
<li>Follow the available application selection process.</li>
</ol>
<p>Once linked, OmniStore can manage the application through its application page.</p>
<h2>4. Application Information Pages</h2>
<p>Selecting an application opens its information page.</p>
<p>Depending on the application's installation status, the page provides different actions.</p>

Status | Available Actions
-- | --
Not installed | Track and Install
Installed | Uninstall and Update/Open


<h2>Related Pages</h2>
<ul>
<li><a href="Google-Play">Google Play</a></li>
<li><a href="GitHub-Integration">GitHub Integration</a></li>
<li><a href="Managing-Apps">Managing Apps</a></li>
</ul>
<p><strong>Previous:</strong> <a href="Getting-Started">Getting Started</a><br />
<strong>Next:</strong> <a href="Managing-Apps">Managing Apps</a></p>