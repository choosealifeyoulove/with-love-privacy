<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Privacy Policy — With Love</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --linen: #F5F0EA;
            --linen-soft: #FAF7F3;
            --rose: #C97B8A;
            --rose-light: rgba(201, 123, 138, 0.12);
            --charcoal: #2C2A28;
            --ink-dark: #2C2A28;
            --ink-muted: #8A8380;
            --ink-light: #B8B3AE;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'DM Sans', sans-serif;
            background-color: var(--linen);
            color: var(--ink-dark);
            line-height: 1.7;
            font-weight: 300;
            -webkit-font-smoothing: antialiased;
        }

        .page-container {
            max-width: 680px;
            margin: 0 auto;
            padding: 60px 32px 100px;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 56px;
            padding-bottom: 40px;
            border-bottom: 1px solid rgba(201, 123, 138, 0.2);
        }

        .header-eyebrow {
            font-family: 'DM Sans', sans-serif;
            font-size: 11px;
            font-weight: 500;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: var(--rose);
            margin-bottom: 16px;
        }

        .header h1 {
            font-family: 'Cormorant Garamond', serif;
            font-size: 42px;
            font-weight: 300;
            font-style: italic;
            color: var(--charcoal);
            margin-bottom: 12px;
            letter-spacing: -0.5px;
        }

        .header-subtitle {
            font-size: 15px;
            color: var(--ink-muted);
            font-weight: 300;
        }

        .header-date {
            font-size: 12px;
            color: var(--ink-light);
            margin-top: 8px;
            letter-spacing: 0.5px;
        }

        /* Promise card */
        .promise-card {
            background: var(--linen-soft);
            border-radius: 16px;
            padding: 32px;
            margin-bottom: 48px;
            border: 1px solid rgba(201, 123, 138, 0.15);
        }

        .promise-card h2 {
            font-family: 'Cormorant Garamond', serif;
            font-size: 24px;
            font-weight: 400;
            font-style: italic;
            color: var(--charcoal);
            margin-bottom: 16px;
        }

        .promise-card p {
            font-size: 15px;
            color: var(--ink-dark);
            margin-bottom: 12px;
        }

        .promise-card p:last-child {
            margin-bottom: 0;
        }

        .promise-list {
            list-style: none;
            padding: 0;
            margin: 16px 0;
        }

        .promise-list li {
            font-size: 15px;
            color: var(--ink-dark);
            padding: 8px 0;
            padding-left: 28px;
            position: relative;
        }

        .promise-list li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--rose);
            font-weight: 500;
        }

        /* Sections */
        .section {
            margin-bottom: 40px;
        }

        .section h2 {
            font-family: 'Cormorant Garamond', serif;
            font-size: 26px;
            font-weight: 400;
            font-style: italic;
            color: var(--charcoal);
            margin-bottom: 16px;
        }

        .section h3 {
            font-family: 'DM Sans', sans-serif;
            font-size: 11px;
            font-weight: 500;
            letter-spacing: 2.5px;
            text-transform: uppercase;
            color: var(--rose);
            margin-bottom: 12px;
            margin-top: 28px;
        }

        .section p {
            font-size: 15px;
            color: var(--ink-dark);
            margin-bottom: 14px;
            font-weight: 300;
        }

        .section strong {
            font-weight: 500;
            color: var(--charcoal);
        }

        /* iCloud section highlight */
        .icloud-card {
            background: var(--linen-soft);
            border-radius: 12px;
            padding: 24px;
            margin: 20px 0;
            border-left: 3px solid var(--rose);
        }

        .icloud-card p {
            margin-bottom: 10px;
        }

        .icloud-card p:last-child {
            margin-bottom: 0;
        }

        /* Divider */
        .divider {
            height: 1px;
            background: rgba(201, 123, 138, 0.2);
            margin: 48px 0;
        }

        /* Footer */
        .footer {
            text-align: center;
            padding-top: 40px;
            border-top: 1px solid rgba(201, 123, 138, 0.2);
        }

        .footer-brand {
            font-family: 'Cormorant Garamond', serif;
            font-size: 20px;
            font-style: italic;
            color: var(--charcoal);
            margin-bottom: 6px;
        }

        .footer-tagline {
            font-size: 13px;
            color: var(--ink-muted);
            font-weight: 300;
            letter-spacing: 0.3px;
        }

        .footer-rose {
            font-size: 24px;
            margin-top: 20px;
            opacity: 0.6;
        }

        /* Responsive */
        @media (max-width: 600px) {
            .page-container {
                padding: 40px 20px 80px;
            }

            .header h1 {
                font-size: 34px;
            }

            .section h2 {
                font-size: 22px;
            }

            .promise-card {
                padding: 24px;
            }
        }
    </style>
</head>
<body>
    <div class="page-container">

        <!-- Header -->
        <div class="header">
            <div class="header-eyebrow">With Love</div>
            <h1>Privacy Policy</h1>
            <div class="header-subtitle">Your data is yours. Always.</div>
            <div class="header-date">Last updated: 6 March 2026</div>
        </div>

        <!-- Promise -->
        <div class="promise-card">
            <h2>Our Promise</h2>
            <p>With Love was built on a simple belief: your family's information belongs to you and no one else. Every design decision reflects this.</p>
            <ul class="promise-list">
                <li>We have no servers. We cannot see your data.</li>
                <li>We collect nothing. No analytics, no tracking, no ads.</li>
                <li>Your data lives on your device and in your private iCloud account.</li>
                <li>Even Apple cannot read your iCloud data — it is end-to-end encrypted.</li>
                <li>We will never sell, share, or monetise your information.</li>
            </ul>
        </div>

        <!-- What We Collect -->
        <div class="section">
            <h2>What We Collect</h2>
            <p><strong>Nothing.</strong></p>
            <p>With Love does not collect any personal data. We do not use analytics services, crash reporting tools, advertising frameworks, or any third-party SDKs that gather information about you.</p>
            <p>Everything you create in the app — your routines, records, calendar events, tasks, documents, and photos — stays entirely within your control.</p>
        </div>

        <!-- Where Your Data Lives -->
        <div class="section">
            <h2>Where Your Data Lives</h2>

            <h3>On Your Device</h3>
            <p>All data is stored locally on your iPhone or iPad using Apple's CoreData framework with <strong>FileProtection.complete</strong> encryption. This means your data is fully encrypted whenever your device is locked. No one can access it without your PIN or biometric authentication.</p>

            <h3>In Your Private iCloud</h3>
            <div class="icloud-card">
                <p>With Love uses Apple's <strong>CloudKit</strong> to securely back up your data to your personal iCloud account. This provides:</p>
                <p><strong>Automatic backup</strong> — your records are safely stored in case your device is lost, stolen, or replaced.</p>
                <p><strong>Device sync</strong> — access your data across your own iPhone and iPad.</p>
                <p><strong>Restore on reinstall</strong> — if you delete and reinstall the app, your data comes back.</p>
                <p>This backup is stored in Apple's <strong>end-to-end encrypted private database</strong>. We have no servers, no access, and no ability to read your data. Apple cannot read it either. It is your data, in your iCloud, protected by your Apple ID.</p>
            </div>
            <p>iCloud sync requires an active iCloud account with available storage. If you are not signed in to iCloud, your data remains on your device only.</p>
        </div>

        <!-- Security -->
        <div class="section">
            <h2>How We Protect Your Data</h2>
            <p>Security is built into every layer of With Love:</p>
            <p><strong>PIN protection</strong> — your PIN is hashed using PBKDF2 with a unique salt and 100,000 iterations, then stored in the iOS Keychain. We never store your PIN in plain text. Your PIN never leaves your device and never syncs to iCloud.</p>
            <p><strong>Biometric authentication</strong> — Face ID and Touch ID are supported through Apple's LocalAuthentication framework.</p>
            <p><strong>Encryption at rest</strong> — all local data is encrypted with FileProtection.complete. Data is inaccessible when your device is locked.</p>
            <p><strong>Safe Mode</strong> — a built-in privacy feature that allows you to hide sensitive content from view, protected by a separate PIN.</p>
            <p><strong>Auto-lock</strong> — the app locks automatically when it moves to the background.</p>
        </div>

        <!-- Third Parties -->
        <div class="section">
            <h2>Third-Party Services</h2>
            <p>With Love does not use any third-party analytics, advertising, or tracking services. The only external services used are:</p>
            <p><strong>Apple iCloud (CloudKit)</strong> — for encrypted backup and sync to your own private iCloud account. Governed by <a href="https://www.apple.com/legal/privacy/" style="color: var(--rose); text-decoration: none;">Apple's Privacy Policy</a>.</p>
            <p><strong>Open Food Facts</strong> — if you use the barcode scanner feature, product information is retrieved from the Open Food Facts database. No personal data is sent. Governed by <a href="https://world.openfoodfacts.org/terms-of-use" style="color: var(--rose); text-decoration: none;">Open Food Facts Terms</a>.</p>
        </div>

        <!-- Your Rights -->
        <div class="section">
            <h2>Your Rights</h2>
            <p>Since we collect no data, there is nothing for us to delete, export, or share. You have complete control:</p>
            <p><strong>Delete your data</strong> — remove any record, document, or profile at any time within the app. Deleting the app removes all local data. To remove iCloud data, manage your iCloud storage through your device settings.</p>
            <p><strong>Export your data</strong> — the app includes a built-in summary and sharing feature so you can export your records whenever you choose.</p>
        </div>

        <!-- PIN Recovery -->
        <div class="section">
            <h2>PIN Recovery</h2>
            <p>Your PIN is stored securely in the iOS Keychain on your device only. It is never synced to iCloud. If you forget your PIN, you can delete and reinstall the app — your data will restore from iCloud, and you will be asked to create a new PIN.</p>
        </div>

        <!-- Changes -->
        <div class="section">
            <h2>Changes to This Policy</h2>
            <p>If we make changes to this privacy policy, we will update this page with the new date. Our commitment to collecting no data and respecting your privacy will not change.</p>
        </div>

        <!-- Contact -->
        <div class="section">
            <h2>Contact</h2>
            <p>If you have questions about this privacy policy or how With Love handles your data, please contact:</p>
            <p><strong>Nina Barker</strong><br>
            choosealifeyoulove@icloud.com</p>
        </div>

        <div class="divider"></div>

        <!-- Footer -->
        <div class="footer">
            <div class="footer-brand">With Love</div>
            <div class="footer-tagline">Choose A Life You Love</div>
            <div class="footer-tagline" style="margin-top: 4px;">© 2026 Nina Barker. All rights reserved.</div>
            <div class="footer-rose">❤️</div>
        </div>

    </div>
</body>
</html>
