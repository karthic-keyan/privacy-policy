# Privacy Policy for Clipboard History

**Effective Date: January 1, 2027** · Clipboard History (`com.clipboardnest.app`) · Published by k-Tech Innovation

Live copy: https://karthic-keyan.github.io/privacy-policy/clipboard-history.html (source: `privacy-policy.html` in this folder; keep both in sync)

> Clipboard History does **not** collect, upload, share, or sell any personal information. Your clipboard history is stored **only on your device**. No account, no cloud sync, no ads, no analytics.

## 1. Information stored on your device

- **Clipboard history**: While the App is open on screen and "Auto-save clipboard" is on, it reads the text on your clipboard and saves it to your local history. Clips you type or paste in manually are saved the same way.
- **Clip details**: text, time saved, pinned status, and detected type (link, email, phone, code…). Detection runs on-device.
- **Settings**: auto-save, history size, haptics, "Skip one-time codes", "Skip private text".
- **Last clipboard check**: a short number worked out from the last clipboard text, and when it was copied, so the same text isn't saved twice. It does not contain the text.

All of this stays in the App's private storage and is never sent to us or anyone else. The App's data is excluded from Android's cloud backup.

## 2. Information we do NOT collect

- No personal information, no location, contacts, photos or device identifiers (the advertising ID permission is removed).
- No analytics, crash reporting, tracking or advertising SDKs.
- No account and no cloud sync.

## 3. Clipboard access

Android lets only the app on screen read the clipboard. Clipboard History reads it **only while it is open on your screen**, never in the background. On Android 13+ the system may show a notice when this happens. Clipboard contents can be sensitive, so text that an app marks as private (as password managers do) is not auto-saved unless you turn off "Skip private text". You can also turn off auto-save, enable "Skip one-time codes", and delete any clip or your whole history at any time.

## 4. Internet use

All features work offline. The only network use is an **update check**, normally at most once a day: the App downloads a public version file from `karthic-keyan.github.io` and, if that fails, reads the App's public Google Play page. No personal data or clipboard content is sent. GitHub/Google may log standard request details (e.g. IP address) under their own policies. Offline, the check is skipped.

## 5. Backups, sharing and other apps

- **Save backup to phone** writes a JSON file to the folder you pick. **Share backup** opens the share sheet; you choose where it goes.
- **Restore from backup** reads only the file you pick in the system file picker.
- **Share a clip** / **quick actions** (open link, email, phone) pass that text to the app you choose.
- **Send feedback** opens your email app with a pre-filled message; nothing is sent unless you send it.

Once data is handed to another app, that app's privacy policy applies.

## 6. Permissions

| Permission | Purpose |
|---|---|
| INTERNET | Update check only |
| VIBRATE | Haptic feedback (can be turned off) |

No runtime ("dangerous") permissions. Storage, overlay, network-state and advertising-ID permissions are removed.

## 7. Data retention and deletion

Clips stay until you delete them or they exceed your history limit (pinned clips are kept). Delete single clips, clear unpinned history, or delete everything in-app. Clearing app storage or uninstalling removes all data. We hold no copy of your data.

## 8. Security

Clips live in the App's private storage, which other apps can't read. Exported backups are unencrypted JSON, so store them somewhere you trust.

## 9. Children's privacy

Clipboard History collects no personal information from anyone, including children under 13.

## 10. Changes

Updates will be published at the same address with a new effective date.

## 11. Contact

**ktechinnovationltd@gmail.com**
