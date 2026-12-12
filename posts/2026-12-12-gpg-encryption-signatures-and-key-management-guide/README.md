---
title: "Complete GPG Guide: Encrypt Files, Digital Signatures, Passphrase Automation, and Key Management"
description: "A beginner-friendly, detailed guide to GPG covering public and private keys, encrypting and decrypting files and folders, embedded vs. detached digital signatures, passphrase caching and cloud vault automation, extending key expiry dates, and securing server backups."
date: 2026-12-12
category: "Security & Networking"
tags:
  - GPG
  - Encryption
  - Digital Signatures
  - Security
  - Linux
  - Backups
  - DevOps
  - Cryptography
draft: false
---

**GPG** (short for **GNU Privacy Guard**, also called `gnupg`) is a free, open-source security tool built on the **OpenPGP** standard. It solves two everyday security problems:

1. **Keeping data secret (Encryption):** Scrambling a file or message so that **only the intended person** can unlock and read it—even if someone intercepts the file in email, chat, or cloud storage.
2. **Proving who sent it and that nothing changed (Digital Signatures):** Attaching a tamper-proof mathematical seal so anyone receiving your file knows for sure that **it really came from you** and **not a single byte was modified** along the way.

This guide walks through everything step by step in plain English—from creating your first key pair and sharing files with teammates, to understanding how digital signatures work under the hood, reading GPG terminal output line by line, automating encrypted server backups without storing passwords on the server, and extending an expiring key.

---

## Core Concepts: How GPG Keys and File Formats Work

### Public Key vs. Private Key

Instead of relying on a single shared password that both people have to whisper to each other, GPG uses a **key pair**—two mathematically linked keys created together on your computer:

- **Public Key (safe to share with the whole world):** Think of this as an **open padlock** with your name on it. You can post it on your website, email it, or upload it to a keyserver. Other people use your public key to **lock (encrypt) files for you** and to **check (verify) your digital signatures**. A public key *cannot* unlock files or forge signatures.
- **Private Key / Secret Key (keep strictly to yourself):** Think of this as the **physical metal key** that opens your padlock, plus your **personal signature stamp**. It never leaves your computer (except as an encrypted offline backup). You use your private key to **unlock (decrypt) files sent to you** and to **sign files** you send out.

### One GPG Key Is Actually Two Keys Inside

When you create a default GPG key, GPG quietly creates **two keys** bundled together under your name and email:

```text
sec   ed25519 [SC]   <- Primary key: Signs data (S) + Certifies identities (C)
ssb   cv25519 [E]    <- Subkey:      Encrypts and decrypts data (E)
```

- **Primary Key (`sec`):** Used for **Signing (`S`)** files and **Certifying (`C`)** keys (vouching that a key belongs to someone, or managing your own subkeys and user IDs).
- **Encryption Subkey (`ssb`):** Dedicated strictly to **Encrypting (`E`)** and decrypting data.

> **Why Does This Matter?** Each of these two keys has its **own expiration date**. Later, when you extend an expiring key, you must extend *both* the primary key and the encryption subkey—otherwise people will still be able to verify your signatures, but won't be able to encrypt new files to you!

### Binary (`.gpg`) vs. ASCII-Armored Text (`.asc`)

Encrypted data (called **ciphertext**) is **never human-readable**. You cannot open an encrypted file and read your message without decrypting it first using the matching key.

What GPG *does* let you choose is the **container format** used to save or send that scrambled data:

| Format | How You Create It | What It Looks Like Inside | Human-Readable? | Safe to Copy-Paste? |
| :--- | :--- | :--- | :--- | :--- |
| **`file.gpg` / `file.sig`** | Default (no `--armor` flag) | Raw binary bytes (looks like gibberish symbols in a text editor) | **No** | **No** (chat/email apps will corrupt raw bytes) |
| **`file.asc`** | Add `--armor` (or `-a`) | Base64 letters and numbers wrapped inside `-----BEGIN PGP MESSAGE-----` | **No** (still encrypted!) | **Yes** (plain ASCII text, safe to paste into email, Slack, or notes) |
| **Decrypted file** | Run `gpg --decrypt` (`-d`) | Your original file (`file.txt`, `report.pdf`, `data.zip`) | **Yes** | Depends on original file type |

---

## Overview: The Three Ways You Can Use GPG

Depending on what you are trying to protect, GPG operates in **three main modes**. Understanding the difference early saves a lot of confusion:

### 1. Encrypt Only (Goal: Secrecy)

Only the recipient can read the content. You lock the file with **their public key**, and they unlock it with **their private key**:

```bash
gpg --armor --encrypt --recipient ginny@hogwarts.edu message.txt
```

- **How the recipient opens it:** `gpg -d message.txt.asc`
- **What is NOT proven:** **Who sent it.** Because Ginny's public key is public, *anyone on the internet* can encrypt a file to Ginny and claim in the text, *"Hi Ginny, it's Harry!"*

### 2. Sign Only (Goal: Proof of Sender and No Tampering)

Everyone can read the file, AND everyone can verify that it came from you and wasn't changed. You sign with **your private key**, and anyone checks it with **your public key**:

```bash
gpg --armor --detach-sign message.txt     # Separate .asc signature file; original file untouched
gpg --clearsign message.txt               # Plain readable text with signature block attached below
gpg --sign message.txt                    # Data + signature compressed into one binary .gpg file
```

- **How anyone checks it:** `gpg --verify message.txt.asc message.txt`
- **What is NOT protected:** **Secrecy.** The file contents remain visible to everyone.

### 3. Encrypt and Sign Together (Goal: Secrecy + Proof of Sender + Tamper-Proof)

You sign with **your private key** and encrypt with **their public key** in a single command:

```bash
gpg --local-user harry@hogwarts.edu --recipient ginny@hogwarts.edu --sign --encrypt message.txt
```

- **How it works:** Ginny unlocks the file with her private key, and GPG **automatically verifies** Harry's signature at the exact same time.

### Side-by-Side Comparison of the Three Modes

| Question | Encrypt Only | Sign Only | Encrypt + Sign |
| :--- | :--- | :--- | :--- |
| **Is the content hidden from outsiders?** | **Yes** | No | **Yes** |
| **Does it prove who sent it?** | No | **Yes** | **Yes** |
| **Does it detect tampering?** | Partly\* | **Yes** | **Yes** |
| **Which of YOUR keys is used?** | None | Your **private** key | Your **private** key |
| **Which of THEIR keys is used?** | Their **public** key | None | Their **public** key |
| **What does the recipient need?** | Their own private key | Your public key | Their private key + your public key |

*\*Note on tampering in Encrypt-Only mode: Modern GPG automatically attaches a built-in checksum called an **MDC (Modification Detection Code)** inside encrypted files, so accidental corruption during download is caught. However, because anyone holds the recipient's public key, an attacker could still replace the entire encrypted file with a brand-new encrypted file of their own.*

> **Practical Rule of Thumb:**
> - Use **Encrypt Only** when sender identity does not matter—for example, encrypting your own laptop files or server backups to yourself.
> - Use **Sign Only** for public software releases, ISO downloads, Git commits, and public announcements.
> - Use **Encrypt + Sign** whenever sending sensitive files to another person where both secrecy and knowing the real sender matter.

---

## 1. Installing GPG

GPG comes pre-installed on most Linux distributions, and takes seconds to install everywhere else:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y gnupg

# macOS (via Homebrew)
brew install gnupg

# Windows
# Install Gpg4win from https://gpg4win.org (or via winget: winget install GnuPG.Gpg4win)

# Verify GPG is installed and check your version
gpg --version
```

Running `gpg --version` prints the version banner (such as `gpg (GnuPG) 2.4.4`) along with the modern elliptic-curve algorithms (`Ed25519`, `cv25519`) and ciphers (`AES256`) supported on your machine.

---

## 2. Creating Your Key Pair and Backing It Up

### Generate Your Key Pair

You have two ways to generate a new GPG key pair a fast one-line command with modern defaults, or an interactive step-by-step menu:

```bash
# Option A: Fast one-line command (recommended modern defaults)
gpg --quick-generate-key "Mahin Raza <mahinraza317@gmail.com>" default default 2y

# Option B: Interactive menu (asks you for key type, size, expiry, name, and email)
gpg --full-generate-key
```

Here is what each part of `--quick-generate-key` means:

1. `"Mahin Raza <mahinraza317@gmail.com>"` — Your **User ID** (your real name and email address). People use your email address as a convenient shortcut to look up your key.
2. First `default` — Selects GPG's modern default algorithm (**Ed25519** for signing + **cv25519** for encryption—fast, tiny keys, and strong security).
3. Second `default` — Sets standard key usage permissions (`Sign + Certify` on primary, `Encrypt` on subkey).
4. `2y` — Sets the key to **expire in 2 years**. Setting an expiry date is a safety net in case you ever lose your laptop, and **you can easily extend the expiry date later** without replacing your key!

During creation, GPG pops up a prompt asking for a **passphrase**:

- Choose a strong passphrase (a multi-word sentence you can remember or save in your password manager).
- Your passphrase acts as a password lock around your **private key file** on disk. Even if malware steals your private key file, the attacker still cannot use it without your passphrase.
- **Warning:** There is no "Forgot Password" button in cryptography. If you forget your passphrase, your private key and every file encrypted to it is permanently locked forever.

### Inspect Your Newly Created Keys

Run these three commands to confirm your key pair is ready:

```bash
# 1. List all public keys in your keyring (yours + anyone else's you imported)
gpg --list-keys

# 2. List your own private (secret) keys
gpg --list-secret-keys

# 3. Print your full 40-character key fingerprint (used to verify identity)
gpg --fingerprint mahinraza317@gmail.com
```

The **fingerprint** is a unique 40-character hexadecimal string (grouped in blocks of 4 characters, like `A500 544F E44C ...`). Nobody can fake a different key that produces the exact same fingerprint.

### Mandatory First Step: Back Up Your Private Key and Revocation Certificate

**Do this right away, before encrypting a single important file:**

```bash
# 1. Export an ASCII-armored backup of your private key
gpg --armor --export-secret-keys mahinraza317@gmail.com > private-key-backup.asc

# 2. Generate an emergency revocation certificate
gpg --gen-revoke mahinraza317@gmail.com > revoke.asc
```

Store **both files offline** in a safe place such as an encrypted USB flash drive in a drawer or as secure file attachments inside a trusted password manager (like Bitwarden or 1Password), then delete `private-key-backup.asc` from your regular Downloads/working folder if you don't need it sitting around.

- **`private-key-backup.asc`** lets you restore your GPG identity if your laptop dies or is lost (it is still protected by the passphrase you set when creating the key).
- **`revoke.asc`** is your **emergency kill switch**. Because there is no central company running GPG, you cannot call customer support to cancel a stolen key. If your private key is ever leaked or lost, publishing `revoke.asc` tells everyone's GPG software: *"This key has been retired stop trusting or encrypting to it!"*

---

## 3. Exporting, Understanding, and Sharing Your Public Key

To let teammates, clients, or your own backup servers encrypt files for you (or check your signatures), give them your **public key**.

### Export Your Public Key as Text

```bash
# Print your public key directly to the terminal screen
gpg --armor --export mahinraza317@gmail.com

# Or save it into a shareable .asc text file
gpg --armor --export mahinraza317@gmail.com > mahinraza317-public.asc
```

### What Is Inside a `.asc` Public Key Block?

If you open `mahinraza317-public.asc` (or `harry-public.asc`) in any text editor, you will see something like this:

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEa... (several lines of base64 letters, numbers, + and /) ...
...
=bEOu
-----END PGP PUBLIC KEY BLOCK-----
```

Here is what every piece of that block actually is:

- **Without `--armor`**, GPG outputs raw binary bytes. Adding **`--armor` (`-a`)** converts it into plain Base64 ASCII text so you can safely paste it into an email body, Slack message, GitHub profile, or blog page without corruption.
- **`-----BEGIN PGP PUBLIC KEY BLOCK-----` / `-----END ...-----`** mark where the key starts and ends.
- **The Base64 body** packs together your primary public key, your User ID (`Name <email>`), your encryption subkey, and **self-signatures** (which record your chosen expiry date and preferences so nobody can tamper with them).
- **The final short line starting with `=` (such as `=bEOu`)** is a **CRC24 checksum**. It simply detects accidental copy-paste mistakes (like missing a character when copying from an email). It is *not* a security hash.

> **Is This Safe to Post Publicly?** **100% yes.** Your public key can *only* lock messages to you and verify your signatures. Never confuse `--export` (public, safe) with `--export-secret-keys` (private, **never share**).

### Optional: Publish to a Public Keyserver

Instead of emailing `.asc` files manually, you can upload your public key to a public directory like **keys.openpgp.org** using your 40-character fingerprint (without spaces):

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys <YOUR_FINGERPRINT>
```

> **Note:** `keys.openpgp.org` sends a quick confirmation email to your address before letting strangers search for your key by email. Until you click that verification link, people can still fetch your key by its exact fingerprint, just not by typing your email.

### Always Verify Fingerprints "Out of Band"

Before trusting someone else's public key—and telling others how to trust yours—always confirm the **40-character fingerprint** over a **second, separate channel** (called *out-of-band verification*):

- Read the fingerprint aloud over a quick phone or video call, check it in person, or compare it against their verified company directory / HTTPS profile.
- **Why?** If an attacker intercepts an unencrypted email and swaps Alice's `alice-public.asc` attachment with their own fake `"Alice <alice@example.com>"` key, you would unknowingly encrypt secrets to the attacker! Checking the fingerprint catches a swapped key immediately.

---

## 4. Encrypting and Decrypting Your Own Files and Folders

Encrypting files to **your own public key** is great for protecting sensitive local documents, `.env` credentials, tax PDFs, or cloud backups so that **only you** can open them.

Notice something convenient right away: **encrypting never asks for your passphrase!** Because encryption only uses your *public* key, GPG locks the file instantly without unlocking your private key.

### Encrypt a Single File to Yourself

```bash
# 1. Binary output -> creates file.txt.gpg
gpg --encrypt --recipient mahinraza317@gmail.com file.txt

# 2. ASCII-armored text output -> creates file.txt.asc (safe to paste as text)
gpg --armor --encrypt --recipient mahinraza317@gmail.com file.txt

# 3. Short flags + custom output filename (-o = output, -e = encrypt, -r = recipient)
gpg -o secret.gpg -e -r mahinraza317@gmail.com file.txt
```

> **Important:** GPG leaves your original unencrypted `file.txt` untouched on disk! If you are locking away a sensitive file on a shared machine, remember to delete the plain original afterward.

### Encrypt an Entire Folder

GPG encrypts single files or data streams, not directory trees directly. To encrypt a whole folder (`mydir/`), pack it with `tar` and pipe it straight into `gpg` so no unencrypted `.tar.gz` file ever needs to be saved first:

```bash
tar czf - mydir/ | gpg -e -r mahinraza317@gmail.com -o mydir.tar.gz.gpg
```

Here `tar czf - mydir/` compresses `mydir/` and writes the archive to standard output (`-`), and `gpg` encrypts that stream directly into `mydir.tar.gz.gpg`.

### Password-Only (Symmetric) Encryption — No Keys Needed!

Sometimes you want to encrypt a quick file with a simple shared password for example, sending a file to a friend who does not have GPG keys set up yet. Use `--symmetric` (or short flag `-c`):

```bash
# Encrypt using AES-256 with a password prompt (creates file.txt.gpg)
gpg --symmetric --cipher-algo AES256 file.txt

# Short version (also uses symmetric password encryption)
gpg -c file.txt
```

GPG asks you to type a passphrase twice. Whoever receives `file.txt.gpg` simply runs `gpg -d file.txt.gpg` and enters that **exact same passphrase** no public or private keys required.

> **Rule for Password-Only Files:** Always send the encrypted file and the password through **two separate channels** (for example, email the `.gpg` file, and send the password over Signal, WhatsApp, or a phone call). If both travel in the same email, anyone who compromises that inbox gets both the lockbox and the key!

### Decrypting Files and Folders

When you decrypt a public-key encrypted file, GPG prompts you for your **private key passphrase**:

```bash
# 1. Decrypt and save the original file back to disk (-o = output, -d = decrypt)
gpg -o file.txt -d file.txt.gpg

# 2. Decrypt and print text straight to your terminal screen (no plain file written to disk!)
gpg -d file.txt.asc

# 3. Pipe into gpg --decrypt or view long decrypted text safely in `less`
cat file.txt.asc | gpg --decrypt
gpg -d file.txt.asc | less

# 4. Decrypt and unpack an encrypted folder archive in one step
gpg -d mydir.tar.gz.gpg | tar xz
```

---

## 5. Exchanging Encrypted Files With Other People

### Scenario A: Someone Else Wants to Send Encrypted Data TO YOU

1. **You** send them your public key file (`mahinraza317-public.asc`).
2. **They** import your public key, confirm your fingerprint with you, and encrypt `report.pdf` using your email as the recipient:

    ```bash
    # Run on THEIR computer:
    gpg --import mahinraza317-public.asc
    gpg --fingerprint mahinraza317@gmail.com              # Confirm this matches your real fingerprint!
    gpg --armor --encrypt --recipient mahinraza317@gmail.com report.pdf
    ```

3. **They** send `report.pdf.asc` to you over email, Slack, or a shared drive. Even if they change their mind 5 seconds after encrypting, *not even they* can decrypt `report.pdf.asc` only your private key can open it!
4. **You** decrypt it on your computer with your private key:

    ```bash
    # Run on YOUR computer:
    gpg -o report.pdf -d report.pdf.asc
    ```

### Scenario B: YOU Want to Send Encrypted Data TO SOMEONE ELSE (Alice)

1. **Get Alice's public key** (`alice-public.asc`), import it, and verify her fingerprint with Alice by phone or in person:

    ```bash
    gpg --import alice-public.asc
    gpg --fingerprint alice@example.com
    ```

2. **Mark Alice's key as verified/trusted on your computer** so GPG doesn't show an *"unverified key — are you sure?"* warning every time you encrypt to her:

    ```bash
    gpg --edit-key alice@example.com
    ```

    Inside the interactive `gpg>` prompt, run:

    ```text
    gpg> lsign        # Sign Alice's key LOCALLY (stays on your machine; confirms you checked her fingerprint)
    gpg> trust        # Optional: set how much you trust Alice to verify OTHER people's keys (4 = full, 5 = ultimate)
    gpg> save         # Save changes and exit
    ```

    > **Quick Tip on `lsign` vs. `trust`:** Signing a key (`lsign`) tells GPG *"I verified this key truly belongs to Alice"*, which immediately removes the encryption warning! The `trust` menu (`4` for full, `5` for ultimatenormally `5` is reserved for your own keys) tells GPG how much you rely on Alice when *she* signs a third person's key.


3. **Encrypt your file for Alice:**

    ```bash
    gpg --armor --encrypt --recipient alice@example.com data.zip
    ```

4. **Send `data.zip.asc` to Alice.** She unlocks it on her machine using **her** private key:

    ```bash
    # Run on ALICE's computer:
    gpg -o data.zip -d data.zip.asc
    ```

---

### Crucial Gotcha: Encrypting to Multiple Recipients (Including Yourself!)

If you run `gpg -e -r alice@example.com data.zip` and later delete your plain `data.zip`, **you will NOT be able to decrypt `data.zip.gpg` yourself!** Why? Because it was locked strictly with Alice's public key, and you don't own Alice's private key.

If you want **both Alice and yourself** (for example, inside your "Sent" email folder) to be able to decrypt the file, pass `-r` (`--recipient`) for **each person**:

```bash
# Both Alice AND you can decrypt this single file using your own private keys:
gpg -a -e -r alice@example.com -r mahinraza317@gmail.com data.zip
```

You can chain as many `-r` recipients as you like (for example, an entire 5-person engineering team). GPG does not duplicate the whole file 5 times it encrypts the data once with a random session key, and attaches tiny locked copies of that session key for each recipient's public key.

### Safe File Transfer Rules

Because encrypted files are useless noise without the private key, you can transfer `.gpg` and `.asc` files over **any channel**:

- **Safe to send anywhere** (email attachments, `scp`, S3, Azure Blob Storage, Slack/Teams, USB drives):
  - Encrypted files (`*.gpg`, `*.asc`)
  - Public keys (`*-public.asc`)
  - Detached signatures (`*.sig`, `*.asc`)
- **NEVER send over any network or chat channel:**
  - Your **private key** (`private-key-backup.asc`)
  - Your **private key passphrase**

---

## 6. Digital Signatures Explained Simply (Under the Hood)

People new to GPG often mix up **encrypting** and **signing** because both use public and private keys. Let's make digital signatures crystal clear.

### What Is a Digital Signature?

A **digital signature** is a short cryptographic proof generated from **your file** + **your private key**. Anyone who has your matching **public key** can test the signature to confirm three things:

1. **Authenticity (Who sent it):** The file was genuinely signed by whoever holds that private key.
2. **Integrity (Nothing changed):** Not even a single comma, space, or byte in the file has changed since the moment it was signed.
3. **Non-repudiation (No take-backs):** The signer cannot credibly claim later *"I never signed that file"*, because only their private key could have produced a valid signature.

> **Remember the Wax Seal Analogy:**
> Imagine pressing hot wax onto the bottom of a paper letter using a custom metal signet ring (**your private key**) that only you own, while everyone in town has a photo of what your wax crest looks like (**your public key**).
> - Anyone can inspect the wax seal to confirm the letter came from you, and if someone alters the letter, the seal breaks.
> - **However, anyone holding the letter can still read every word on the page!** To hide the words too, you must also put the sealed letter inside a locked box (**encryption**).

### The Two Building Blocks Behind Every Signature

1. **A Cryptographic Hash Function (like SHA-256):**
   A mathematical one-way blender that takes a file of *any* size whether a 10-byte note or a 50 GB database backup—and turns it into a short, fixed-size fingerprint (32 bytes for SHA-256).
   - Feeding the exact same file in **always** produces the exact same hash.
   - Changing **even one single bit** in a 50 GB file produces a **completely different** hash.
   - It is **one-way**: nobody can reverse a hash back into the original file.
2. **An Asymmetric Key Pair (Private + Public Key):**
   Mathematically linked so that a value locked/signed with the **private key** can **only** be verified with the matching **public key**—and nobody can calculate your private key from your public key.

### Step-by-Step: How Signing and Verifying Work

```text
1. data                        ->  hash
2. hash + your private key     ->  signature
3. signature + data + pub key  ->  verification (match = valid, mismatch = tampered/forged!)
```

#### When You Sign a File (Sender Side):
1. **GPG hashes your file** (for example with SHA-256). Hashing first makes signing instant even on multi-gigabyte files, because GPG only has to sign a tiny 32-byte digest instead of gigabytes of raw data.
2. **GPG transforms that hash using your private key** (prompting for your passphrase). That resulting mathematical output is the **digital signature**.
3. **You send out the file along with the signature** (either bundled together or as two files).

#### When Someone Verifies Your File (Receiver Side):
1. **Their GPG hashes the received file on its own** using the same hash algorithm (SHA-256).
2. **Their GPG uses your public key** to unwrap your signature and recover the original hash you signed.
3. **Their GPG compares the two hashes:**
   - **Exact match (`Good signature`):** Proves 100% that the file is byte-for-byte identical to when you signed it, and that the holder of your private key signed it.
   - **Mismatch (`BAD signature`):** Either the file was corrupted/modified in transit, or the signature does not belong to that file/key.

### Notice How Keys Run in Opposite Directions!

| Feature | Signing | Encrypting |
| :--- | :--- | :--- |
| **Main Goal** | Prove origin and detect tampering | Keep contents secret |
| **Key YOU Use** | **Your PRIVATE key** | **Recipient's PUBLIC key** |
| **Key OTHER Person Uses** | **Your PUBLIC key** (to verify) | **Their PRIVATE key** (to decrypt) |
| **Can strangers read the file?** | **Yes** | **No** |

### What a Valid Signature Does NOT Automatically Prove

A `Good signature` proves mathematically that the file was signed by **whoever holds that private key**—it does *not* magically prove that a key labeled `"Linus Torvalds"` actually belongs to the real Linus Torvalds!

If an attacker generates their own key with someone else's name, signs malware, and hands you *both* the malware and their fake public key, the math will match! That is why GPG displays this famous message when you haven't verified a key's fingerprint yet:

```text
gpg: Good signature from "Publisher <publisher@example.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
```

- **`Good signature`** = The math passed; the file was not modified after that key signed it.
- **`WARNING: This key is not certified`** = You haven't personally verified and signed (`lsign`) that key's fingerprint yet, so double-check the fingerprint on the publisher's official site or by phone!
- **`BAD signature`** = Stop immediately! The file or signature has been altered or corrupted.

### Real-World Places You Already Rely on Digital Signatures Every Day

- **Linux packages, OS ISOs, and software releases** (`apt`, `rpm`, Ubuntu/Debian ISO `.asc` files)
- **Git commits and Git tags** (`git commit -S`, showing the green `"Verified"` badge on GitHub)
- **HTTPS / TLS website certificates** (your browser verifies the certificate authority's digital signature on every site visit)
- **Signed emails** (PGP/GPG and corporate S/MIME)
- **Legal PDF documents and e-contracts**
- **JWT authentication tokens and mobile/desktop app code signing**

> **One-Line Summary:** A digital signature is **a hash of the data locked with the sender's private key**, which anyone can **check with the sender's public key** to confirm the file is genuine and untouched.

---

## 7. Embedded vs. Detached Signatures in Practice

When signing files in GPG without encrypting, you can package the signature in **two different ways**: **Embedded** (one combined file) or **Detached** (a separate signature file alongside your untouched original file).

| Question | Embedded Signature (`--sign` / `--clearsign`) | Detached Signature (`--detach-sign`) |
| :--- | :--- | :--- |
| **Where does the signature live?** | Inside the **same file** as your data | In a **separate** small `.sig` or `.asc` file |
| **What files do you get?** | One combined output file | Original file (untouched) + `.sig` / `.asc` |
| **Is the original file format changed?** | **Yes** (wrapped in a PGP container or headers) | **No** (stays 100% byte-for-byte identical) |
| **Readable without GPG installed?** | `--sign`: **No** \| `--clearsign`: **Yes** | **Yes!** People without GPG just open the original file normally |

### 1. Embedded Signatures (Data + Signature in One File)

Embedded signatures pack your data and your signature together so nobody can accidentally lose the signature file. GPG offers three flavors:

#### A. Standard / Binary Embedded (`--sign` or `-s`)

```bash
gpg --sign file.txt             # Creates binary file.txt.gpg
gpg --armor --sign file.txt     # Creates Base64 text file.txt.asc
```

Even though nothing is encrypted, GPG **compresses and wraps** `file.txt`, so you cannot read `file.txt.gpg` directly in Notepad. To unwrap the original file AND verify the signature at the same time, run `--decrypt`:

```bash
# Prints the original data to screen AND checks the signature
gpg --decrypt file.txt.gpg

# Writes the original file.txt back to disk AND checks the signature
gpg -o file.txt --decrypt file.txt.gpg

# Check ONLY the signature status without extracting the file
gpg --verify file.txt.gpg
```

*(Why `--decrypt` when nothing was encrypted? Because GPG uses the same command to unwrap compressed OpenPGP message envelopes!)*

#### B. Clear-Signed Text (`--clearsign`)

```bash
gpg --clearsign file.txt        # Creates human-readable file.txt.asc
```

`--clearsign` keeps your plain text **100% readable by humans** right inside an email or text post, and tucks the signature block neatly underneath:

```text
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

Your original text here, completely readable without GPG!
-----BEGIN PGP SIGNATURE-----

iHUEARYKAB0WIQSlAFR...
-----END PGP SIGNATURE-----
```

Anyone who wants to verify it simply runs:

```bash
gpg --verify file.txt.asc
```

> **When NOT to Use `--clearsign`:** Only use `--clearsign` for plain human-readable notes or emails. Because OpenPGP text rules escape lines starting with `-` (turning `- item` into `- - item`) and normalize line endings, **never use `--clearsign` on binary files, `.zip` archives, or scripts where exact raw bytes matter.**

#### C. Sign + Encrypt Embedded (`-s -e`)

```bash
gpg -a -s -e -r alice@example.com data.zip   # Creates encrypted+signed data.zip.asc
```

Your signature is sealed **inside** the encrypted envelope. When Alice runs `gpg -d data.zip.asc`, GPG decrypts the file and verifies your signature automatically in one step.

### 2. Detached Signatures (`--detach-sign` or `-b`)

With a detached signature, your original file (`release.tar.gz` or `installer.exe`) is **not modified by even a single byte**. GPG simply creates a tiny companion signature file right next to it:

```bash
# Create a binary detached signature -> file.zip.sig
gpg --detach-sign file.zip

# Create a text-armored detached signature -> file.zip.asc (most common for web downloads!)
gpg --armor --detach-sign file.zip
```

To verify a detached signature, pass **both files** to `gpg --verify`—always **signature file first, then the data file**:

```bash
gpg --verify file.zip.asc file.zip
```

*(Tip: If you run `gpg --verify file.zip.asc` with only one argument, GPG tries to guess the data filename by stripping `.asc` or `.sig` and looking for `file.zip` in the same folder. Passing both filenames explicitly is safer and clearer in scripts!)*

### 3. Which One Should You Choose?

**Choose Detached (`--detach-sign`) when:**
- Publishing software binaries, `.tar.gz` releases, Docker/ISO images, or PDFs (casual users who don't use GPG can download and open the main file normally, while security-conscious users verify the `.asc`).
- Signing huge files (rewrapping a 10 GB ISO inside an embedded `.gpg` file wastes disk space and time).
- Keeping exact SHA-256 checksums intact on the original file.
- Allowing **multiple maintainers** to sign the exact same release file (each maintainer publishes their own `.asc` signature file for the same `.tar.gz`).

**Choose Embedded (`--sign`, `--clearsign`, or `-s -e`) when:**
- You want a single self-contained file so nothing gets separated.
- Posting a signed plain-text announcement, security advisory, or email (`--clearsign`).
- Combining signing with encryption (`-s -e`).

### 4. Real-World Software Release Workflow (Publisher & Downloader)

```bash
# --- PUBLISHER SIDE ---
# 1. Create a detached ASCII signature and a SHA-256 checksum file
gpg --armor --detach-sign release.tar.gz
sha256sum release.tar.gz > release.tar.gz.sha256
# Upload: release.tar.gz, release.tar.gz.asc, release.tar.gz.sha256, and publisher-public.asc

# --- DOWNLOADER SIDE ---
# 2. Import the publisher's public key, verify its fingerprint, and check the download
gpg --import publisher-public.asc
gpg --fingerprint publisher@example.com
gpg --verify release.tar.gz.asc release.tar.gz
```

If you ever want to bundle a file and its detached signature together for easy transport without altering the original file, put both inside a standard `.tar` archive (you cannot merge an existing detached `.asc` inside the data file directly, though you could always re-sign the original file with `gpg --sign` to create a fresh embedded copy):

```bash
tar cf release-signed.tar release.tar.gz release.tar.gz.asc
```

> **Detached Signature Gotcha:** Even opening a signed text file and saving an extra blank newline at the bottom changes its hash and causes `gpg --verify` to fail with **`BAD signature`**. Sign the file as your very final step before publishing!

---

## 8. Hands-On Walkthrough: Sign + Encrypt and Reading Every Line of GPG Output

Let's walk through a complete example where **Harry** (`harry@hogwarts.edu`) sends a secret, signed love note (`message.txt`) to **Ginny** (`ginny@hogwarts.edu`), and break down every single word GPG prints on the terminal.

### Step 1: Harry Signs and Encrypts in One Command

```bash
gpg --local-user harry@hogwarts.edu \
    --recipient ginny@hogwarts.edu \
    --sign --encrypt message.txt
```

What each flag tells GPG to do:

| Flag | Short Form | Exact Meaning |
| :--- | :--- | :--- |
| `--local-user harry@hogwarts.edu` | `-u` | Sign using **Harry's private key** (helpful when you have more than one private key on your laptop; otherwise GPG uses your default key) |
| `--recipient ginny@hogwarts.edu` | `-r` | Encrypt using **Ginny's public key** so only Ginny can open it |
| `--sign --encrypt` | `-s -e` | Compress, sign, and encrypt into a single `.gpg` file (`message.txt.gpg`) |

- Add `--armor` (`-a`) if you want pasteable `message.txt.asc` text instead of binary `message.txt.gpg`.
- **Always sign and encrypt in ONE command (`--sign --encrypt`) rather than two separate commands.** Doing both together puts Harry's signature *inside* the encrypted envelope, so eavesdroppers on the network cannot even see who signed the message!

### Step 2: Ginny Decrypts and Verifies Automatically

Ginny receives `message.txt.gpg` and runs:

```bash
gpg --decrypt message.txt.gpg
```

Here is the exact output GPG prints, broken down section by section:

#### Part 1: Decryption Details (Sent to `stderr`)
```text
gpg: encrypted with cv25519 key, ID 855428C2DF34361E, created 2026-10-23
      "Ginny Weasley <ginny@hogwarts.edu>"
```
- Confirms the message was locked to **Ginny's `cv25519` encryption subkey** (`ID 855428C2DF34361E`).
- GPG unlocked it using Ginny's private key (after asking for Ginny's passphrase). Nobody else could have opened this.

#### Part 2: The Decrypted Plaintext (Sent to `stdout`)
```text
I love you, Ginny
```
- The original contents of `message.txt`. (Because plaintext goes to `stdout` while GPG status messages go to `stderr`, running `gpg -d message.txt.gpg > clean.txt` saves *only* `"I love you, Ginny"` into `clean.txt` without mixing in the `gpg:` log lines!)

#### Part 3: Signature Verification Details (Sent to `stderr`)
```text
gpg: Signature made Fri 23 Oct 2026 11:11:27 AM CDT
gpg:                using EDDSA key A500544FE44C67378035196FF6DD454B4AD8B328
gpg:                issuer "harry@hogwarts.edu"
gpg: Good signature from "Harry Potter <harry@hogwarts.edu>" [ultimate]
```
- **`Signature made ...`** — Exact timestamp when Harry signed the file.
- **`using EDDSA key A500544F...`** — The full 40-character fingerprint of Harry's `Ed25519` primary signing key.
- **`issuer "harry@hogwarts.edu"`** — Who signed it.
- **`Good signature from "Harry Potter ..."`** — The SHA hash matched! Not a single character was altered since Harry signed it, and Harry's private key genuinely created the signature.
- **`[ultimate]`** — The trust level of Harry's key inside this keyring:
  - In a single-computer lab/demo where both Harry's and Ginny's keys were created on the same machine, Harry's key shows `[ultimate]` because GPG automatically gives `[ultimate]` trust to keys whose private key lives on that machine.
  - On **two real separate laptops**, Harry's laptop holds *Harry's private key + Ginny's public key*, and Ginny's laptop holds *Ginny's private key + Harry's public key*. On Ginny's laptop, Harry's signature will show **`[full]`** (once Ginny verifies Harry's fingerprint and runs `lsign`), or **`[unknown]`** with a reminder warning if she hasn't signed his key yet.

### Summary of What This One Workflow Proved

| Security Guarantee | How GPG Proved It |
| :--- | :--- |
| **Confidentiality (Secrecy)** | Only Ginny's private key (`cv25519`) could decrypt `message.txt.gpg` |
| **Authenticity (Real Sender)** | Signature verified mathematically against Harry's public key (`EDDSA`) |
| **Integrity (No Tampering)** | Any edit to a single letter would have failed with `BAD signature` |

---

## 9. Managing Keys Over Time: Passphrases, Expiry Dates, Moving Laptops, and Revocation

### 9.1 Everyday Key Management Commands

```bash
# List public keys or private keys in your keyring
gpg --list-keys
gpg --list-secret-keys

# Import someone's public key (or restore your own private-key-backup.asc)
gpg --import file.asc

# Export your private key to an encrypted backup file (GUARD CAREFULLY!)
gpg --armor --export-secret-keys mahinraza317@gmail.com > private-key-backup.asc

# Delete someone else's public key from your keyring
gpg --delete-keys alice@example.com

# Delete your own private key from a machine (must delete secret key BEFORE public key)
gpg --delete-secret-keys mahinraza317@gmail.com

# Open the interactive key editor for advanced management
gpg --edit-key mahinraza317@gmail.com
```

Inside `gpg --edit-key`, typing `help` shows useful subcommands including:
- `expire` — Change key or subkey expiration dates
- `passwd` — Change the passphrase protecting your private key
- `trust` — Set owner trust level
- `adduid` / `revuid` — Add a new email address to your key, or retire an old email
- `addkey` / `revkey` — Add or revoke a subkey
- `clean` / `minimize` — Strip outdated or unnecessary signatures from a key before exporting

### 9.2 Changing Your Key's Passphrase (`gpg --passwd`)

If you want to rotate your passphrase on a schedule, upgrade a weak passphrase, or suspect someone saw you type it, run:

```bash
gpg --passwd harry@hogwarts.edu
```

1. A prompt asks for your **current passphrase** first, then asks you to enter the **new passphrase twice**.
2. If it succeeds, GPG exits quietly without errors (printing at most its version line, such as `gpg (GnuPG) 2.4.4`).

**Important details to know about `--passwd`:**

- **Your key itself does NOT change!** Your fingerprint, your public key, and every file you previously encrypted or signed remain 100% valid. Only the password lock wrapping your local private key file is updated.
- **You do NOT need to re-share your public key** after changing your passphrase (`--passwd` vs `--export` touch completely separate things):

| Command | What It Touches | What Happens Next |
| :--- | :--- | :--- |
| `gpg --passwd <email>` | Local private key's password lock | Re-locks your private key with a new passphrase; public key is unchanged |
| `gpg --armor --export <email>` | Public key | Outputs your shareable public key block for others |

- **Never enter an empty/blank new passphrase** on a laptop or server—doing so strips all password protection off the private key file!
- **Update your backups!** Remember to update your password manager (or Azure Key Vault) with the new passphrase, **and re-run `--export-secret-keys`** to overwrite your offline `private-key-backup.asc`—otherwise your old backup file on USB is still locked with your *old* passphrase!

### 9.3 Extending an Expiring (or Already Expired!) GPG Key

Setting a 1-to-2-year expiry when creating a key is smart security hygiene, because if you ever lose both your key and your revocation certificate, the old key eventually expires on its own. Setting `10y` is a common convenience compromise (though a weaker safety net), while `0` (never expires) offers no safety net at all.

Best of all: **an expired key is NOT broken or lost!**
- You can still decrypt every old file ever encrypted to an expired key.
- People simply cannot encrypt *new* files to your key while it is expired—until you extend the date!

#### Remember: Extend BOTH the Primary Key (`sec`) and the Encryption Subkey (`ssb`)!

Let's walk through extending Harry's key from expiring in `2027-10-23` out to `2036-10-20` (10 years) interactively, and then see the 2-line shortcut.

**Step 1 — Inspect the current expiry dates:**
```bash
gpg --list-secret-keys harry@hogwarts.edu
```
You will see two separate expiry dates—one on `sec` (Signing/Certifying primary key) and one on `ssb` (Encryption subkey):
```text
sec   ed25519 2026-10-23 [SC] [expires: 2027-10-23]
      A500544FE44C67378035196FF6DD454B4AD8B328
uid           [ultimate] Harry Potter <harry@hogwarts.edu>
ssb   cv25519 2026-10-23 [E] [expires: 2027-10-23]
```

**Step 2 — Open the interactive key editor:**
```bash
gpg --edit-key harry@hogwarts.edu
```
*(Inside `gpg>`, you can run `help` anytime to see commands, or `list` to inspect the current dates.)*

**Step 3 — Extend the Primary Key (`sec`) first:**
When you first enter `--edit-key`, no subkey has a `*` next to it, so `expire` applies to your **primary key**:
```text
gpg> expire
Changing expiration time for the primary key.
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 10y
Is this correct? (y/N) y
```
*(Notice that `sec` now shows `expires: 2036-10-20`, while `ssb` is **still stuck at `2027-10-23`**! If you stopped here, nobody could encrypt to you after October 2027!)*

**Step 4 — Select Subkey 1 (`ssb*`) and extend it too:**
```text
gpg> key 1
```
Look closely at the output: `ssb*` now has an asterisk (`*`), meaning Subkey 1 is selected! Now run `expire` again:
```text
gpg> expire
Changing expiration time for a subkey.
Key is valid for? (0) 10y
Is this correct? (y/N) y
```
Now both `sec` and `ssb*` show `expires: 2036-10-20`!

**Step 5 — Save your changes (crucial!):**
```text
gpg> save
```
*(Quitting without `save` discards everything you just changed.)*

**Step 6 — Verify both dates updated cleanly:**
```bash
gpg --list-secret-keys harry@hogwarts.edu
```

#### Fast Non-Interactive Alternative (`--quick-set-expire`)

If you prefer not to use the interactive `gpg>` menu, you can extend both the primary key and all subkeys in two quick terminal commands using your full 40-character fingerprint:

```bash
FPR="A500544FE44C67378035196FF6DD454B4AD8B328"

# 1. Extend the primary key by 2 years
gpg --quick-set-expire "$FPR" 2y

# 2. Extend ALL subkeys ('*') by 2 years
gpg --quick-set-expire "$FPR" 2y '*'
```

#### Mandatory Step After Extending Expiry: Re-Share Your Public Key!

Unlike changing a passphrase, **your key's expiration date is stored inside a self-signature on your public key**. Even though your fingerprint and key ID did not change, everyone else's computers still hold the *old* copy of your public key with the old expiration date!

After extending your expiry:
1. **Re-export and re-send your updated public key** (anyone who runs `gpg --import` on the new file automatically updates the expiry date in their keyring):
   ```bash
   gpg --armor --export harry@hogwarts.edu > harry-public.asc
   gpg --keyserver hkps://keys.openpgp.org --send-keys "$FPR"   # If you use a keyserver
   ```
2. **Refresh your offline private key backup** so your USB/password-manager backup also carries the updated expiry date:
   ```bash
   gpg --armor --export-secret-keys harry@hogwarts.edu > private-key-backup.asc
   ```

### 9.4 Moving Your Key to a New Computer & Revoking a Lost Key

#### Moving to a New Laptop
Copy `private-key-backup.asc` onto your new machine (via USB or password manager), import it, and tell GPG that this key belongs to *you* (`ultimate` trust):

```bash
gpg --import private-key-backup.asc

gpg --edit-key mahinraza317@gmail.com
# Inside gpg>:
#   trust -> choose 5 (I trust ultimately) -> y
#   save
```

#### Revoking a Compromised or Permanently Lost Key
If your private key is ever stolen or leaked, import the `revoke.asc` emergency file you generated on Day 1, and push the now-revoked public key out to keyservers and teammates so nobody encrypts to it again:

```bash
gpg --import revoke.asc
gpg --armor --export mahinraza317@gmail.com > mahinraza317-revoked-public.asc
gpg --keyserver hkps://keys.openpgp.org --send-keys <YOUR_FINGERPRINT>
```

---

## 10. Automating GPG for Server Backups (MongoDB + Cloud Storage Example)

Public-key GPG encryption shines brightest on **production database and server backups**.

Think about traditional password-based backup encryption: if a server uses a password stored in `/etc/backup-password` to encrypt nightly backups, and an attacker breaks into that server, the attacker steals `/etc/backup-password` and can immediately decrypt **all of your historical backups** too!

With GPG public-key encryption, you get a huge security upgrade:
- The production server **only holds your public key** (encrypt-only!).
- There is **no private key and no passphrase** anywhere on the server.
- Even if an attacker gets full `root` access on the database server, **they cannot decrypt a single backup already uploaded to cloud storage!**

### Step 1: Import Your Public Key Once on the Backup Server

Copy *only* `mahinraza317-public.asc` onto your server and import it:

```bash
gpg --import mahinraza317-public.asc

# Either mark it trusted interactively once:
gpg --edit-key mahinraza317@gmail.com    # lsign / trust -> 5 -> save
# ...OR simply pass `--trust-model always` inside your backup script (shown below)
```

### Step 2: Stream Database Backups Straight Through GPG Before Uploading

In your backup script (for example, `mongo-backup.sh`), pipe `mongodump` directly into `gpg` so an unencrypted database dump **never even touches the server's disk**:

```bash
#!/usr/bin/env bash
set -euo pipefail

STAMP="$(date -u +%Y%m%d-%H%M%S)"
TMP_DIR="/var/tmp/backups"
mkdir -p "$TMP_DIR"
OUT_FILE="$TMP_DIR/mongodb-$STAMP.archive.gz.gpg"

# Dump -> gzip -> encrypt with public key in one streaming pipeline
mongodump --uri="$MONGO_URI" --archive --gzip --oplog \
  | gpg --batch --yes --trust-model always \
        --encrypt --recipient mahinraza317@gmail.com \
        --output "$OUT_FILE"

# Upload the encrypted .gpg archive to Azure Blob Storage (or S3 / GCS)
azcopy copy "$OUT_FILE" "https://<storage-account>.blob.core.windows.net/backups/?$SAS_OR_IDENTITY"
rm -f "$OUT_FILE"
```

Why each GPG flag is there in the script:
- `--batch --yes` — Never pause to ask interactive terminal questions (essential for `cron` and `systemd` timers) and overwrite existing target files cleanly if re-running.
- `--trust-model always` — Encrypt using the imported public key without stopping to complain if interactive owner-trust wasn't clicked on that server.
- `--encrypt --recipient mahinraza317@gmail.com` — Locks the backup stream to your public key with **zero passphrases needed**.

### Step 3: Restoring the Encrypted Backup on a Trusted Machine

When you need to restore (or run a disaster-recovery drill on a trusted restore box where your private key lives), stream the decrypted archive straight into `mongorestore`:

```bash
gpg --decrypt mongodb-20261211-020000.archive.gz.gpg \
  | mongorestore --archive --gzip --oplogReplay
```

---

## 11. Handling Passphrases Safely (Interactive Caching & Unattended Scripts)

### First Rule: Avoid Needing a Passphrase on Servers Whenever Possible!

Remember: **encrypting never needs a passphrase only decrypting and signing do.**
- Backup servers only encrypt -> **no passphrase handling needed at all**.
- Only automate a passphrase on a server when **decryption or signing truly must run unattended** (for example, an isolated nightly **automated backup restore test** server, or an automated package-signing runner).

### 11.1 Daily Interactive Use on Your Laptop: Cache With `gpg-agent`

Typing a 30-character passphrase 20 times an hour gets tiring fast. Let GPG's built-in background helper (`gpg-agent`) remember your passphrase in memory for a few hours after you type it once.

Edit (or create) `~/.gnupg/gpg-agent.conf`:

```ini
# Cache passphrase for 1 hour (3600s) after last use, up to 8 hours (28800s) max
default-cache-ttl 3600
max-cache-ttl 28800
```

Reload the agent and ensure your shell knows which terminal window to show prompts on:

```bash
# Reload gpg-agent so the new cache settings take effect immediately
gpgconf --kill gpg-agent

# Add this line to ~/.bashrc or ~/.zshrc (fixes "inappropriate ioctl for device" in SSH!)
export GPG_TTY=$(tty)
```

> **macOS Keychain Tip:** On macOS, run `brew install pinentry-mac`, add `pinentry-program /opt/homebrew/bin/pinentry-mac` to `~/.gnupg/gpg-agent.conf`, and run `gpgconf --kill gpg-agent`. You will get a native macOS dialog with an option to store the passphrase securely in macOS Keychain.

### 11.2 Unattended Decryption Option 1: Root-Only Passphrase File (`loopback` Mode)

When a scheduled Linux job must decrypt without a human at the keyboard, configure **loopback pinentry** so GPG accepts the passphrase from a locked-down file instead of popping up a graphical dialog.

1. Allow loopback mode once in `~/.gnupg/gpg-agent.conf` (for the user running the job) and restart the agent:

    ```ini
    allow-loopback-pinentry
    ```

    ```bash
    gpgconf --kill gpg-agent
    ```

2. Create a **`root`-only (`0600` permissions)** passphrase file—making sure to use **`echo -n`** so no trailing newline character gets added:

    ```bash
    sudo install -m 600 -o root -g root /dev/null /etc/gpg-passphrase
    echo -n 'YOUR_PASSPHRASE' | sudo tee /etc/gpg-passphrase >/dev/null
    ```

    *(Why does `echo -n` matter? Because GPG reads every byte in the file literally—an accidental newline at the end becomes part of the passphrase and causes `"Bad passphrase"` errors!)*

3. Decrypt unattended in your script:

    ```bash
    gpg --batch --yes --pinentry-mode loopback \
        --passphrase-file /etc/gpg-passphrase \
        -o file.txt -d file.txt.gpg
    ```

> **Never Use `--passphrase 'secret'` Directly on the Command Line!** Anything typed in command-line arguments is visible to **every user on the server** in `ps aux` / `/proc/<pid>/cmdline` and gets saved in plain text inside `.bash_history`.

### 11.3 Unattended Decryption Option 2 (Best): Fetch at Runtime From Cloud Vault (`--passphrase-fd 0`)

Even better than `/etc/gpg-passphrase` on disk is **storing zero passphrase files on disk at all**! If your restore-test VM runs in Azure (with Managed Identity), AWS (IAM Role + Secrets Manager), or GCP (Service Account + Secret Manager), fetch the secret straight into memory at runtime.

Here is a complete **Azure Key Vault + Managed Identity** setup:

```bash
# One-time setup: create Key Vault with RBAC and store the GPG passphrase secret
az keyvault create \
  --name jurnyon-kv \
  --resource-group JurnyOn_rg_group \
  --location northeurope \
  --enable-rbac-authorization true

az keyvault secret set \
  --vault-name jurnyon-kv \
  --name gpg-passphrase \
  --value 'YOUR_PASSPHRASE'
```

Grant your restore VM's Managed Identity the **Key Vault Secrets User** role on `jurnyon-kv`. Then, inside your restore script, pipe the secret straight into GPG's standard input (`--passphrase-fd 0`):

```bash
az login --identity --output none

az keyvault secret show --vault-name jurnyon-kv --name gpg-passphrase --query value -o tsv \
  | gpg --batch --yes --pinentry-mode loopback --passphrase-fd 0 \
        -o restored.archive.gz -d backup.archive.gz.gpg
```

`--passphrase-fd 0` tells GPG to read the passphrase from file descriptor `0` (standard input). The passphrase flows strictly through an in-memory pipe—it **never touches the hard drive, shell history, or `ps` process list**!

### 11.4 Unattended Decryption Option 3: `systemd` Service `LoadCredential`

If you run your restore check via a `systemd` service unit on modern Linux, use `LoadCredential=` so `systemd` mounts the secret into a private, RAM-backed tmpfs directory visible *only* to that service process:

```ini
[Service]
Type=oneshot
LoadCredential=gpg-pass:/etc/gpg-passphrase
ExecStart=/usr/local/bin/restore-test.sh
```

Inside `/usr/local/bin/restore-test.sh`, pass `--passphrase-file "$CREDENTIALS_DIRECTORY/gpg-pass"` to `gpg`. As soon as the job finishes, `systemd` unmounts and wipes `$CREDENTIALS_DIRECTORY` automatically.

### 11.5 What About Automating Symmetric (Password-Only) Encryption?

You *can* automate symmetric encryption with a passphrase file:

```bash
gpg --batch --yes --pinentry-mode loopback \
    --passphrase-file /etc/gpg-passphrase \
    --symmetric --cipher-algo AES256 \
    -o file.gpg file.txt
```

However, **avoid symmetric encryption for server backups**: because symmetric mode uses the exact same secret password to *both* encrypt and decrypt, the server must hold the master secret that unlocks every backup it has ever created. Always prefer **public-key encryption** for backups.

### 11.6 Passphrase Mistakes to Avoid & Recommended Production Architecture

| Never Do This | Why It Is Dangerous |
| :--- | :--- |
| Pass `--passphrase 'secret'` on the CLI | Exposed live in `ps aux` to other users and recorded in shell history |
| Put the passphrase in an environment variable | Leaks easily into crash dumps, `/proc/<pid>/environ`, child processes, and debug logs |
| Commit a passphrase into Git or hardcode in `.sh` | Permanent secret exposure in version history forever |
| Keep private key + passphrase on the backup server | A single server compromise hands attackers both your database and all past backups |
| Use a private key with **no passphrase** on a server | Anyone who reads `~/.gnupg` can decrypt everything immediately |

#### Recommended Real-World Setup
1. **Production / Backup Servers:** Public key *only*, encrypt-only. Zero private keys, zero passphrases.
2. **Your Private Key:** Stored on your personal workstation (with `gpg-agent` caching for convenience) + an offline encrypted backup (`private-key-backup.asc` + `revoke.asc`).
3. **Your Passphrase:** Saved in your personal password manager (and in Azure Key Vault / Cloud Secret Manager *only* if an isolated restore-test VM needs unattended decryption).
4. **Restores:** Run on a clean, trusted machine—fetching the passphrase from Key Vault into `--passphrase-fd 0` on demand.

---

## 12. Troubleshooting Common GPG Errors

| Error Message / Symptom | What Caused It & How to Fix It |
| :--- | :--- |
| `gpg: ... skipped: No public key` | You tried to encrypt to someone (or verify their signature) without importing their public key first. Run `gpg --import their-public.asc`. |
| `gpg: decryption failed: No secret key` | The `.gpg`/`.asc` file was encrypted to a public key whose matching **private key** is not on your machine (for example, you encrypted a file only to Alice and tried to decrypt it yourself!). |
| `gpg: encryption failed: Unusable public key` | The recipient's key (or encryption subkey!) has **expired** or been **revoked**. Ask them to extend their key and send you a fresh `--export` public key. |
| `gpg: ... Inappropriate ioctl for device` *(or no passphrase prompt over SSH)* | GPG doesn't know which terminal (`tty`) to draw the password prompt on. Run `export GPG_TTY=$(tty)` and add it to `~/.bashrc`. |
| `WARNING: This key is not certified with a trusted signature!` | The signature math is valid (`Good signature`), you just haven't told GPG you verified the owner's fingerprint yet. Confirm their fingerprint out of band, then run `gpg --edit-key <email>` -> `lsign` -> `save`. |
| `gpg: BAD signature from "..."` | **Stop!** Either the downloaded file was modified/corrupted (even by 1 newline), or you matched the wrong `.asc` file with the wrong archive. Re-download and check again. |
| `gpg-agent` hangs or ignores config changes | Restart the background agent cleanly with `gpgconf --kill gpg-agent`. |
| Script hangs waiting for interactive prompts in `cron` | For encryption: add `--batch --yes --trust-model always`. For unattended decryption: add `--batch --yes --pinentry-mode loopback --passphrase-fd 0` (plus `allow-loopback-pinentry` in `gpg-agent.conf`). |

---

## Quick Reference Cheat Sheet

```bash
# --- 1. CREATE & BACK UP KEYS ---
gpg --quick-generate-key "Name <mail@example.com>" default default 2y   # Create modern Ed25519/cv25519 key pair
gpg --list-keys                                                         # List public keys
gpg --list-secret-keys                                                  # List your private keys
gpg --fingerprint mail@example.com                                      # Show 40-char fingerprint
gpg -a --export-secret-keys mail@example.com > private-backup.asc       # Back up private key (KEEP OFFLINE!)
gpg --gen-revoke mail@example.com > revoke.asc                          # Create emergency revocation cert

# --- 2. SHARE & IMPORT PUBLIC KEYS ---
gpg -a --export mail@example.com > public.asc                           # Export your shareable public key
gpg --import their-public.asc                                           # Import someone else's public key
gpg --edit-key alice@example.com                                        # Verify & sign locally: lsign -> save

# --- 3. ENCRYPT & DECRYPT ---
gpg -e -r mail@example.com file.txt                                     # Encrypt to binary file.txt.gpg
gpg -a -e -r mail@example.com file.txt                                  # Encrypt to pasteable text file.txt.asc
gpg -a -e -r alice@example.com -r mail@example.com file.txt             # Encrypt so BOTH Alice and you can open
tar czf - mydir/ | gpg -e -r mail@example.com -o mydir.tar.gz.gpg       # Encrypt a whole folder
gpg -c --cipher-algo AES256 file.txt                                    # Password-only (symmetric) encrypt
gpg -o file.txt -d file.txt.gpg                                         # Decrypt back to a file
gpg -d file.txt.asc                                                     # Decrypt and print to terminal
gpg -d mydir.tar.gz.gpg | tar xz                                        # Decrypt and unpack a folder

# --- 4. SIGN & VERIFY ---
gpg -a --detach-sign release.zip                                        # Detached text signature (release.zip.asc)
gpg --clearsign note.txt                                                # Readable text with signature attached
gpg -a -s -e -u mail@example.com -r alice@example.com data.zip          # Sign + encrypt together in one step
gpg --verify release.zip.asc release.zip                                # Verify detached signature

# --- 5. MAINTAIN KEYS ---
gpg --passwd mail@example.com                                           # Change private key passphrase
gpg --quick-set-expire <FINGERPRINT> 2y                                 # Extend primary key expiry
gpg --quick-set-expire <FINGERPRINT> 2y '*'                             # Extend all subkeys expiry (re-export pubkey after!)
```
