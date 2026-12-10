# Privacy Policy

_Last updated: 8 December 2026_

Dosely ("we", "the app") helps you and your family take medicines on time. This policy explains what data the app handles, why, and the choices you have. It is written to meet India's Digital Personal Data Protection Act, 2023 (DPDP Act) and Google Play's User Data policy.


## 1. Who is responsible
Data Fiduciary: **Tarun Meharda, trading as Meharda Labs, India.**
Grievance Officer: **Tarun Meharda, [tarunmehrda@gmail.com](mailto:tarunmehrda@gmail.com).** We reply within 7 days and resolve within 30 days.

## 2. What stays on your phone (not sent to us)
- Medicines, schedules, dose history, vitals, journal entries, doctors, appointments and Medical ID. These are stored only on your device unless you turn on backup (section 3).
- Medicine-strip photos are read **on the device** (Google ML Kit, on-device model) and are not uploaded.
- Handwritten prescriptions: if you are signed in, the prescription photo is sent over an encrypted connection to our server, which asks an AI model hosted by NVIDIA to read it. The text comes back to your phone and **the photo is not stored** by Dosely. If you are not signed in or are offline, the prescription is read on the device instead.
- Dose-proof photos stay on your phone.

## 3. What is sent to our servers, and only if you choose
| Data | When | Why |
|---|---|---|
| Phone number | You sign in | To create your account (one-time password via SMS) |
| Email address and name from Google | You choose "Continue with Google" | To create your account |
| Encrypted backup of your app data | Backup is on | To restore on a new phone |
| Upcoming dose times and medicine names, statuses | You add a family guardian | So our server can alert your guardian if a dose is missed while your phone is off |
| Guardian names and phone numbers | You add a guardian | To send them WhatsApp/SMS/voice alerts that **you** asked for |
| A prescription photo | When you scan a prescription while signed in | Read once by an AI model on NVIDIA's API to turn handwriting into text, then discarded. Dosely does not store it. We keep only a count of reads (time, model, success) for 90 days to enforce daily limits |
| A medicine-strip photo | Only if on-device reading fails **and** you are signed in | Read once by Google Cloud Vision, then discarded. It is not stored |
| SOS details (name, blood group, allergies, medicine list) | You press SOS | Sent to your guardians |
| Anonymous usage counts (a random install ID, app version, language, and events such as "app opened" or "dose marked taken", with no medicine names or health data) | Only if you turn on Settings → Privacy & security → Share anonymous usage stats (off by default) | To see whether people keep using the app and to fix drop-offs. Turning it off, or deleting all data, forgets the install ID |

Data is encrypted in transit (TLS) and at rest. Servers: Supabase (hosted on Amazon Web Services).

## 4. Service providers
Supabase (database and authentication), Twilio / Gupshup / Exotel / MSG91 (WhatsApp, SMS and voice alerts to your guardians), Google Cloud Vision (optional OCR fallback), NVIDIA (AI reading of handwritten prescriptions), Google Firebase Cloud Messaging (push). They process data only to provide these services.

Voice input uses your phone's speech-recognition service (on Android usually Google). Audio is handled by that service under its own privacy terms. Dosely does not store recordings.

## 5. What we never do
- No advertising, no ad SDKs, no selling or sharing of health data for marketing.
- No use of health data to train AI models.
- No access to your contacts, location in the background, or other apps' data.

## 6. Your rights (DPDP Act)
- **Access and export:** Profile → Export all my data (JSON).
- **Correction:** edit any entry in the app.
- **Erasure:** Profile → Delete all data. This deletes local data and, if signed in, your account and all server data immediately.
- **Withdraw consent:** turn off backup or remove guardians at any time.
- **Nominate:** you may nominate a person to exercise these rights on your behalf by writing to the Grievance Officer.
- You may complain to the Data Protection Board of India.

## 7. Children
Dosely is for adults. A parent or guardian may add a child's medicines to their own account. We do not knowingly create accounts for people under 18.

## 8. Retention
Server-side dose rows are deleted 8 days after their time. Backups and alert logs are kept until you delete your account. Alert logs (who was messaged and when) are kept for up to 180 days for safety and audit.

## 9. Medical disclaimer
Dosely is a reminder and tracking tool. Safety checks and medicine explanations are general information, not medical advice. Always follow your doctor or pharmacist.

## 10. Changes
We will notify you in the app before any material change.

## 11. Contact
Questions or requests: [tarunmehrda@gmail.com](mailto:tarunmehrda@gmail.com). To delete your account, see [Delete your account](../delete-account/).
