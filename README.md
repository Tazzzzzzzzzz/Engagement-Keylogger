# Engagement Keylogger (StudentLogger)

A university project that measures how engaged a student is during a writing session. The tool records typing activity while the student works, then shows words typed over time and the most-used words. The log is encrypted so that only the examiner holding the private key can read it.

> **Consent and transparency.** This is not stealth software. It runs as a visible desktop window that shows a live "Recording / Not Recording" label, and recording only starts when the user presses **Start**. It is meant to be used only with the informed consent of the person being monitored, and only on machines you own or are authorised to monitor. Recording someone's keystrokes without consent is illegal in many places.

## Visuals

![Help screen](Image%20Assets/Help.png)
![Words-over-time graph](Image%20Assets/Figure_1.png)

## How it works

1. **Capture:** `pynput` listens for key presses while recording is on and writes them to `log.txt` in batches of five.
2. **Integrity:** when recording stops, the log is hashed and the hash is saved to `hashlog.txt`, so tampering can be detected later with *Hash Comparison*.
3. **Encryption (hybrid AES + RSA):**
   - A random 128-bit AES key and a random 16-byte IV encrypt the log (AES-CBC) into `log.enc`, with the IV stored as its first 16 bytes.
   - The AES key is encrypted with the examiner's RSA public key into `EncryptedKey.enc`.
4. **Review:** *Options → Decryption* takes the private key, the encrypted key and the encrypted log, and restores `Decrypted-Log.txt`. *BarGraph* and *PieGraph* visualise the activity.

## Setup

```bash
pip install pycryptodome pynput matplotlib
python Keylogger.py
```

On first run the tool generates `private.pem` and `public.pem` in the working folder. Move `private.pem` to the examiner's machine and keep it out of version control. `.gitignore` already excludes `*.pem` and all log output.

## Security notes and known limitations

I reviewed this project again after graduating and fixed or documented the following:

| Issue | Status |
|---|---|
| A real RSA private key was committed to the repo | **Fixed:** removed, `*.pem` ignored, keys now generated locally. The old key is still in git history and should be treated as compromised. |
| Fixed, hard-coded AES IV reused for every log | **Fixed:** random IV per log, stored with the ciphertext |
| The plaintext `log.txt` stays on disk after encryption | Open: should be securely deleted after encryption (the graphs currently read it) |
| AES-CBC with no authentication | Open: AES-GCM would detect tampering on its own |
| RSA PKCS#1 v1.5 padding | Open: OAEP is the modern recommendation |
| Integrity hash uses SHA-1 | Open: SHA-256 would be the better choice |

## Author

Tazzzzzzzzzz
