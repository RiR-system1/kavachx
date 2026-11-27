<div align="center">

<pre>
 ██╗  ██╗ █████╗ ██╗   ██╗ █████╗  ██████╗██╗  ██╗██╗  ██╗
 ██║ ██╔╝██╔══██╗██║   ██║██╔══██╗██╔════╝██║  ██║╚██╗██╔╝
 █████╔╝ ███████║██║   ██║███████║██║     ███████║ ╚███╔╝ 
 ██╔═██╗ ██╔══██║╚██╗ ██╔╝██╔══██║██║     ██╔══██║ ██╔██╗ 
 ██║  ██╗██║  ██║ ╚████╔╝ ██║  ██║╚██████╗██║  ██║██╔╝ ██╗
 ╚═╝  ╚═╝╚═╝  ╚═╝  ╚═══╝  ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝
</pre>

# 🛡️ KavachX — RIR Secure Vault System

### *Lock it. Organize it. Control it. — 32 tools, one terminal.*

<br>

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Termux-1f425f?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-32-brightgreen?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-blueviolet?style=for-the-badge)
![Mobile](https://img.shields.io/badge/Mobile-Optimized-ff69b4?style=for-the-badge&logo=android&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

<br>

**[✨ Features](#-features)** •
**[📥 Installation](#-installation)** •
**[🚀 Usage](#-usage)** •
**[🧰 Tool Reference](#-complete-tool-reference)** •
**[🔐 How Encryption Works](#-how-the-vault-works)** •
**[⚠️ Security Notice](#️-important-security-notice)** •
**[🇧🇩 বাংলা](#-বাংলায়-সংক্ষেপে)**

</div>

---

## 📖 Table of Contents

- [🌟 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🖼️ Preview](#️-preview)
- [📥 Installation](#-installation)
- [📱 Running on Android (Termux)](#-running-on-android-termux)
- [🚀 Usage](#-usage)
- [🧰 Complete Tool Reference](#-complete-tool-reference)
- [🔐 How the Vault Works](#-how-the-vault-works)
- [⚠️ Important Security Notice](#️-important-security-notice)
- [💡 Real-World Examples](#-real-world-examples)
- [🖥️ Platform Compatibility](#️-platform-compatibility)
- [🗂️ Project Structure](#️-project-structure)
- [❓ FAQ](#-faq)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [🗺️ Roadmap](#️-roadmap)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)
- [🇧🇩 বাংলায় সংক্ষেপে](#-বাংলায়-সংক্ষেপে)

---

## 🌟 About the Project

**KavachX** (*Kavach* = "shield" / "armor" in Bengali & Sanskrit) is an all-in-one, **terminal-based file vault and utility toolkit** written in pure Python.

It combines two things in a single script:

1. 🔒 **A password-protected vault** — pack an entire folder into one locked file and restore it later with your password.
2. 🛠️ **30 everyday file & system utilities** — shredding, duplicate finding, batch renaming, backups, hashing, splitting, organizing, monitoring, and more.

> 💎 **No installation headaches.** KavachX uses only Python's standard library. No `pip install`, no virtual environments, no internet connection required.

### 🎯 Why KavachX?

| 😩 The Problem | ✅ The KavachX Way |
|---|---|
| Too many separate tools for simple file jobs | **One script, 32 tools** |
| Heavy apps that need installation | **Single `.py` file, zero dependencies** |
| Desktop-only utilities | **Works on phones too (Termux)** |
| Confusing command-line flags | **Clean numbered menu — just type a number** |
| Boring black-and-white terminals | **Colorful, emoji-rich interface** |

---

## ✨ Features

### 🔒 Core Vault
- 📦 **Lock an entire folder** into a single encrypted file
- 🔓 **Unlock** it anywhere with the right password
- 🗜️ Automatic **ZIP compression** before locking (smaller vaults)
- 📂 Preserves your **full folder structure**
- 💾 Choose a **full path or just a filename** for the output

### 🛠️ 30 Utility Tools

| Category | Tools |
|---|---|
| 🗑️ **Cleanup & Deletion** | File Shredder • Empty Folder Cleaner • Duplicate Finder |
| 📊 **Analysis** | Folder Size • File Type Counter • Large File Finder • File Age Monitor |
| 🗂️ **Organization** | Batch Rename • Organize by Extension |
| 💾 **Backup & Compare** | Timestamp Backup • Restore Backup • Compare Two Folders |
| 🔏 **Hashing & Integrity** | Folder MD5 Checksum • File Hash (MD5 / SHA-256) |
| ✂️ **File Manipulation** | Split File • Merge File Parts |
| 🔐 **Text & Passwords** | Random Password Generator • Encrypt Text • Decrypt Text |
| 🔗 **Links & Permissions** | Create Symlink • Find Broken Symlinks • Change Permissions • Hide/Unhide |
| 🖥️ **System** | System Info • Disk Usage • Live Folder Monitor |
| 📦 **Archives** | Password ZIP Creator • Password ZIP Extractor |

### 🎨 Interface
- 🌈 **Color-coded** menus, headers, and messages (ANSI colors)
- ✅ / ❌ / ℹ️ **Clear status messages** for every action
- 🔁 **Auto-refreshing screen** after each operation
- 📱 **Mobile-friendly** layout that fits narrow screens
- 🧭 **Beginner-friendly** — every prompt tells you what to type

---

## 🖼️ Preview

```text
==================================================
  ██████  ██ ███████ ███████
  ██   ██ ██ ██      ██
  ██████  ██ █████   █████
  ██   ██ ██ ██      ██
  ██   ██ ██ ███████ ███████
==================================================
     RIR - Secure Vault System v3.0
    32 Features | Mobile Optimized
==================================================

┌──────────────────────────────────────────────┐
│  🔒 CORE VAULT (Original 2 Features)        │
├──────────────────────────────────────────────┤
│  1. Lock Folder (Encrypt)                    │
│  2. Unlock File (Decrypt)                    │
├──────────────────────────────────────────────┤
│  🛠️  NEW 30 UTILITY TOOLS                    │
├──────────────────────────────────────────────┤
│  3.  File Shredder (Secure Delete)           │
│  4.  Duplicate File Finder                   │
│  5.  Batch Rename Files                      │
│  ...                                         │
│  32. Exit / Close Tool                       │
└──────────────────────────────────────────────┘

🎯 Select option (1-32):
```

> 📸 *Tip: replace this block with a real screenshot — see [Contributing](#-contributing).*

---

## 📥 Installation

### ✅ Requirements

| Requirement | Details |
|---|---|
| 🐍 **Python** | Version **3.8 or newer** |
| 📦 **Packages** | **None** — standard library only |
| 💻 **Terminal** | Any terminal with ANSI color support |

### 🔧 Step-by-Step

**1️⃣ Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/KavachX.git
```

**2️⃣ Enter the folder**
```bash
cd KavachX
```

**3️⃣ Run it**
```bash
python piklok.py
```

> 🐧 On Linux / macOS / Termux you may need `python3` instead of `python`.

### 📥 Or download directly
1. Click the green **Code** button on GitHub
2. Choose **Download ZIP**
3. Extract and run `python piklok.py`

---

## 📱 Running on Android (Termux)

KavachX is designed to work great on phones.

```bash
# 1. Update packages
pkg update && pkg upgrade -y

# 2. Install Python and Git
pkg install python git -y

# 3. Allow access to phone storage (needed for /sdcard paths)
termux-setup-storage

# 4. Get the tool
git clone https://github.com/YOUR_USERNAME/KavachX.git
cd KavachX

# 5. Launch!
python piklok.py
```

**📂 Handy Android paths**

| Location | Path |
|---|---|
| Internal storage | `/sdcard/` |
| Downloads | `/sdcard/Download/` |
| Pictures | `/sdcard/Pictures/` |
| DCIM (camera) | `/sdcard/DCIM/` |

---

## 🚀 Usage

1. **Start** the tool: `python piklok.py`
2. **Type a number** (1–32) from the menu and press **Enter**
3. **Answer the prompts** (folder path, password, etc.)
4. Read the **result message**
5. Press **Enter** to return to the menu
6. Type **32** to exit

### ⚡ Quick Start: Lock a Folder in 30 Seconds

```text
🎯 Select option (1-32): 1
📁 Enter folder path: /sdcard/MyPrivateStuff
💾 Output filename (e.g., vault.enc or /sdcard/vault.enc): /sdcard/vault.enc
🔑 Password: ********
ℹ️  Processing... Please wait.
✅ Folder locked! File saved at: /sdcard/vault.enc
```

### 🔓 Restore It Later

```text
🎯 Select option (1-32): 2
📁 Enter locked file path: /sdcard/vault.enc
📂 Output folder: /sdcard/Restored
🔑 Password: ********
ℹ️  Decrypting... Please wait.
✅ Unlocked! Files restored to: /sdcard/Restored
```

---

## 🧰 Complete Tool Reference

### 🔒 Core Vault

#### `1` — Lock Folder (Encrypt)
Compresses a folder into a ZIP in memory, encrypts it with your password, and writes a single vault file.
- **Asks for:** folder path • output filename • password
- **Output:** one encrypted file (e.g. `vault.enc`)
- **Note:** if you give only a filename, it is saved in the current directory.

#### `2` — Unlock File (Decrypt)
Decrypts a vault file and extracts the original folder contents.
- **Asks for:** vault file path • output folder • password
- **Output:** your original files and folder structure
- **Note:** a wrong password shows *"Wrong password or corrupted file!"*

---

### 🗑️ Cleanup & Deletion

#### `3` — File Shredder (Secure Delete)
Overwrites a file with random bytes, then deletes it. Folders are removed recursively.
- **Safety:** you must type **`YES`** (uppercase) to confirm.
- ⚠️ **Cannot be undone.**
- ℹ️ Overwriting is a best-effort measure — see [Security Notice](#️-important-security-notice).

#### `4` — Duplicate File Finder
Scans a folder recursively and finds files with identical content using MD5 hashes.
- **Output:** pairs of duplicate files, or "No duplicates found."

#### `8` — Empty Folder Cleaner
Walks the tree bottom-up and removes every empty directory.
- **Output:** number of folders removed.

---

### 📊 Analysis

#### `6` — Folder Size Analyzer
Calculates the total size of a folder (including subfolders) in **MB**.

#### `7` — File Type Counter
Counts files by extension and lists them from most to least common.
```text
  .jpg: 124 files
  .pdf: 31 files
  .txt: 12 files
  No Extension: 3 files
```

#### `9` — Large File Finder (>100MB)
Lists every file larger than **100 MB** with its size — perfect for freeing up space.

#### `29` — File Age Monitor (Older than 30 days)
Shows files **not modified in the last 30 days** with their last-modified date.

---

### 🗂️ Organization

#### `5` — Batch Rename Files
Renames every file in a folder to `prefix_1.ext`, `prefix_2.ext`, …
- **Asks for:** folder • prefix • extension (e.g. `.jpg`)
- ⚠️ Applies to **all files** in the folder and sets them all to the extension you type.

#### `10` — File Organizer by Extension
Creates a subfolder per extension (`jpg/`, `pdf/`, `mp4/` …) and moves files into them. Files with no extension go to `no_ext/`.

#### `11` — Create Dummy Files (Test)
Generates random-data test files named `dummy_0.txt`, `dummy_1.txt`, …
- **Asks for:** folder • number of files • size in KB each

---

### 💾 Backup & Compare

#### `12` — Calculate Folder Checksum (MD5)
Produces one MD5 fingerprint for the contents of a whole folder — handy for checking whether anything changed.

#### `13` — Compare Two Folders
Shows files that exist only in Folder 1, only in Folder 2, or reports that the structures are identical.

#### `14` — Backup Folder with Timestamp
Copies a folder to `backup_YYYYMMDD_HHMMSS` in the current directory.

#### `15` — Restore Backup
Copies a backup folder to a destination you choose. The destination must not already exist.

---

### 🔗 Links, Visibility & Permissions

#### `16` — Hide/Unhide Files (Windows)
Toggles the Windows *hidden* attribute using `attrib`.
- Type `h` to hide, `u` to unhide.
- 🪟 **Windows only.**

#### `17` — File Permission Changer (Linux/Mac)
Changes permissions using octal notation (e.g. `755`, `644`).
- 🐧 **Linux / macOS / Termux.**

#### `18` — Create Symbolic Link
Creates a symlink pointing to a target file or folder.
- 💡 On Windows this may need administrator rights or Developer Mode.

#### `19` — Find Broken Symlinks
Scans a folder for symlinks whose targets no longer exist.

---

### 👀 Monitoring

#### `20` — Monitor Folder Changes (Simple)
Checks a folder every **5 seconds** and prints files that were added, modified, or removed. Stop with **Ctrl + C**.
```text
  ➕ Added/Modified: /sdcard/Downloads/report.pdf
  ➖ Removed: /sdcard/Downloads/old.zip
```

---

### 🔐 Hashing, Passwords & Text

#### `21` — Generate Random Password
Builds a password from letters, digits, and punctuation using Python's cryptographically secure `secrets` module.
- **Asks for:** length (e.g. `20`)

#### `22` — Hash File (SHA256/MD5)
Computes a file's checksum in chunks, so even huge files are handled safely.
- Type `md5` or `sha256` (anything else defaults to SHA-256).

#### `25` — Encrypt Text (Clipboard Ready)
Encrypts a message with a password and prints a **Base64 string** you can paste into any chat or note.

#### `26` — Decrypt Text
Pastes the Base64 string + password to recover the original message.

---

### ✂️ Split & Merge

#### `23` — Split File into Parts
Cuts a large file into parts of a size you choose (in MB): `file.ext.part1`, `file.ext.part2`, …

#### `24` — Merge File Parts
Joins the parts back together into `<base>_merged`.
- Enter the base filename **without** `.partN`.
- Rename the merged file back to the original extension afterwards.

---

### 🖥️ System

#### `27` — System Info Display
Shows OS, machine type, processor, and Python version.

#### `28` — Disk Usage Report
Shows total, used, and free space (in GB) for the root filesystem.

---

### 📦 Password ZIP

#### `30` — Create ZIP with Password
Packs a folder into an archive and encrypts it with your password.

#### `31` — Extract ZIP with Password
Decrypts and extracts an archive created with option 30.

> ℹ️ Archives from option 30 are **KavachX-format** files. Open them with option 31, not WinRAR / 7-Zip.

---

### 🚪 Exit

#### `32` — Exit / Close Tool
Safely closes the program.

---

## 🔐 How the Vault Works

```text
 ┌────────────┐    ┌──────────────┐    ┌───────────────┐    ┌──────────────┐
 │   Folder   │ ─▶ │  ZIP (in     │ ─▶ │  Encrypt with │ ─▶ │  Single      │
 │ + files    │    │  memory)     │    │  password key │    │  vault file  │
 └────────────┘    └──────────────┘    └───────────────┘    └──────────────┘
```

1. **Collect** — every file in the folder is added to a ZIP *in memory* (nothing temporary is written to disk).
2. **Derive a key** — your password is run through **16 rounds of SHA-512**, producing a **1,024-byte key**.
3. **Encrypt** — the key is combined with the data using an **XOR operation**.
4. **Save** — the result is written as one file.

Decryption simply reverses the process with the same password.

### 🔑 Key Generation (simplified)

```python
key = b""
current_hash = sha512(password)
for i in range(16):
    current_hash = sha512(current_hash + str(i))
    key += current_hash          # 16 × 64 bytes = 1024 bytes
```

---

## ⚠️ Important Security Notice

KavachX is a **convenience and learning project**. Please read this before trusting it with sensitive data.

| Topic | Reality |
|---|---|
| 🔐 **Encryption type** | A custom SHA-512 key combined with **XOR**. It is **not** AES / ChaCha20 and has **not** been professionally audited. |
| 🔁 **Key reuse** | The 1,024-byte key repeats across larger files, which weakens protection for big vaults. |
| 🛡️ **Integrity checks** | There is **no authentication tag** — a modified vault may fail to open, or open incorrectly, without a clear warning. |
| 🔑 **Password strength** | Your password is the only secret. Use something **long and unique** (a random one from option 21 is ideal). |
| 🔑 **Password recovery** | **Impossible.** Forget it and the data is gone. |
| 🗑️ **File Shredder** | Overwrites once with random data. On **SSDs, flash storage, phones, and journaling / copy-on-write filesystems**, old copies may remain. |
| 📦 **Password ZIP** | Uses KavachX's own format, **not** standard ZipCrypto/AES-ZIP. |
| 🧠 **Memory use** | The vault loads data into RAM, so very large folders need enough free memory. |

### ✅ Good use cases
- Keeping personal files away from casual snooping
- Sharing a folder as one tidy locked file
- Learning how file packaging and encryption concepts work
- Everyday file management and cleanup

### 🚫 Not recommended for
- Banking data, government IDs, or highly confidential business files
- Protection against well-funded or expert attackers
- Any situation where legal or compliance-grade encryption is required

> 💬 For truly sensitive data, use a vetted tool such as **VeraCrypt**, **age**, **GPG**, or **7-Zip with AES-256**.

### 🛡️ Best Practices
- ✔️ Keep **a backup** of anything important *before* locking or shredding
- ✔️ Test unlocking a vault **before** deleting the original folder
- ✔️ Use passwords of **16+ characters**
- ✔️ Store your password in a trusted password manager
- ✔️ Never share vault files and passwords through the same channel

---

## 💡 Real-World Examples

### 📸 Protect a Private Photo Folder
```text
Option 1 → /sdcard/DCIM/Private → /sdcard/photos.vault → strong password
Then (after testing unlock) delete the original folder.
```

### 🧹 Clean Up a Messy Downloads Folder
```text
Option 4  → find duplicates
Option 9  → find files over 100MB
Option 10 → organize everything by extension
Option 8  → remove leftover empty folders
```

### 💾 Weekly Backup Routine
```text
Option 14 → backup_20260101_120000 created
Option 12 → checksum the original
Option 12 → checksum the backup (the two should match)
```

### ✂️ Send a Huge File Through a Size-Limited App
```text
Option 23 → split video.mp4 into 20 MB parts
(send the parts)
Option 24 → merge on the receiving end
```

### 💬 Send a Secret Message
```text
Option 25 → encrypt "Meet at 6pm" with a password
Paste the Base64 text into any chat.
Friend uses Option 26 with the same password.
```

---

## 🖥️ Platform Compatibility

| Feature | 🪟 Windows | 🐧 Linux | 🍎 macOS | 🤖 Termux |
|---|:---:|:---:|:---:|:---:|
| Vault (1–2) | ✅ | ✅ | ✅ | ✅ |
| Core utilities (3–15, 20, 22–24, 29) | ✅ | ✅ | ✅ | ✅ |
| Hide/Unhide (16) | ✅ | ❌ | ❌ | ❌ |
| Permissions (17) | ⚠️ limited | ✅ | ✅ | ✅ |
| Symlinks (18–19) | ⚠️ needs rights | ✅ | ✅ | ✅ |
| Text tools (21, 25, 26) | ✅ | ✅ | ✅ | ✅ |
| System info / disk (27–28) | ✅ | ✅ | ✅ | ✅ |
| Password ZIP (30–31) | ✅ | ✅ | ✅ | ✅ |

---

## 🗂️ Project Structure

```text
KavachX/
├── 📄 piklok.py     # The complete tool (all 32 features)
├── 📘 README.md     # You are here
└── 📜 LICENSE       # License file (add one!)
```

**Inside `piklok.py`:**

```text
piklok.py
├── Security Engine      → key generation + XOR crypt
├── UI Design System     → logo, menu, headers, messages
├── Core Features        → lock_folder(), unlock_file()
├── Utility Features     → 30 tool functions
└── main()               → menu loop
```

---

## ❓ FAQ

<details>
<summary><b>🔸 Do I need to install anything?</b></summary>
<br>
No. Only Python 3.8+ is required. The script uses nothing but the standard library.
</details>

<details>
<summary><b>🔸 I forgot my vault password. Can you recover it?</b></summary>
<br>
No. Passwords are never stored anywhere, so there is no recovery option. Keep it safe!
</details>

<details>
<summary><b>🔸 Does locking a folder delete the original?</b></summary>
<br>
No. The original folder stays untouched. Delete it yourself after confirming the vault unlocks correctly.
</details>

<details>
<summary><b>🔸 Can I open a vault with WinRAR / 7-Zip?</b></summary>
<br>
No. A vault is encrypted data, not a standard archive. Use option 2 of KavachX.
</details>

<details>
<summary><b>🔸 Why are the colors broken on Windows?</b></summary>
<br>
Use <b>Windows Terminal</b> or <b>PowerShell 7</b>. The old classic console may not render ANSI colors properly.
</details>

<details>
<summary><b>🔸 Can I use it on iPhone?</b></summary>
<br>
Yes, through apps like <b>a-Shell</b> or <b>Pythonista</b>, though paths and permissions differ from Android.
</details>

<details>
<summary><b>🔸 Is it safe to shred files?</b></summary>
<br>
It is permanent — double-check the path. On SSDs and phones, overwriting cannot guarantee that every trace is gone.
</details>

---

## 🛠️ Troubleshooting

| ❗ Problem | 💡 Solution |
|---|---|
| `python: command not found` | Use `python3 piklok.py` |
| `Wrong password or corrupted file!` | Check capitalization and spaces in the password; make sure the file is not damaged |
| `Folder not found!` | Verify the path; on Android use `/sdcard/...` and run `termux-setup-storage` |
| `Permission denied` | Pick a folder you own, or on Linux use `chmod` / `sudo` carefully |
| Weird symbols instead of colors | Use a modern terminal with ANSI support |
| `FileExistsError` on Restore | The destination folder already exists — choose a new name |
| Symlink creation fails (Windows) | Run as administrator or enable Developer Mode |
| Out-of-memory error on big vaults | Lock smaller folders, or split the data first |

---

## 🗺️ Roadmap

- [ ] 🔒 Upgrade encryption to a standard authenticated cipher (AES-GCM / ChaCha20-Poly1305)
- [ ] 🧂 Add a random **salt** and a proper password-hashing function (PBKDF2 / scrypt / Argon2)
- [ ] 📊 Progress bars for large operations
- [ ] 🧪 Dry-run / preview mode for rename, organize, and shred
- [ ] 📝 Optional activity log file
- [ ] 🌐 Multi-language menus (English / বাংলা)
- [ ] 🖱️ Optional GUI version
- [ ] 📦 `pip install kavachx` packaging
- [ ] ✅ Unit tests

---

## 🤝 Contributing

Contributions are welcome! 🎉

1. 🍴 **Fork** the repository
2. 🌿 Create a branch: `git checkout -b feature/amazing-idea`
3. ✍️ Commit: `git commit -m "Add amazing idea"`
4. 📤 Push: `git push origin feature/amazing-idea`
5. 🔀 Open a **Pull Request**

**Ideas that would help:**
- 📸 Real screenshots for this README
- 🐛 Bug reports with steps to reproduce
- 🔐 Security improvements
- 🌍 Translations

---

## 📜 License

Distributed under the **MIT License**. Add a `LICENSE` file to your repository (GitHub can generate one: *Add file → Create new file → name it `LICENSE`* and choose a template).

---

## ⚖️ Disclaimer

This software is provided **"as is"**, without warranty of any kind. The author is **not responsible** for data loss, forgotten passwords, accidental deletions, or any other damage resulting from its use. **Always keep backups.**

---

## 🇧🇩 বাংলায় সংক্ষেপে

**KavachX** হলো একটি অল-ইন-ওয়ান টার্মিনাল টুল, যেটা পাইথনে লেখা এবং **কোনো এক্সট্রা লাইব্রেরি ছাড়াই** চলে।

**কী কী করা যায়?**
- 🔒 পুরো ফোল্ডারকে পাসওয়ার্ড দিয়ে **একটা ফাইলে লক** করা, আবার আনলক করা
- 🗑️ ফাইল **শ্রেডার** দিয়ে স্থায়ীভাবে মুছে ফেলা
- 🔍 **ডুপ্লিকেট ফাইল** খুঁজে বের করা
- ✏️ একসাথে অনেক ফাইলের **নাম পরিবর্তন**
- 💾 টাইমস্ট্যাম্পসহ **ব্যাকআপ** ও রিস্টোর
- ✂️ বড় ফাইল **ভাগ** করা ও আবার জোড়া লাগানো
- 🔐 র‍্যান্ডম **পাসওয়ার্ড জেনারেট** এবং টেক্সট এনক্রিপ্ট/ডিক্রিপ্ট
- 🖥️ সিস্টেম ইনফো, ডিস্ক ইউজেজ, ফোল্ডার মনিটর — আরও অনেক কিছু

**কীভাবে চালাবেন?**
```bash
git clone https://github.com/YOUR_USERNAME/KavachX.git
cd KavachX
python piklok.py
```

**📱 মোবাইলে (Termux):**
```bash
pkg install python git -y
termux-setup-storage
python piklok.py
```

**⚠️ গুরুত্বপূর্ণ কথা:**
- পাসওয়ার্ড ভুলে গেলে ডাটা ফেরত পাওয়ার কোনো উপায় নেই।
- এটা দৈনন্দিন ব্যবহারের জন্য ভালো, কিন্তু **অতি স্পর্শকাতর তথ্যের** জন্য VeraCrypt বা 7-Zip (AES-256) এর মতো প্রমাণিত টুল ব্যবহার করুন।
- আসল ফোল্ডার ডিলিট করার আগে **আনলক করে টেস্ট** করে নিন।

---

<div align="center">

### ⭐ If you find KavachX useful, please give it a star!

**Made with ❤️ and Python**

*Stay organized. Stay protected.* 🛡️

<br>

[⬆ Back to top](#️-kavachx--rir-secure-vault-system)

</div>
