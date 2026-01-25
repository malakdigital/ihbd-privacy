<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>IHBD Summit – Privacy Policy</title>
  <meta name="description" content="Privacy Policy for the IHBD Summit mobile application." />
  <style>
    :root { color-scheme: light; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      line-height: 1.6;
      margin: 0;
      background: #fff;
      color: #111;
    }
    .wrap {
      max-width: 900px;
      margin: 0 auto;
      padding: 32px 18px;
    }
    h1 { font-size: 28px; margin: 0 0 12px; }
    h2 { font-size: 20px; margin: 28px 0 10px; }
    h3 { font-size: 16px; margin: 18px 0 8px; }
    p { margin: 10px 0; }
    ul, ol { margin: 8px 0 8px 20px; }
    .card {
      border: 1px solid #e6e6e6;
      border-radius: 14px;
      padding: 16px;
      background: #fafafa;
      margin: 16px 0;
    }
    .muted { color: #555; font-size: 14px; }
    a { color: #0b57d0; text-decoration: none; }
    a:hover { text-decoration: underline; }
    footer {
      margin-top: 32px;
      font-size: 13px;
      color: #666;
      border-top: 1px solid #eee;
      padding-top: 12px;
    }
  </style>
</head>

<body>
  <main class="wrap">
    <h1>Privacy Policy – IHBD Summit</h1>

    <p>
      IHBD Summit (“we”, “our”, or “us”) operates the IHBD Summit mobile application.
      This Privacy Policy explains how we collect, use, and protect your information
      when you use the app.
    </p>

    <h2>Information We Collect</h2>
    <ul>
      <li>Email address (for account creation and authentication)</li>
      <li>Basic profile information provided by the user</li>
      <li>Device and usage information for analytics</li>
      <li>Crash and diagnostic data to improve app stability</li>
    </ul>

    <h2>How We Use Information</h2>
    <ul>
      <li>To provide and maintain app functionality</li>
      <li>To authenticate users</li>
      <li>To improve performance and user experience</li>
      <li>To detect and fix technical issues</li>
    </ul>

    <h2>Data Security</h2>
    <p>
      All data is transmitted securely using industry-standard encryption (HTTPS/TLS).
      We take reasonable measures to protect user information from unauthorized access.
    </p>

    <h2>Third-Party Services</h2>
    <p>
      The app uses trusted third-party services such as Firebase Authentication,
      Firebase Analytics, and Firebase Crashlytics. These services process data
      on our behalf and are not permitted to use it for their own purposes.
    </p>

    <h2>User Rights</h2>
    <p>
      Users have the right to access, update, or delete their account and associated data
      at any time, as described below.
    </p>

    <!-- ========================= -->
    <!-- Account Deletion Section -->
    <!-- ========================= -->
    <h2 id="account-and-data-deletion">Account and Data Deletion</h2>

    <p>
      IHBD Summit allows users to delete their account and associated personal data
      directly from within the app.
    </p>

    <div class="card">
      <h3>How to delete your account</h3>
      <ol>
        <li>Open the <strong>IHBD Summit</strong> app.</li>
        <li>Go to <strong>Profile</strong>.</li>
        <li>Select <strong>Delete Account</strong>.</li>
        <li>Enter your <strong>password</strong> to confirm.</li>
        <li>Confirm the deletion request.</li>
      </ol>

      <p class="muted">
        If you are unable to access the app and need assistance, please contact us at
        <a href="mailto:support@malakdigital.com">support@malakdigital.com</a>.
      </p>
    </div>

    <h3>What data will be deleted</h3>
    <ul>
      <li>User account</li>
      <li>Email address</li>
      <li>Profile information</li>
      <li>Any data associated with the user account</li>
    </ul>

    <h3>Data retention</h3>
    <p>
      Some anonymized analytics or crash logs may be retained for up to <strong>90 days</strong>
      for security, legal, or operational purposes. These records cannot be used to
      identify the user.
    </p>

    <h2>Contact</h2>
    <p>
      If you have any questions about this Privacy Policy or your data,
      contact us at: <a href="mailto:support@malakdigital.com">support@malakdigital.com</a>
    </p>

    <footer>
      Last updated: <span id="lastUpdated"></span>
    </footer>
  </main>

  <script>
    const d = new Date();
    document.getElementById("lastUpdated").textContent =
      d.toLocaleDateString("en-GB", { year: "numeric", month: "long", day: "2-digit" });
  </script>
</body>
</html>
