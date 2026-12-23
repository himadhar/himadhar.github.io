---
layout: page
title: Sanchalan — Privacy Policy
permalink: /sanchalan/privacy/
---

<h2 style="display: flex; gap: 16px; align-items: center; margin-bottom: 1em;">
  <img src="{{ site.baseurl }}/assets/apps/sanchalan/splash-icon.png" alt="Sanchalan logo" width="60" height="60" style="vertical-align: middle;" />
Sanchalan — Privacy Policy</h2>

<p><em>Effective date: 23 December 2026</em></p>

<p><strong>Publisher:</strong> Sukashi Labs<br />
<strong>Contact for privacy questions:</strong> <a href="mailto:sukashi.labs+support@gmail.com">sukashi.labs+support@gmail.com</a></p>

<p>This policy describes what data <strong>Sanchalan</strong> (Samay Sarathi) handles. It is short on purpose. There is very little to describe. Back to the <a href="{{ site.baseurl }}/sanchalan/">Sanchalan app page</a>.</p>

<hr />

<h3>What changed in this version</h3>

<p>Sanchalan now offers an <strong>optional Google Sheets sync</strong>. If you choose to connect your Google account, session logs are copied to a Google spreadsheet you pick, and some edits made in that spreadsheet come back into the app. If you never connect a Google account, nothing changes: the app behaves exactly as before, and none of your data leaves your device.</p>

<h3>What we collect</h3>

<p><strong>Nothing.</strong> We (the publisher) do not run any server. We do not receive, store, see or share any personal information, usage data, telemetry, analytics, advertising identifiers, contacts, location, microphone audio or photos.</p>

<h3>Where your data lives</h3>

<p>Everything you create in Sanchalan stays <strong>on your device</strong>, in the app’s local database. That includes activities, games, personal items, plans, schedules, sessions, logs and participant entries.</p>

<p>The only exception is the optional Google Sheets sync described below, and only if you turn it on. Even then, the copy goes to <strong>your own</strong> Google account and the spreadsheet you choose, never to us.</p>

<p>If you uninstall the app, the operating system deletes the local database. Data already synced to a Google spreadsheet stays in that spreadsheet, which you own and control.</p>

<h3>Optional Google Sheets sync</h3>

<h4>What it does</h4>

<p>When you connect a Google account in Settings and link a spreadsheet, Sanchalan writes your session logs into it, with one tab per plan and one row per session. A row contains:</p>

<ul>
  <li>the date, start and end time, and duration,</li>
  <li>participant <strong>counts</strong> per category, and the total,</li>
  <li>your session notes,</li>
  <li>the plan’s activities, with any notes and attached games or personal items from its schedule.</li>
</ul>

<p><strong>Participant names are never synced.</strong> If you record participants by name, only the number of people per category is written to the spreadsheet.</p>

<p>Sanchalan also reads that spreadsheet back. If someone changes a participant count or the notes for a session there, the app updates its log to match. Other columns are managed by the app and are rewritten on the next sync.</p>

<h4>What Google data Sanchalan accesses, and why</h4>

<p>When you connect, Google asks you to allow:</p>

<table>
  <thead>
    <tr>
      <th>Permission</th>
      <th>Why Sanchalan needs it</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Your email address</td>
      <td>Only to show which Google account is connected.</td>
    </tr>
    <tr>
      <td>See, edit, create and delete your Google Sheets spreadsheets</td>
      <td>Only to create the spreadsheet you ask for, or open the one you link, and to read and write the session-log tabs described above. Sanchalan does not open, read or change any other spreadsheet.</td>
    </tr>
  </tbody>
</table>

<p>Sanchalan does not access Google Drive, Gmail, contacts or any other Google data.</p>

<h4>How it’s used, stored and shared</h4>

<ul>
  <li>The data goes <strong>directly between your device and Google</strong>. It never passes through any server of ours.</li>
  <li>Google’s sign-in token is stored securely on your device and is used only to make these requests.</li>
  <li>We do not sell this data, share it with anyone, use it for advertising, or use it to train AI or machine-learning models.</li>
  <li>Anyone you share the spreadsheet with in Google Drive can see what is in it. That is Google’s sharing, under your control.</li>
</ul>

<p><strong>Sanchalan’s use and transfer of information received from Google APIs adheres to the <a href="https://developers.google.com/terms/api-services-user-data-policy">Google API Services User Data Policy</a>, including the Limited Use requirements.</strong></p>

<h4>When it talks to the network</h4>

<p>Sync happens only after you connect, and only when you open the app or bring it to the foreground, after a session is saved, or when you tap <strong>Sync now</strong>. There is no background syncing.</p>

<h4>Turning it off and deleting data</h4>

<ul>
  <li>Tap <strong>Disconnect</strong> in Settings → Google Sheets sync. Sanchalan revokes its access token and stops syncing immediately.</li>
  <li>You can also remove access at any time from <a href="https://myaccount.google.com/permissions">myaccount.google.com/permissions</a>.</li>
  <li>Disconnecting does not delete the spreadsheet. It’s yours: delete it in Google Drive if you want it gone.</li>
  <li>Deleting a log in the app does not remove its row from the spreadsheet. Delete the row in the spreadsheet if you need to.</li>
</ul>

<h3>What Sanchalan sends over the network</h3>

<ol>
  <li><strong>Over-the-air (OTA) update checks</strong> against Expo Application Services (EAS) endpoints (e.g. <code>u.expo.dev</code>), at app launch. They include the app’s version, runtime version and current update bundle ID, and nothing you created in the app.</li>
  <li><strong>Only if you connected Google Sheets sync:</strong> Google sign-in and Google Sheets API requests (<code>accounts.google.com</code>, <code>oauth2.googleapis.com</code>, <code>www.googleapis.com</code>, <code>sheets.googleapis.com</code>), carrying the session-log data described above.</li>
</ol>

<p>There is no other outbound traffic. Any deviation would be a bug, and the next release would correct it.</p>

<h3>What Sanchalan does not do</h3>

<p>Sanchalan has <strong>no</strong>:</p>

<ul>
  <li>analytics, crash reporting or telemetry SDK,</li>
  <li>advertising SDK or advertising identifier usage,</li>
  <li>Sanchalan account, sign-up or user profile. Google sign-in only connects your spreadsheet; it does not create an account with us.</li>
  <li>background uploads of any kind,</li>
  <li>microphone, camera or contacts access.</li>
</ul>

<h3>Permissions Sanchalan requests</h3>

<p>Permissions are requested only when the corresponding feature is used, and only for these purposes:</p>

<table>
  <thead>
    <tr>
      <th>Permission</th>
      <th>Used only for</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Biometric authentication (Face ID / Touch ID / fingerprint)</td>
      <td>Unlocking the app, if you enable an app lock. Your biometric data never leaves your device; the operating system handles it entirely.</td>
    </tr>
    <tr>
      <td>Notifications, exact alarms and background audio</td>
      <td>Playing the transition beep during a session (including when the screen is locked), and reminding you of a scheduled session. No notification content is sent to any server.</td>
    </tr>
    <tr>
      <td>Photo library (add only)</td>
      <td>Saving a share-card image when you tap “Save image”. Existing photos are never read.</td>
    </tr>
  </tbody>
</table>

<h3>Children</h3>

<p>Sanchalan is not directed to children under 13 (or the equivalent age in your jurisdiction), and we do not market it to children.</p>

<h3>Your rights</h3>

<p>We hold no record of you or your data, so there is nothing for us to access, export, correct or delete on your behalf.</p>

<ul>
  <li><strong>Data on your device:</strong> delete it in the app, clear the app’s data in your device settings, or uninstall the app.</li>
  <li><strong>Data you synced to Google Sheets:</strong> it’s in your own Google account, so you can manage or delete it there.</li>
</ul>

<p>If you have a question about this policy, write to the contact address above.</p>

<h3>Changes to this policy</h3>

<p>If Sanchalan’s data handling changes, we will update this policy with a new effective date, describe exactly what changed, and ship the change in a new app version reviewed by the App Store and Google Play.</p>

<hr />

<p><em>For support inquiries, contact us at <a href="mailto:sukashi.labs+support@gmail.com">sukashi.labs+support@gmail.com</a>.</em></p>
