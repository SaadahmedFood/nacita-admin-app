# Nacita admin app (لوحة البيانات)

Thin Android WebView shell around the passcode-gated registrations page.

- Page: the Apps Script web app, `.../exec?page=data`, same deployment as the intake form.
- The page itself asks for the passcode; the app stores nothing and shows no data of its own.
- The APK is built by `.github/workflows/build-apk.yml` on every push to `main` and attached to release `v1.0.0`.

No customer data, no passcode and no token is stored in this repository.
