# Sentry Setup Guide

Short setup checklist for adding **Sentry error reporting** and **User Feedback** to Epic Market & Grill (static single-page site in `index.html`, no build step).

---

## 1. Create the Account & Project
1. Sign up at [sentry.io](https://sentry.io) (Free / Developer plan is enough to start).
2. Create an Organization (e.g. `brragency`).
3. Create a Project:
   - **Platform:** **Browser JavaScript** (HTML / Vanilla JS).
   - **Project name:** `epicgrilldemo`.
   - **Alert rule:** Default (email on new issues).
4. Copy your **DSN** and **SDK `<script>` loader snippet** from:
   `Settings → Projects → epicgrilldemo → Client Keys (DSN)`.

---

## 2. Install in `index.html` (No Build Step)
Paste the Sentry **Loader Script** inside `<head>` in `index.html` **before** your inline app script:

```html
<script
  src="https://js.sentry-cdn.com/<YOUR_PUBLIC_KEY>.min.js"
  crossorigin="anonymous"
></script>
<script>
  window.sentryOnLoad = function () {
    Sentry.init({
      environment: location.hostname === 'localhost' || location.protocol === 'file:'
        ? 'development'
        : 'production',
      tracesSampleRate: 0.1,
    });
  };
</script>
```

> **Security note:** The Sentry DSN / public key is safe in client-side HTML. Never put Sentry **Auth Tokens** or secret keys in `index.html` or git.

---

## 3. Enable User Feedback Widget (Feedback Loops)
In Sentry Dashboard:
1. Go to **User Feedback → Settings** for `epicgrilldemo`.
2. Turn on the **Feedback Widget** (or add `Sentry.feedbackIntegration()` in `Sentry.init` if using the full bundle).
3. Configure button text / accent color to match the site, and verify submissions appear under **User Feedback** in Sentry.

---

## 4. Verify It Works
1. Open `index.html` on your deployed preview or local server.
2. Open DevTools Console and run:
   ```js
   Sentry.captureMessage("Sentry test — epicgrilldemo");
   ```
   (Or trigger a test error: `setTimeout(() => { throw new Error("Sentry test error"); });`)
3. Confirm the event appears in **Sentry → Issues** within ~1 minute.
4. Submit one test message through the **User Feedback** widget and confirm it arrives.
5. Delete/resolve the test event in Sentry.

---

## 5. Recommended Next Integration (Optional)
- **GitHub Integration:** In Sentry, go to `Settings → Integrations → GitHub` and connect `brragency/epicgrilldemo` so Sentry errors can link directly to GitHub Issues.
- **Slack / Email Alerts:** Set alerts for **production** errors only so local dev tests don't create noise.

---

## Checklist
- [ ] Sentry account & `epicgrilldemo` Browser JS project created
- [ ] DSN / Loader snippet added to `<head>` in `index.html`
- [ ] User Feedback widget enabled
- [ ] Test error and test feedback submission verified in Sentry dashboard
- [ ] Test events resolved/deleted
- [ ] *(Optional)* GitHub integration connected to `brragency/epicgrilldemo`
