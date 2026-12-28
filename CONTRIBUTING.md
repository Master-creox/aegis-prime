# Contributing

Aegis Prime is a personal AI HUD desktop app (Electron: JavaScript/HTML, no Rust). Contributions that keep it fast, private, and safe are welcome.

## Ground rules

- **Never hardcode secrets.** API keys must never be committed to this repository. The app reads a chat-scoped key from local settings/localStorage only — keep it that way, and never use an admin key in the client.
- Keep the brain toggle and offline fallbacks working: the HUD should still open and behave sensibly when the API is unreachable.
- One fix or feature per pull request, with a clear title and a short before/after description.
- Do not add tracking, telemetry, or third-party calls without discussing it in an issue first.

## Before opening a pull request

1. Run `npm install`, then start the app locally and confirm the HUD loads without console errors.
2. Test any voice/chat change with the brain toggle both OFF and ON.
3. Update the README when setup steps, shortcuts, or settings change.

## Reporting bugs

Open an issue with your OS, Node/Electron version, steps to reproduce, and what you expected. Remove API keys and personal data from screenshots and logs before posting.
