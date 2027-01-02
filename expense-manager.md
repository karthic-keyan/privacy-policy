# Privacy Policy for Expense Tracker

**Last Updated:** January 2, 2027  
**Effective Date:** September 27, 2026  
**Application Name:** Expense Tracker  
**Package Name / Application ID:** `com.Ledgely.app`  
**Developer / Publisher:** k-Tech Innovation (KTech Innovation / Karthikeyan)  
**Google Play Store Listing:** [Expense Tracker on Google Play](https://play.google.com/store/apps/details?id=com.Ledgely.app)  
**Contact Email:** ktechinnovationltd@gmail.com  
**Developer Support:** karthik.devacc@gmail.com / support@ktechinnovation.com  
**Organization:** [https://github.com/k-Tech-innovation](https://github.com/k-Tech-innovation)  

---

Welcome to **Expense Tracker ("we", "our", or "us")**, published by **k-Tech Innovation**. We respect your privacy and are deeply committed to protecting your personal and financial information. This Privacy Policy governs the practices regarding data handling, permissions, and security for the **Expense Tracker** mobile application for Android (`com.Ledgely.app`).

---

## 1. Summary: 100% Offline & Zero Data Collection

- **Zero Data Collection:** We do not collect, transmit, store, sell, or share any personal, device, or financial information.
- **100% Offline Storage:** All data (transactions, income, budgets, subscriptions, investments, and settings) is stored strictly on your local device within an isolated SQLite database.
- **No Third-Party Advertising:** Expense Tracker is 100% ad-free. We do not integrate advertising SDKs, tracking pixels, or monetized data-sharing brokers.
- **No Third-Party Analytics:** We do not run third-party telemetry, behavior tracking, or user surveillance frameworks (no Google Analytics, Firebase, or Facebook SDK).
- **No Account Required:** You can use all features of Expense Tracker without registering an account, providing an email, or linking a bank account.

---

## 2. Information We Handle Locally

All processing and storage occur exclusively on your local device:

1. **Financial Records:**
   - Transaction amounts, notes, dates, and categories.
   - Budget thresholds and limits.
   - Subscription billing cycles and renewal dates.
   - Asset names, investment amounts, and valuations.
2. **User Preferences:**
   - Selected display currency (e.g., INR, USD, EUR, etc.).
   - Appearance theme preference (System Default, Light, or Dark Mode).
   - Privacy Mode toggles and security configurations.
3. **Biometric Data:**
   - If enabled, biometric authentication (fingerprint or facial recognition) is handled strictly by your Android operating system's secure hardware enclave (`Android KeyStore` / `BiometricPrompt`). The app never has access to, nor does it store, raw biometric data.
4. **App Lock PIN and backup:**
   - If you set a 4-digit PIN, it is kept encrypted on your phone. We never receive it and can't recover it. From version 1.0.18, Android backup is turned off for the app, so your records are not copied to your Google account.

---

## 3. Device Permissions and How They Are Used

Expense Tracker requests minimal device permissions strictly necessary for user-directed functionality:

| Permission | Purpose |
| :--- | :--- |
| **POST_NOTIFICATIONS** | Used only for the daily reminder to log your expenses, which is off until you turn it on in Settings. It is scheduled on your phone. No remote push notifications or marketing messages are ever sent. |
| **USE_BIOMETRIC / USE_FINGERPRINT** | Used solely to authenticate your local device lock via Android `BiometricPrompt` before granting access to your expense database. |
| **READ_EXTERNAL_STORAGE / WRITE_EXTERNAL_STORAGE** (Legacy) | Used only when you export your data to a JSON backup file or import a backup file that you pick. The backup file is not encrypted, so keep it somewhere safe. |

---

## 4. Data Security and User Control

- **Local Storage:** Your database is housed in your device's sandboxed internal storage (`expense.db`), shielded from other apps by the Android operating system sandbox.
- **Data Export:** You can export all your data to a JSON backup file, or erase everything, at any time from Settings > Data Management.
- **Data Deletion:** You have complete autonomy over your data. You may delete individual transactions, wipe categories, or permanently erase the entire database from the Settings screen. Uninstalling the application completely deletes the local database and all associated preferences from your device.

---

## 5. Children's Privacy

Expense Tracker does not collect any personal information from any user, including children under the age of 13 (or under the age of 16 in certain jurisdictions). The application is safe for general audiences of all ages and complies with COPPA, GDPR, and Google Play Families Policy guidelines.

---

## 6. Compliance with Google Play Developer Policies

Expense Tracker complies fully with Google Play Developer Program Policies:
- We comply with the **Google Play User Data Policy**, including the Financial Services policy.
- We declare that our application **does not collect, handle, or transmit Personal and Sensitive User Data to any external servers**.
- Our local notifications conform to Android notification channel guidelines and can be toggled on or off at any time.

---

## 7. Changes to This Privacy Policy

Because Expense Tracker does not maintain user accounts or cloud servers, any revisions to this policy will be posted on the public privacy policy portal and updated in this repository.

---

## 8. Contact Information

If you have any questions, suggestions, or concerns regarding this Privacy Policy or your data privacy while using Expense Tracker, please reach out:

- **Developer / Entity:** k-Tech Innovation (KTech Innovation)
- **Lead Developer:** Karthikeyan
- **Play Store Contact Email:** [ktechinnovationltd@gmail.com](mailto:ktechinnovationltd@gmail.com)
- **Support Email:** [karthik.devacc@gmail.com](mailto:karthik.devacc@gmail.com) / [support@ktechinnovation.com](mailto:support@ktechinnovation.com)
- **Project Repository:** [https://github.com/k-Tech-innovation/expense-manager](https://github.com/k-Tech-innovation/expense-manager)
