# MVT Business Review (Dec 2026)

Password-protected slideshow. The site only holds ciphertext (`content.enc.js`, AES-256-GCM, PBKDF2-SHA256 x310k); it decrypts in the browser.

Rebuild: the plaintext source lives outside this repo (`AHM-Analysis/01-MVT/business-review-2026-12/web`). Run `./publish.sh` there.
