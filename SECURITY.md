# Security policy

The Overtime & rest calculator keeps incident and working-time data in the browser, encrypted with a passphrase. People use it for confidential incident response work, so reports of security problems are very welcome.

## Supported versions

Only the latest version on the `main` branch is supported. The version is shown on the tool's **About** page. Please check that a problem still exists in the latest version before reporting it.

## Reporting a vulnerability

**Please do not report security problems in public issues, pull requests or discussions.**

Report them privately through GitHub: open the repository's **Security** tab and choose **Report a vulnerability**. Only the maintainer can see the report.

Please include:

- the version from the About page, and the browser and operating system you used;
- what an attacker could do, and what they would need, for example a file you open or access to the computer;
- steps to reproduce it, or a proof of concept.

Use made-up test data only. Never include real incident, customer or personal data, or a real passphrase.

## What to expect

This is a personal project maintained in spare time, so responses are best effort:

- You get an acknowledgement as soon as possible.
- The problem is confirmed or explained, and you hear how it will be handled.
- A fix is released on `main`, and a GitHub security advisory is published.
- You are credited in the advisory if you want to be.

Please give the maintainer reasonable time to release a fix before you publish any details.

## Scope

**In scope:**

- weaknesses in the encryption of stored data or backups, for example in key derivation, IV handling or the backup format;
- ways to read stored data or backups without the passphrase;
- data left unencrypted where the tool says it is encrypted, for example in local storage after migration or locking;
- code injection through entered data, restored backups or other input (cross-site scripting);
- crafted backup files that do more than fail to restore, for example freezing the page or changing data without the passphrase;
- ways around the passphrase rules, the lock or the 15-minute auto-lock;
- any network traffic. The tool should never send anything anywhere.

**Out of scope, as documented limits:**

- an attacker who already controls the computer, for example malware or a keylogger, or who uses the tool while it is unlocked;
- CSV exports, which are deliberately unencrypted so that spreadsheets can open them;
- guessing a passphrase offline. The passphrase rules and the key-derivation cost make this slow, but they cannot make it impossible;
- browser bugs, browser extensions with access to local files, and attacks on the browser itself;
- the correctness of labour-law calculations, which is not a security issue. Report those as normal issues.

## Security design in brief

| Part | Design |
| --- | --- |
| Encryption | AES-256-GCM from the browser's Web Crypto API, with a new random 96-bit IV for every save and backup. |
| Key derivation | PBKDF2-HMAC-SHA-256, 600,000 rounds, random 128-bit salt for each passphrase. The passphrase is normalised to Unicode NFC first. |
| Key handling | The key is non-extractable and exists only in memory while the tool is unlocked. Locking reloads the page. |
| Passphrase rules | At least 20 characters, with uppercase, lowercase, a number and a special character. |
| Stored data | Local storage holds only the encrypted envelope (`otcalc.vault`), plus a flag for the welcome note that contains no data. |
| Backups | The same encryption. A restore refuses altered backups and round counts outside 100,000–5,000,000. |
| Code | One HTML file with no dependencies, external resources or network requests. Values are HTML-escaped before display. |

The README's [Your data](README.md#your-data) section describes what the encryption protects against and what it does not.
