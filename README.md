# Vigenère Studio Pro

An in-browser lab for the classic Vigenère cipher — complete with live encryption, decryption, key visualization, ciphertext-only cracking, and spreadsheet batch tools.

All crypto happens client-side in JavaScript. No servers, no uploads.

---

## Features

### 🔐 Text Encrypt / Decrypt

**Encrypt tab**

- Enter a plaintext message and a key (letters A–Z).
- Produces classic Vigenère ciphertext while preserving spaces and punctuation.
- Includes a **Key Alignment Visualizer** to show how the repeating key lines up with each plaintext character and produces the ciphertext.
- One-click:
  - Copy ciphertext
  - Create a shareable challenge bundle
  - Send ciphertext directly to the Decrypt tab

**Decrypt tab**

- Paste ciphertext and enter the key used to encrypt.
- Recovers the original message using standard Vigenère decryption.
- One-click:
  - Copy plaintext
  - Send ciphertext to the Crack tab

Along the way you’re implicitly working with terms like:

- **Plaintext** – the original message.
- **Ciphertext** – the encrypted output.
- **Key** – the repeating secret that controls the shifts.
- **Polyalphabetic substitution** – using multiple alphabets instead of one fixed substitution.

---

## 📊 Sheets: Batch Encryption & Decryption

The **Sheets** tab lets you apply the Vigenère cipher to spreadsheet data.

Supported formats:

- `.csv`, `.xls`, `.xlsx`, `.xlsm` (via [SheetJS](https://sheetjs.com/))

Workflow:

1. Upload your file.
2. Choose whether the first row is a **header row** (kept as-is).
3. Select **Encrypt** or **Decrypt** mode.
4. Enter the Vigenère **key** (letters only).
5. Select which **columns** to transform:
   - Columns are labeled both by letter (`A`, `B`, `C`, …) and header (if present).
6. Run the batch transform.
7. Download the result:
   - CSV in → CSV out
   - Excel in → Excel out

Details:

- Only selected columns are transformed.
- Non-letter characters in cells are preserved; letters follow the same rules as the text tools.
- All processing is in-browser — suitable for demos, workshops, and local workflows.

If you’ve been thinking “I want to run this cipher over specific fields in bulk,” that’s **column-level batch Vigenère**.

---

## 🧪 Crack: Ciphertext-Only Attack Demo

The **Crack** tab demonstrates how historical Vigenère ciphers can be broken.

Given only ciphertext (a **ciphertext-only attack**):

1. Cleans to A–Z and tests candidate **key lengths** using the **Index of Coincidence (IC)**.
2. For each candidate length, splits into columns by position.
3. For each column:
   - Tries all 26 shifts.
   - Scores with a **chi-squared test** against English letter frequencies.
4. Reconstructs a candidate key and decrypts.
5. Shows:
   - Guessed key
   - Heuristic score
   - Decrypted preview

Buttons let you:

- Copy the guessed key.
- Send the guessed key + ciphertext straight into the Decrypt tab.

Use this tab to introduce/learn terms like:

- **Index of Coincidence (IC)**
- **Chi-squared scoring**
- **Key length estimation**
- **Frequency analysis**

---

## 🎓 Learn Tab

A built-in guide that:

- Explains how the Vigenère cipher works conceptually.
- Gives historical context (Vigenère, Kasiski, Babbage).
- Walks through why it was seen as “indecipherable”.
- Shows how modern analysis reliably breaks repeating-key schemes.
- Suggests exercises:
  - Building puzzles
  - Comparing short vs long keys
  - Contrasting Vigenère with one-time pads and modern ciphers

It’s written for visitors, not developers, making the repo instantly demo-ready for students, clients, or teammates.

---

## 🏗 Implementation Notes

- **Single-file app**: `index.html` (HTML + CSS + JS).
- **No build step required**.
- **Dependencies**:
  - [SheetJS `xlsx`](https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js) via CDN for spreadsheet parsing and export.
- **All logic is client-side**:
  - Text encryption/decryption
  - Cracking heuristics
  - Spreadsheet transformations

To run locally:

```bash
# Option 1: open directly
open index.html

# Option 2: simple static server
python -m http.server 8000
# then visit http://localhost:8000
