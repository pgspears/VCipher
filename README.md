# Vigenère Studio Pro

An in-browser lab for the classic Vigenère cipher — with live encryption/decryption, key visualization, ciphertext-only cracking, and spreadsheet batch tools.

Use it to:

- Learn how the Vigenère cipher works.
- See how classical cryptanalysis breaks it.
- Explore why long keys help (and where they still fall short).
- Apply it to text and spreadsheets for demos, puzzles, and teaching.

All operations run client-side in your browser. No data is uploaded to a server.

---

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Features](#features)
4. [How the Vigenère Cipher Works](#how-the-vigenère-cipher-works)
5. [Historical Background](#historical-background)
6. [Security and Long Keys](#security-and-long-keys)
7. [How Vigenère Is Broken](#how-vigenère-is-broken)
8. [Comparisons & Cryptographic Context](#comparisons--cryptographic-context)
9. [Using This App as a Learning Tool](#using-this-app-as-a-learning-tool)
10. [Implementation Notes](#implementation-notes)
11. [Security Notice](#security-notice)
12. [License & Attribution](#license--attribution)

---

## Overview

**Vigenère Studio Pro** is a single-page web app for exploring:

- The **Vigenère cipher** (a repeating-key polyalphabetic substitution cipher).
- Classical analysis tools like **Index of Coincidence** and **chi-squared frequency tests**.
- Batch-style encryption/decryption on spreadsheet columns.

It is designed as:

- A teaching aid for classes, workshops, and security trainings.
- A playground for students and developers learning cryptography terminology and methods.
- A safe way to see why “historically strong” ≠ “modern secure”.

---

## Quick Start

1. Open `index.html` in your browser (or serve it via any static web server).
2. Use the **Encrypt** tab to create ciphertext from a message and key.
3. Use the **Decrypt** tab to reverse it with the same key.
4. Paste ciphertext into the **Crack** tab to watch a classical attack try to recover the key.
5. Use the **Sheets** tab to encrypt/decrypt selected columns in CSV/Excel files.
6. Read the **Learn** tab for in-app explanations and guided exploration.

---

## Features

### 🔐 Text Encrypt / Decrypt

**Encrypt tab**

- Input:
  - Plaintext message.
  - Key (letters A–Z; non-letters ignored in key).
- Output:
  - Vigenère ciphertext, preserving spaces and punctuation.
- Extras:
  - **Key Alignment Visualizer**: shows how key letters repeat across the plaintext.
  - Copy ciphertext.
  - Create a shareable “challenge bundle” (plaintext + key + ciphertext).
  - Send ciphertext directly to the Decrypt tab.

**Decrypt tab**

- Input:
  - Ciphertext.
  - Key used during encryption.
- Output:
  - Decrypted plaintext.
- Extras:
  - Copy plaintext.
  - Send ciphertext to the Crack tab.

Key terminology you practice here:

- **Plaintext** – original readable message.
- **Ciphertext** – encrypted output.
- **Key** – secret string controlling the shifts.
- **Substitution cipher** – replace symbols by others according to a rule.
- **Polyalphabetic** – uses multiple substitution alphabets instead of just one.

---

### 📊 Sheets: Batch Encryption & Decryption

**Sheets tab** = column-level Vigenère on real-world data.

- Supports: `.csv`, `.xls`, `.xlsx`, `.xlsm` (via SheetJS, all local).
- Workflow:
  1. Upload a file.
  2. Indicate if the first row is a **header row** (kept as-is).
  3. Choose **Encrypt** or **Decrypt**.
  4. Enter a Vigenère **key**.
  5. Select which **columns** to transform (by letter + header label).
  6. Run the batch transform.
  7. Download the transformed file:
     - CSV ⇒ CSV
     - Excel ⇒ Excel

Implementation details:

- Only the selected columns are changed.
- Non-letter characters in each cell are preserved; letters follow classic Vigenère rules.
- This demonstrates **field-level / column-level encryption** (terminology: “batch transform on selected columns”).

---

### 🧪 Crack: Ciphertext-Only Attack Demo

The **Crack** tab demonstrates classical cryptanalysis against Vigenère using only ciphertext (a **ciphertext-only attack**):

1. Normalize to A–Z.
2. Propose candidate **key lengths** using the **Index of Coincidence (IC)**.
3. For each candidate length:
   - Split text into columns (letters encrypted by the same key position).
   - For each column, try all 26 shifts.
   - Score each shift with a **chi-squared test** vs English letter frequencies.
4. Assemble the best shifts into a **guessed key**.
5. Decrypt with that key and show a preview.

This models the classic techniques of:

- **Key length estimation**.
- **Frequency analysis on each column**.
- **Statistical scoring** to choose the most “English-like” result.

---

### 🎓 Learn Tab

A built-in explanation for visitors:

- Intuitive description of the Vigenère cipher.
- Why it looked strong historically.
- How IC and chi-squared break it.
- Exercises & ideas for class demos and puzzles.

The README below deepens that with more historical and cryptographic context.

---

## How the Vigenère Cipher Works

Core idea: use a repeating **key** of letters A–Z to choose how much to shift each plaintext letter.

1. Map letters:
   - A → 0, B → 1, …, Z → 25.
2. Repeat the key across the message.
3. For encryption:
   - `C = (P + K) mod 26`
4. For decryption:
   - `P = (C - K) mod 26`
5. In this app:
   - Only letters are shifted.
   - Case is preserved.
   - Spaces, punctuation, digits, etc. are left unchanged.

This makes Vigenère a **repeating-key polyalphabetic substitution cipher**:
- “Polyalphabetic” because different positions in the text use different Caesar shifts.
- “Repeating-key” because the pattern of shifts eventually cycles.

---

## Historical Background

Key points in the method’s history:

- **Early ideas (16th century)**:
  - Polyalphabetic concepts predate Vigenère (e.g. Giovan Battista Bellaso).
  - The scheme became associated with **Blaise de Vigenère**, giving the cipher its popular name.
- **Reputation as “indecipherable”**:
  - For centuries, many believed Vigenère provided unbreakable secrecy.
  - Compared to simple substitution, it resisted naive frequency analysis.
- **Breaking the myth (19th century)**:
  - **Friedrich Kasiski** (published) and **Charles Babbage** (unpublished work) showed:
    - Repetitions in ciphertext can reveal the key length.
    - Once key length is known, each column behaves like a Caesar cipher.
  - Vigenère shifted from “secure system” to “classic exercise” in cryptanalysis.
- **Modern view**:
  - Now taught as:
    - A milestone in the evolution from monoalphabetic to polyalphabetic ciphers.
    - A cautionary example about **repetition**, **structure leakage**, and **underestimating attackers**.

Terms to know:

- **Kasiski examination** – method using repeated ciphertext segments to infer key length.
- **Babbage’s contribution** – independent discovery of similar techniques.
- **Classical cipher** – pre-modern algorithm not designed for current threat models.

---

## Security and Long Keys

A common question: *“If I use a very long key, is Vigenère secure?”*

Short answer: **No, not by modern standards.** Longer keys help, but they do not fix core weaknesses.

### What longer keys improve

With a longer, non-repeating or rarely repeating key:

- Key cycles less frequently.
- Patterns in ciphertext become less obvious.
- Classical attacks (like simple Kasiski) can be harder, especially with limited ciphertext.

This leads to an important distinction:

- **Repeating-key Vigenère** (what this app implements)
- **One-time pad** (OTP), which uses:
  - A key as long as the message,
  - Truly random,
  - Used once,
  - Never repeated.

A true one-time pad (with those properties) is **information-theoretically secure**. Repeating-key Vigenère is **not**.

### Why repeating-key Vigenère is not secure (even with “long” keys)

Even with a large key:

1. **Key repetition**:
   - Any repetition (and reuse across messages) lets an attacker correlate positions and apply statistics.
2. **Language redundancy**:
   - Human language is predictable.
   - Attackers use that redundancy to recover keys and plaintext.
3. **Modern computation**:
   - Automated IC/chi-squared searches, n-gram statistics, and known-plaintext attacks are trivial to run.
4. **No authentication**:
   - Vigenère provides no integrity or authenticity; ciphertext can be modified undetectably.

So:

- A “long key Vigenère” is **better than a short key** for puzzle difficulty,
- But **still fundamentally broken** for any real-world security requirement.

Use this phrasing when explaining it:  
> “Vigenère with a long key is still a repeating-key polyalphabetic substitution cipher and is not considered cryptographically secure.”

---

## How Vigenère Is Broken

This app’s **Crack** tab illustrates the classical toolkit:

1. **Index of Coincidence (IC)**:
   - Measures how likely it is that two random letters from the text are equal.
   - English has a characteristic IC (~0.065); random uniform text is lower (~0.0385).
   - When you guess a key length and split the ciphertext into columns:
     - Correct key length → each column looks like shifted English → IC close to English.
     - Wrong key length → columns look more random → IC off-target.

2. **Key Length Estimation**:
   - Try candidate lengths.
   - For each length, compute IC over columns.
   - Favor lengths whose average column IC is close to English.

3. **Column-wise Frequency Analysis**:
   - For each column (fixed key position), assume:
     - It is a Caesar cipher of English letters.
   - For each possible shift:
     - “Unshift” and compute chi-squared vs expected English frequencies.
   - Choose the shift with the lowest score.

4. **Key & Plaintext Reconstruction**:
   - Concatenate best shifts → key guess.
   - Decrypt using that key → candidate plaintext.

These techniques are robust for typical English text lengths — and they’re fast.

---

## Comparisons & Cryptographic Context

Understanding Vigenère is easier if you place it among other schemes:

### 1. Monoalphabetic substitution

- One fixed mapping: each letter always encrypts to the same letter.
- Broken by simple frequency analysis.
- Vigenère was invented to defeat this.

### 2. Repeating-key Vigenère (this app)

- Uses multiple Caesar shifts.
- More secure than simple substitution.
- Broken by:
  - Key length discovery (Kasiski, IC).
  - Column-wise frequency analysis.
- Good as a **teaching example**, not a security solution.

### 3. One-time pad (OTP)

- Key as long as message, truly random, used once.
- `C = P ⊕ K` (mod 26, mod 2, etc.).
- Provably unbreakable if:
  - Key is truly random.
  - Key is never reused.
  - Key is kept secret.
- Often confused with “Vigenère with a long key”, but they are not the same:
  - Any key repetition breaks OTP-style guarantees.

### 4. Modern symmetric ciphers

Examples: **AES**, **ChaCha20**, etc.

- Operate on bits/blocks, not letters.
- Use complex algebraic structures, diffusion, and confusion.
- Designed to resist:
  - Linear and differential cryptanalysis,
  - Known-plaintext and chosen-ciphertext attacks,
  - High-speed brute-force attempts (within parameter limits).
- Combined with:
  - **Modes of operation** (GCM, CBC, CTR, etc.),
  - **MACs** or **AEAD** (e.g. AES-GCM, ChaCha20-Poly1305),
  - To provide confidentiality + integrity.

### 5. Modern asymmetric (public-key) cryptography

Examples: RSA, elliptic-curve schemes, lattice-based schemes.

- Solve different problems:
  - Key exchange,
  - Digital signatures,
  - Hybrid encryption.
- Built on hard mathematical problems (factoring, discrete log, etc.).

Positioning statement you can use:

> “Vigenère is an elegant historical cipher and a great teaching tool. Modern cryptography relies on rigorously analyzed algorithms and protocols that do not repeat keys over structure-rich data in such a simple way.”

---

## Using This App as a Learning Tool

Suggested ways to use Vigenère Studio Pro:

- **Introduce terminology**
  - Plaintext, ciphertext, key, polyalphabetic, IC, chi-squared, ciphertext-only attack.
- **Hands-on demos**
  1. Encrypt a quote with a short key (e.g. `KEY`), run the Crack tab, show how fast it recovers.
  2. Increase key length, re-run, discuss effect on difficulty.
  3. Use the Sheets tab to:
     - Encrypt only “Name” or “Notes” columns.
     - Show what “field-level encryption” looks like.
- **Puzzles**
  - Use the bundle feature to create classroom or CTF-style challenges.
- **Comparisons**
  - After breaking Vigenère, explain why modern schemes avoid simple repetition and use authenticated encryption.

This repo is intentionally approachable:
- One HTML file,
- Visual feedback,
- No backend complexity.

---

## Implementation Notes

- Single-file app: `index.html`
  - Contains HTML, CSS, and JavaScript.
- Dependencies:
  - [SheetJS `xlsx`](https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js) via CDN for CSV/Excel parsing and export.
- All crypto and file processing is done client-side in JavaScript.
- Example usage:

```bash
# Open directly
open index.html

# Or serve via a simple local web server
python -m http.server 8000
# Visit http://localhost:8000
