# LOCKRA

Lock a message with a password, send it through any chat app, and the other person opens it with the same password. It runs in your browser, with no account.

**Try it: https://lockra.netlify.app**

![Writing a message in LOCKRA](https://lockra.netlify.app/guide/pictures/en-write.webp)

## How it works

1. Write a message and choose a password.
2. Send the locked text or its QR code in any chat app.
3. Tell the other person the password another way, for example in a phone call.
4. They paste the text into LOCKRA, type the password and read it.

![Reading a message in LOCKRA](https://lockra.netlify.app/guide/pictures/en-read.webp)

## What you get

| | Free | Premium |
|---|---|---|
| Lock and open text messages, with QR codes | Yes | Yes |
| Open locked files | Yes | Yes |
| Lock photos, videos and other files | No | Yes |
| Short code and QR for a locked file up to 10 MB, kept online for 24 hours | No | Yes |
| Color themes, no sponsor banner | No | Yes |
| Encryption strength | Same | Same |

Premium is one payment: $3.99 for the first 100 buyers, then $99.99. Payment is by KHQR, so you need a banking app that can pay it.

The app is in English, Khmer and Simplified Chinese. After the first visit, locking and opening also work offline.

## Security, in plain words

- Encryption is AES-256-GCM. The key comes from your password with PBKDF2 (SHA-256, 600,000 rounds). LOCKRA uses the encryption built into your browser.
- Messages, passwords and unlocked files stay on your device. If you make a short code, the file is locked before it is uploaded.
- The `BM-1-...-END` text is only a way to write the locked message so that it survives copy and paste. It adds no security.
- LOCKRA has not been checked by independent security experts, and its source code is not published here.
- A lost password cannot be recovered. A weak password can be guessed.
- For everyday private chat, use a messenger such as Signal. If someone's safety depends on it, do not rely on LOCKRA alone.

More: [how LOCKRA works](https://lockra.netlify.app/guide/how-lockra-works) and [what it cannot protect you from](https://lockra.netlify.app/guide/what-lockra-cannot-do).

## Feedback

Found a problem or have an idea? Open an issue on this page. Please never post a real password or a private message there.

Made in 2026 by Kon Khmer
