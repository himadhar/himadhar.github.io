---
layout: page
title: Sanchalan — Samay Sarathi
permalink: /sanchalan/
---

<h2 style="display: flex; gap: 16px; align-items: center; margin-bottom: 1em;">
  <img src="{{ site.baseurl }}/assets/apps/sanchalan/splash-icon.png" alt="Sanchalan logo" width="60" height="60" style="vertical-align: middle;" />
Sanchalan — Samay Sarathi</h2>

<p><strong>Sanchalan</strong> (Samay Sarathi) is a mobile app for running structured, timed session plans on iPhone and Android. It works offline and keeps your data on your device, with an optional Google Sheets sync for teams that want a shared log.</p>

<p><strong>Support:</strong> For questions, feedback, or assistance, contact us at <a href="mailto:sukashi.labs+support@gmail.com">sukashi.labs+support@gmail.com</a>.</p>

<p><strong>Privacy Policy:</strong> <a href="{{ site.baseurl }}/sanchalan/privacy/">Read the Sanchalan privacy policy</a>.</p>

<hr />

<h2>What the app does</h2>

<p>Sanchalan runs session plans end-to-end on your phone: <strong>plan → schedule → run → log → share</strong>. One workflow supports personal routines and facilitated group programs.</p>

<table>
  <thead>
    <tr>
      <th>Pillar</th>
      <th>In practice</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Offline-first</strong></td>
      <td>Every core action works without a network. No Sanchalan account, no sign-up.</td>
    </tr>
    <tr>
      <td><strong>Privacy-first</strong></td>
      <td>No analytics, telemetry, or crash reporting. Participant names never leave the device or appear on shared cards.</td>
    </tr>
    <tr>
      <td><strong>Optional sync</strong></td>
      <td>Connect a Google account to copy session logs to a Google spreadsheet you choose. Off by default.</td>
    </tr>
    <tr>
      <td><strong>Phone-only</strong></td>
      <td>iOS and Android, portrait orientation — no tablet or web build.</td>
    </tr>
    <tr>
      <td><strong>Background-safe</strong></td>
      <td>Session timing and audio cues continue when the phone is locked or the app is in the background.</td>
    </tr>
  </tbody>
</table>

<h3>Library</h3>

<ul>
  <li><strong>Activities:</strong> create activities with a name and default duration. Four starter activities (Warm-up, Story time, Break, Quiet time) let you run a session immediately.</li>
  <li><strong>Games:</strong> a built-in collection of games grouped by category, each with a description and optional meaning and aim. Add, edit, and reorder your own games and categories.</li>
  <li><strong>Personal:</strong> your own items, such as yoga or meditation, to attach to scheduled sessions.</li>
  <li>Activities are copied into plan steps when you build a plan — editing an activity later does not change plans that already used it.</li>
</ul>

<h3>Plans</h3>

<ul>
  <li>Build a plan by ordering activities or ad-hoc steps; each step has a name and duration; total time is the sum of steps.</li>
  <li>Saved plans are <strong>immutable</strong> — to change a plan, duplicate it and save the duplicate.</li>
  <li>Archive plans to hide them without deleting; plans referenced by session logs cannot be hard-deleted.</li>
</ul>

<h3>Scheduling</h3>

<ul>
  <li>Schedule any plan for a specific date and time, as often as you like.</li>
  <li>Add notes to each activity in a schedule (for example, “Yoga with John”) and attach games or personal items.</li>
  <li>Upcoming schedules appear on the Plans tab; reminders arrive 30 minutes and 1 minute before the start.</li>
  <li>A session started from a schedule shows each activity’s notes and attached items while it runs.</li>
</ul>

<h3>Sessions (runner)</h3>

<ul>
  <li>Start any plan to run a full-screen session with a live countdown and next-step preview.</li>
  <li>A short audio cue plays at every step transition, including the end; cues use local notifications with bundled audio so they work when the device is locked.</li>
  <li>Timing is drift-resistant (derived from elapsed wall-clock time). There is no Pause/Resume — use Break steps in the plan instead.</li>
  <li><strong>Skip</strong> advances the current step; <strong>End</strong> stops early. Every completed session creates a log automatically.</li>
</ul>

<h3>Logs &amp; participants</h3>

<ul>
  <li>Each finished session produces a log with an immutable link to the plan and start/end times.</li>
  <li>You can later edit enrichment fields (participant counts or names, minutes-of-meeting notes, custom metadata). Plan reference and timestamps stay fixed.</li>
  <li><strong>Participants:</strong> optional count mode (by category) or name mode (names stay on-device and are never exported or synced).</li>
</ul>

<h3>Google Sheets sync (optional)</h3>

<ul>
  <li>In Settings → Google Sheets sync, connect your Google account and create a spreadsheet or link one that was shared with you.</li>
  <li>Each plan gets its own tab, with one row per session: date, times, duration, participant counts, notes, and activities.</li>
  <li>Edits to participant counts or notes made in the spreadsheet come back into the app on the next sync.</li>
  <li>Sync runs when you open the app, after a session ends, or when you tap <strong>Sync now</strong>. Data goes directly between your phone and Google — never through our servers.</li>
  <li><strong>Only participant counts are synced; names never leave your device.</strong> Disconnect at any time to revoke access.</li>
</ul>

<h3>Share as image</h3>

<ul>
  <li>Generate a minimalist share card from any log via the system share sheet.</li>
  <li>Count-mode logs show category breakdowns; name-mode logs show only <strong>total count</strong> — names never appear on the card.</li>
  <li>Rendering is on-device; nothing is uploaded for sharing.</li>
</ul>

<h3>Security (optional)</h3>

<ul>
  <li>Optional app lock: Face ID, fingerprint, custom PIN, or skip — configurable under Settings.</li>
  <li>Authentication gates app entry only; it does not replace OS protections for stored data.</li>
</ul>

<h3>Platforms</h3>

<ul>
  <li><strong>iOS</strong> (recent major versions) and <strong>Android</strong> (API 30+).</li>
  <li>JavaScript-only fixes may ship via EAS Update; native changes require a new store build.</li>
</ul>

<hr />

<p><em>For support inquiries, contact us at <a href="mailto:sukashi.labs+support@gmail.com">sukashi.labs+support@gmail.com</a>. See also the <a href="{{ site.baseurl }}/sanchalan/privacy/">privacy policy</a>.</em></p>
