<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy · With Love</title>
  <link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Inter:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --charcoal-deep: #1E1C1A;
      --charcoal: #2C2A28;
      --rose: #C97B8A;
      --linen: #F5F0EA;
      --linen-soft: #FAF7F3;
      --ink-light: #F0EDE8;
      --ink-muted: #8A8380;
      --ink-dark: #2C2A28;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--linen);
      color: var(--ink-dark);
      font-family: 'Inter', sans-serif;
      font-weight: 400;
      line-height: 1.7;
    }

    /* HERO HEADER */
    .hero {
      background-color: var(--charcoal-deep);
      padding: 80px 40px 60px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: var(--rose);
    }

    .hero-eyebrow {
      font-family: 'Inter', sans-serif;
      font-size: 11px;
      font-weight: 500;
      letter-spacing: 2px;
      color: var(--ink-muted);
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-family: 'EB Garamond', Georgia, serif;
      font-size: clamp(36px, 6vw, 56px);
      font-weight: 500;
      color: var(--ink-light);
      line-height: 1.15;
      margin-bottom: 8px;
    }

    .hero h1 em {
      font-style: italic;
      color: var(--rose);
    }

    .hero-subtitle {
      font-family: 'EB Garamond', Georgia, serif;
      font-style: italic;
      font-size: 18px;
      color: var(--ink-muted);
      margin-top: 16px;
    }

    .hero-divider {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 28px auto 0;
    }

    .hero-divider::before,
    .hero-divider::after {
      content: '';
      display: block;
      width: 60px;
      height: 1px;
      background: rgba(201, 123, 138, 0.3);
    }

    .hero-divider-dot {
      width: 5px;
      height: 5px;
      background: var(--rose);
      transform: rotate(45deg);
    }

    /* PROMISE STRIP */
    .promise-strip {
      background-color: var(--charcoal);
      padding: 28px 40px;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 32px;
    }

    .promise-item {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 500;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: var(--ink-muted);
    }

    .promise-item span {
      color: var(--rose);
      font-size: 14px;
    }

    /* MAIN CONTENT */
    .container {
      max-width: 720px;
      margin: 0 auto;
      padding: 64px 32px 80px;
    }

    /* SECTION */
    .section {
      margin-bottom: 56px;
    }

    .section-label {
      font-family: 'Inter', sans-serif;
      font-size: 10px;
      font-weight: 600;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      color: var(--rose);
      margin-bottom: 12px;
    }

    .section h2 {
      font-family: 'EB Garamond', Georgia, serif;
      font-size: 26px;
      font-weight: 500;
      color: var(--charcoal);
      margin-bottom: 20px;
      line-height: 1.3;
    }

    .section p {
      font-size: 15px;
      color: #4A4846;
      line-height: 1.8;
      margin-bottom: 14px;
    }

    .section p:last-child {
      margin-bottom: 0;
    }

    /* CARD */
    .card {
      background: var(--linen-soft);
      border: 1px solid rgba(44, 42, 40, 0.08);
      border-radius: 16px;
      padding: 28px 32px;
      margin-bottom: 16px;
    }

    .card-title {
      font-family: 'EB Garamond', Georgia, serif;
      font-size: 17px;
      font-weight: 600;
      color: var(--charcoal);
      margin-bottom: 8px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .card-title .dot {
      width: 6px;
      height: 6px;
      background: var(--rose);
      border-radius: 50%;
      flex-shrink: 0;
    }

    .card p {
      font-size: 14px;
      color: var(--ink-muted);
      line-height: 1.7;
    }

    /* HIGHLIGHT BOX */
    .highlight {
      background: var(--charcoal-deep);
      border-radius: 16px;
      padding: 32px;
      margin: 32px 0;
      text-align: center;
    }

    .highlight p {
      font-family: 'EB Garamond', Georgia, serif;
      font-style: italic;
      font-size: 20px;
      color: var(--ink-light);
      line-height: 1.6;
      margin: 0;
    }

    .highlight p em {
      color: var(--rose);
      font-style: normal;
    }

    /* LIST */
    .policy-list {
      list-style: none;
      margin: 16px 0;
    }

    .policy-list li {
      font-size: 15px;
      color: #4A4846;
      line-height: 1.7;
      padding: 8px 0 8px 24px;
      position: relative;
      border-bottom: 1px solid rgba(44, 42, 40, 0.06);
    }

    .policy-list li:last-child {
      border-bottom: none;
    }

    .policy-list li::before {
      content: '✓';
      position: absolute;
      left: 0;
      color: var(--rose);
      font-size: 13px;
      font-weight: 600;
      top: 9px;
    }

    .policy-list.no-collect li::before {
      content: '✗';
      color: var(--ink-muted);
    }

    /* DIVIDER */
    .section-divider {
      display: flex;
      align-items: center;
      gap: 16px;
      margin: 48px 0;
    }

    .section-divider::before,
    .section-divider::after {
      content: '';
      flex: 1;
      height: 1px;
      background: rgba(44, 42, 40, 0.1);
    }

    .section-divider-inner {
      width: 6px;
      height: 6px;
      background: var(--rose);
      transform: rotate(45deg);
      opacity: 0.5;
    }

    /* SUMMARY TABLE */
    .summary-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    .summary-table tr {
      border-bottom: 1px solid rgba(44, 42, 40, 0.08);
    }

    .summary-table tr:last-child {
      border-bottom: none;
    }

    .summary-table td {
      padding: 14px 16px;
      font-size: 14px;
      vertical-align: top;
    }

    .summary-table td:first-child {
      font-weight: 500;
      color: var(--charcoal);
      width: 40%;
      font-family: 'EB Garamond', Georgia, serif;
      font-size: 16px;
    }

    .summary-table td:last-child {
      color: var(--ink-muted);
    }

    /* FOOTER */
    footer {
      background: var(--charcoal-deep);
      padding: 48px 40px;
      text-align: center;
    }

    .footer-heart {
      font-size: 24px;
      margin-bottom: 16px;
      display: block;
    }

    footer p {
      font-family: 'EB Garamond', Georgia, serif;
      font-style: italic;
      font-size: 16px;
      color: var(--ink-muted);
      margin-bottom: 8px;
    }

    footer a {
      color: var(--rose);
      text-decoration: none;
      font-size: 14px;
      font-family: 'Inter', sans-serif;
    }

    footer a:hover {
      text-decoration: underline;
    }

    .footer-copy {
      font-family: 'Inter', sans-serif !important;
      font-style: normal !important;
      font-size: 12px !important;
      color: rgba(138, 131, 128, 0.5) !important;
      margin-top: 24px !important;
      letter-spacing: 0.5px;
    }

    @media (max-width: 600px) {
      .hero { padding: 60px 24px 48px; }
      .promise-strip { padding: 20px 24px; gap: 20px; }
      .container { padding: 48px 20px 64px; }
      .card { padding: 20px; }
      .highlight { padding: 24px 20px; }
    }
  </style>
</head>
<body>

  <!-- HERO -->
  <header class="hero">
    <p class="hero-eyebrow">With Love · Choose A Life You Love</p>
    <h1>Your privacy is<br><em>the product.</em></h1>
    <p class="hero-subtitle">Not a feature. Not a promise. The whole point.</p>
    <div class="hero-divider"><div class="hero-divider-dot"></div></div>
  </header>

  <!-- PROMISE STRIP -->
  <div class="promise-strip">
    <div class="promise-item"><span>✗</span> No Data Collected</div>
    <div class="promise-item"><span>✗</span> No Cloud Servers</div>
    <div class="promise-item"><span>✗</span> No Analytics</div>
    <div class="promise-item"><span>✗</span> No Ads. Ever.</div>
    <div class="promise-item"><span>✗</span> No Third Parties</div>
  </div>

  <!-- CONTENT -->
  <main class="container">

    <!-- LAST UPDATED -->
    <div class="section">
      <p style="font-size:13px; color: var(--ink-muted); margin-bottom: 0;">Last updated: March 2026 &nbsp;·&nbsp; Applies to: With Love iOS app</p>
    </div>

    <!-- THE SHORT VERSION -->
    <div class="highlight">
      <p>Everything you put into With Love<br>stays on <em>your device.</em><br>We cannot see it. We do not want to.</p>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- WHAT WE COLLECT -->
    <div class="section">
      <p class="section-label">Data Collection</p>
      <h2>What we collect</h2>
      <p>With Love collects nothing from you. No account is created. No information is sent to us or anyone else. Everything you enter — your name, your routines, your records, your calendar, your tasks, your documents — lives only on your device.</p>

      <div class="card">
        <div class="card-title"><div class="dot"></div> Your name</div>
        <p>Entered during onboarding. Stored only on your device. Used only to greet you inside the app. Never transmitted anywhere.</p>
      </div>

      <div class="card">
        <div class="card-title"><div class="dot"></div> Your content</div>
        <p>All routines, steps, tasks, calendar events, archive records, documents, and projects are stored locally in encrypted CoreData on your device only.</p>
      </div>

      <div class="card">
        <div class="card-title"><div class="dot"></div> Your photos</div>
        <p>Photos you add to routines, steps, tasks, or archive records are stored on your device only. They never leave it.</p>
      </div>

      <div class="card">
        <div class="card-title"><div class="dot"></div> Your PIN</div>
        <p>Your PIN is hashed using PBKDF2 with a unique salt (100,000 iterations) and stored in iOS Keychain on your device only. We never see it, store it, or transmit it.</p>
      </div>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- SECURITY -->
    <div class="section">
      <p class="section-label">Security</p>
      <h2>How your data is protected</h2>
      <p>With Love uses Apple's highest level of on-device encryption. Your data is encrypted whenever your device is locked.</p>

      <ul class="policy-list">
        <li>All data encrypted with iOS FileProtection.complete — data is inaccessible when device is locked</li>
        <li>PIN hashed with PBKDF2 + unique salt, stored in iOS Keychain with ThisDeviceOnly flag — never syncs to iCloud</li>
        <li>Face ID and Touch ID supported for convenient secure access</li>
        <li>Auto-lock after inactivity (configurable in Settings)</li>
        <li>Lockout after 5 failed PIN attempts</li>
        <li>Safe Mode to hide sensitive content if someone picks up your device</li>
      </ul>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- THIRD PARTY -->
    <div class="section">
      <p class="section-label">Third-Party Services</p>
      <h2>The only external connection</h2>
      <p>With Love operates entirely offline with one single exception: the barcode scanner feature.</p>

      <div class="card">
        <div class="card-title"><div class="dot"></div> Open Food Facts (barcode scanning only)</div>
        <p>When you scan a food barcode in a step, the app sends the barcode number to the Open Food Facts public API to retrieve nutritional information. This is the only data that ever leaves your device, and only when you actively use the barcode scanner. Open Food Facts is a non-profit, open-source food database. No personal information is transmitted — only the barcode number. Open Food Facts privacy policy: <a href="https://world.openfoodfacts.org/privacy" target="_blank" style="color: var(--rose);">world.openfoodfacts.org/privacy</a></p>
      </div>

      <p style="margin-top: 20px;">We do not use:</p>
      <ul class="policy-list no-collect">
        <li>Analytics (Google Analytics, Firebase, Mixpanel, or any other)</li>
        <li>Advertising networks of any kind</li>
        <li>Crash reporting services</li>
        <li>Social media integrations</li>
        <li>Cloud storage or sync services</li>
        <li>Tracking or profiling of any kind</li>
      </ul>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- YOUTUBE -->
    <div class="section">
      <p class="section-label">YouTube</p>
      <h2>Video links in steps</h2>
      <p>Steps in your routines can include YouTube video links. When you watch a video, it plays through YouTube's embedded player. YouTube's own privacy policy applies during playback. With Love does not store or transmit any data related to video playback. No YouTube data is collected by us.</p>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- YOUR RIGHTS -->
    <div class="section">
      <p class="section-label">Your Rights</p>
      <h2>You are in complete control</h2>
      <p>Because all your data lives only on your device, you have complete and total control over it at all times.</p>
      <ul class="policy-list">
        <li>All your data is accessible directly within the app — it is always yours</li>
        <li>Delete the app and all data is permanently removed from your device</li>
        <li>Use the Delete Account option in Settings to wipe all data and reset the app</li>
        <li>Since we hold no data on servers, there is nothing to request from us and nothing for us to delete on our end</li>
      </ul>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- CHANGES -->
    <div class="section">
      <p class="section-label">Updates</p>
      <h2>Changes to this policy</h2>
      <p>If we update this privacy policy we will update the date at the top of this page. For significant changes we will display a notice inside the app. This policy will always be available at this URL.</p>
    </div>

    <div class="section-divider"><div class="section-divider-inner"></div></div>

    <!-- SUMMARY -->
    <div class="section">
      <p class="section-label">Summary</p>
      <h2>The whole truth, briefly</h2>
      <table class="summary-table">
        <tr>
          <td>What we collect</td>
          <td>Nothing. Your name stays on your device.</td>
        </tr>
        <tr>
          <td>What we store</td>
          <td>Everything stays on your device, encrypted.</td>
        </tr>
        <tr>
          <td>What we share</td>
          <td>Nothing. Ever. With anyone.</td>
        </tr>
        <tr>
          <td>External connections</td>
          <td>Only Open Food Facts, only when you scan a barcode.</td>
        </tr>
        <tr>
          <td>Your control</td>
          <td>Delete the app = delete everything. Complete.</td>
        </tr>
        <tr>
          <td>Who made this</td>
          <td>A woman who genuinely believes your life is your own.</td>
        </tr>
      </table>
    </div>

    <!-- CONTACT -->
    <div class="section">
      <p class="section-label">Contact</p>
      <h2>Questions?</h2>
      <p>If you have any questions about this privacy policy or how With Love handles your data, please get in touch.</p>
      <p><a href="mailto:choosealifeyoulove@icloud.com" style="color: var(--rose); font-weight: 500;">choosealifeyoulove@icloud.com</a></p>
    </div>

  </main>

  <!-- FOOTER -->
  <footer>
    <span class="footer-heart">❤️</span>
    <p>Choose A Life you Love.</p>
    <a href="mailto:choosealifeyoulove@icloud.com">choosealifeyoulove@icloud.com</a>
    <p class="footer-copy">© 2026 Nina Montgomery · With Love · Choose A Life You Love · All rights reserved</p>
  </footer>

</body>
</html>
