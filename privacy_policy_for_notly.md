# Privacy Policy for Notly – Notes & Reminders

**Last updated:** December 15, 2026  
**App Name:** Notly – Notes & Reminders  
**Package / Application ID:** `com.dtechsaurabh.notly`  
**Developer:** DTechSaurabh  
**Repository:** [https://github.com/dtechsaurabh/Notly](https://github.com/dtechsaurabh/Notly)

---

## 1. Overview

**Notly – Notes & Reminders** ("Notly", "we", "our", or "us") is designed as an **offline-first** Android application. Your notes, checklists, reminders, preferences, and QR scan history are stored locally on your device. We do not operate a backend server to collect, sell, rent, or monetize your personal data.

---

## 2. Information We Collect and How It Is Stored

### Local App Data (On-Device Only)
All user-created content and settings are stored locally on your device using Android `SharedPreferences` (internal storage file `notly_store`) and transient Compose state (`rememberSaveable`):
* **Notes & Checklists:** Titles, text blocks, checklist items, completion states, categories (`Personal`, `Work`, `Ideas`, `Tasks`, and filter categories), favorite/pin flags, and timestamps.
* **Reminders:** Standalone reminders, note-level reminders, checklist-item reminders, due times, and completion status.
* **QR Scan History:** Recently scanned or pasted QR code contents and scan timestamps (up to 30 entries locally).
* **Appearance & Preferences:** Selected theme mode (`System`, `Light`, or `Dark`).

This data remains on your device across app restarts, reboots, and app updates unless you delete individual items, use **Reset all data** in Settings, clear app data, or uninstall the app.

### Camera & QR Scanning
* When you open the **QR Scanner** tab and grant camera permission, Notly uses **CameraX** and **Google ML Kit Barcode Scanning** to read QR codes locally on your device.
* Camera frames are processed for QR decoding while the scanner tab is active and no result is displayed, and the camera is unbound when you leave the screen.
* Scanned content is only opened in another app, searched, shared, saved as a note, or turned into a reminder when you explicitly trigger that action. You can also paste QR content manually without using the camera.

### Reminder Notifications & Alarms
* Notly schedules system alarms/notifications (such as 2 minutes before and at the due time) to alert you about reminders you create.
* Notification permissions, channel settings, and exact-alarm permissions (where applicable on your Android version) are managed through Android system settings.

---

## 3. Third-Party Services & External Links

Notly is built with Kotlin, Jetpack Compose, Material 3, AndroidX libraries, CameraX, and ML Kit without third-party analytics or advertising SDKs.

* **External Intents & Actions:** If you choose to open a scanned URL in a browser, search web text, compose an email, dial a phone number, send an SMS, add a contact, or open Wi-Fi settings, those actions are handed off to your device's corresponding apps or system settings and are governed by their respective privacy policies.
* **Open-Source / Repository Hosting:** Source code and documentation for Notly are hosted on GitHub at [https://github.com/dtechsaurabh/Notly](https://github.com/dtechsaurabh/Notly). Visiting GitHub or GitHub Pages may be subject to GitHub's own privacy statement.

---

## 4. Data Sharing, Retention, and Deletion

* **No Cloud Sync or Sale of Data:** We do not upload your notes, reminders, or scan history to our own servers or sell your data to third parties.
* **Your Controls:**
  * Edit or delete individual notes, checklist items, reminders, or QR history entries inside the app.
  * Use **Clear** for completed reminders or **Reset all data** (with confirmation) in **Settings** to wipe local notes, reminders, and preferences.
  * Revoke camera or notification permissions anytime in your Android device **Settings**.
  * Uninstall Notly or clear its app storage to remove local `SharedPreferences` data from the device.

---

## 5. Children's Privacy

Notly does not knowingly collect personal information from children. Because all notes, reminders, and scan history are stored locally on the user's device without external account collection by us, parents or guardians can manage local device access and app data directly on the device.

---

## 6. Changes to This Privacy Policy

We may update this Privacy Policy from time to time as Notly evolves. Any updates will be published to the repository along with an updated "Last updated" date above.

---

## 7. Contact

If you have questions or feedback about this Privacy Policy or Notly, you can open an issue or reach out via the project repository at [https://github.com/dtechsaurabh/Notly](https://github.com/dtechsaurabh/Notly).