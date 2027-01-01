<div align="center">
  <img src="assets/nexjob.png" width="100" alt="Nexjob app icon">
  <h1>Nexjob</h1>
  <p><strong>Apply. Stay on track.</strong></p>
  <p>A mobile job application tracker and résumé editor, with optional AI assistance.</p>
  <p><strong>Android beta</strong> · React Native · Expo · TypeScript · Google Gemini</p>
  <p>
    <a href="https://nexjob.andrea-beyer.fr/en/">Official website</a> ·
    <a href="https://github.com/AndreaBeyer/nexjob-website/releases">Android beta</a> ·
    <a href="README.fr.md">🇫🇷 Français</a>
  </p>
</div>

---

## The product

A job search often means juggling saved listings, résumés, interview dates and follow-ups. Nexjob brings these steps together in a mobile application. Its core workflow works without an account or an AI subscription.

| Feature | What it offers |
| --- | --- |
| Application dashboard | Save, search and filter positions, track progress and interview dates, maintain a history of actions. |
| Job search | Browse supported job sites in the integrated browser; capture and save listings. |
| Résumé editor | Maintain a base profile, work history, education and skills; choose a classic or modern layout and edit tailored résumés. |
| Optional AI | Use a personal Gemini API key to tailor a résumé or draft a cover letter. Review and edit the result yourself. |
| Document exports | Generate PDF and PowerPoint résumés, Word cover letters, archived job posting PDFs and an Excel application report. |
| Follow-up reminders | Reminders 10 days after marking an application as sent; nothing is sent automatically. |
| Backups | Optional Google Drive app-data backups. Access is currently limited to approved beta testers. |

## Technical overview

- **Mobile:** React Native, Expo SDK 58, TypeScript, Expo Router.
- **Architecture:** reusable components and hooks, business services separated from the UI; typed models for profiles, applications and statuses.
- **Document generation:** shared A4 layout for résumé preview, PDF and PowerPoint export; editable Word cover letters; Excel application reports.
- **Storage:** AsyncStorage for local application data, SecureStore for the optional Gemini key and Drive authorization tokens.
- **Integrations:** Android WebView, notifications, document and image selection, Google Gemini API, Google Drive OAuth with a dedicated distribution signing certificate.
- **Quality:** 65 automated tests covering exports, backup logic, application states, follow-up and onboarding; TypeScript checked. Signed release installed on a clean Android emulator: imported a fictional résumé, saved a local profile and opened the dashboard without Google sign-in. Drive authorization starts a browser flow; account-level backup/restore still requires tester validation.

Nexjob stores application records locally by default. AI and Drive are optional. AI-assisted operations may transmit the necessary résumé or job posting content directly to Google using the user's own API key; review generated documents before sharing them.

## Try the Android beta

1. Visit [the beta release](https://github.com/AndreaBeyer/nexjob-website/releases).
2. Download the signed APK and open it on a compatible Android device (Android 7.0+, ARM64 or x86-64).
3. Create your local profile, import a DOCX or PPTX résumé, and try the dashboard and document features.
4. To use AI assistance, configure your personal Gemini API key and comply with the applicable terms. Google Drive is still in closed OAuth testing; the rest of the app works without it.

The APK is a **pre-release**, not a Google Play distribution. It uses a dedicated distribution certificate. If you have an older development installation, do not uninstall or erase it to bypass a signature mismatch: preserve your data and backups first.

## About this repository

This public repository contains the Nexjob website, documentation and downloadable beta builds. The mobile app source remains private; the automatic GitHub source archives contain only the website.

Personal mobile application project by [Andréa Beyer](https://andrea-beyer.fr/). Feedback is welcome.

[Privacy policy](https://nexjob.andrea-beyer.fr/en/privacy-policy.html) · [Terms of use](https://nexjob.andrea-beyer.fr/en/terms.html)
