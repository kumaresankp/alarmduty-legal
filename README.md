# AlarmDuty — official website

Static, responsive GitHub Pages website. No JavaScript, CDN fonts or analytics. Includes landing page, privacy policy, terms, data deletion and support.

## Publish

1. Review the release checklist below. Copy all files and the `assets/` directory to the root of the intended GitHub repository (do not delete unrelated existing files). Commit and push to `main`.
2. In repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, then Save.
3. Open the URL GitHub Pages displays. For a project site it usually looks like `https://kumaresankp.github.io/<repository-name>/`. The actual repository name and any custom domain have not been confirmed.
4. Use the public `privacy-policy.html` URL in Play Console and in the app (or provide the policy text in the app). Set support email to `kumaresakp21@gmail.com`. The optional `delete-account.html` page explains local deletion; the current app has no account creation.
5. Once published on Google Play, replace the availability message on `index.html` with the actual store link; configure the app's public privacy policy URL.

## Release checklist — developer must confirm before publishing

- Verify release merged manifest, dependencies and network behavior: no developer-operated data collection, tracking, ads or accounts; no camera/microphone/location permissions for current missions. Check actual permissions, mission history and data storage against the policy.
- Inspect `android:allowBackup`, backup rules and data extraction rules; the policy deliberately allows for system-managed backup/transfer. Update if necessary.
- Confirm the support email is spelled `kumaresakp21@gmail.com` and is monitored. The policy proposes retention of support email for up to 90 days after resolution, subject to stated exceptions. Adopt that practice or edit the retention clause to reflect actual handling before publication.
- Verify deletion steps and actual alarm cancellation when clearing data/uninstalling; verify optional device metadata in bug-report drafts.
- Confirm intended audience and Play Console developer identity. Review applicable legal requirements and store policy; this is a draft, not legal advice or a compliance guarantee.
- Update policy date if publication is later, verify the public URL and all navigation, and ensure the Play Data safety form matches the release build. Account creation and physical/camera missions, if added later, require a fresh review.
- Official Google Play requirements: https://support.google.com/googleplay/android-developer/answer/10144311 and https://support.google.com/googleplay/android-developer/answer/13327111

## Pages

- `index.html` — app overview, screenshots and support links
- `privacy-policy.html` — privacy and data practices
- `terms-of-use.html` — terms and alarm reliability limitations
- `delete-account.html` — local data deletion and support requests
- `contact.html` — email and official social links
- `style.css` — shared styles
- `assets/` — locally hosted logo and screenshots
