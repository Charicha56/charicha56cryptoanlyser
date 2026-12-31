# charicha56cryptoanlyser
charicha56 cryptographic tool

# charicha56 🥴
### Cryptographic Analysis Toolkit

**charicha56** is an offline command-line analysis tool designed to help cybersecurity learners, ethical hackers, and CTF players investigate files, encodings, hash formats, and cryptographic indicators.

It provides useful information about suspicious or unknown data directly from your Linux terminal.

---

## Features

- **Encoding Detection:** Identifies possible Base64, Base32, Hex, URL encoding, HTML entities, and ROT13.
- **Hash Identification:** Identifies possible hash algorithms based on digest formats and lengths.
- **Cryptographic Analysis:** Detects indicators such as OpenSSL salted data, PEM labels, PGP armor, and age-encrypted file formats.
- **File Identification:** Recognizes common file signatures, including ELF, PE, PNG, JPEG, ZIP, PDF, and more.
- **Entropy Analysis:** Calculates Shannon entropy to help investigate compressed, encrypted, and random-looking data.
- **Embedded Signature Detection:** Searches files for known binary signatures.
- **File Hash Calculation:** Calculates file hashes such as SHA-256.
- **Offline Operation:** Performs local analysis without requiring an internet connection.

> **Note:** Hash and encoding identification is heuristic. A matching format is a candidate, not proof of the underlying algorithm. High entropy alone does not prove encryption.

---

# 1. Requirements

Before installing charicha56, make sure you have:

- Linux (Kali Linux, Debian, Ubuntu, or compatible distribution).
- Python 3.10 or newer.
- Git.
- pip.
- pipx (recommended for system-wide command access).

Check your Python version:

```bash
python3 --version
```

Check Git:

```bash
git --version
```

---

# 2. Clone the Repository

Open your terminal and navigate to the directory where you want to store the project.

For example:

```bash
cd ~/CTF
```

Clone the repository:

```bash
git clone https://github.com/Charicha56/Charicha56.git
```

Enter the project directory:

```bash
cd Charicha56
```

Check the project files:

```bash
ls -la
```

---

# 3. Installation Method One: Python Virtual Environment

This method installs charicha56 inside an isolated Python environment.

### Step 1: Create a virtual environment

```bash
python3 -m venv .venv
```

### Step 2: Activate the environment

```bash
source .venv/bin/activate
```

Your terminal should now display `(.venv)`.

### Step 3: Install the project

```bash
pip install --upgrade pip
pip install -e .
```

Alternatively, install the listed dependencies first:

```bash
pip install -r requirements.txt
```

### Step 4: Verify installation

```bash
charicha56 --help
```

Check the version:

```bash
charicha56 --version
```

### Step 5: Use the tool

```bash
charicha56 decode 'SGVsbG8gV29ybGQ='
```

Expected decoded text:

```text
Hello World
```

### Step 6: Deactivate the environment

When finished:

```bash
deactivate
```

**Important:** With this installation method, the `charicha56` command is available when the virtual environment is active. You do not need to be inside the project directory to use it.

---

# 4. Installation Method Two: pipx (Recommended)

Use pipx if you want to access charicha56 from anywhere in your Linux terminal without activating a Python virtual environment.

### Step 1: Install pipx

For Kali Linux and Debian-based distributions:

```bash
sudo apt update
sudo apt install pipx -y
```

### Step 2: Configure your PATH

```bash
pipx ensurepath
```

If necessary, restart your terminal to reload the PATH.

### Step 3: Install charicha56

Navigate to the cloned repository root (the directory containing `setup.py` or `pyproject.toml`):

```bash
cd ~/CTF/Charicha56
```

Install:

```bash
pipx install .
```

### Step 4: Verify installation

```bash
which charicha56
```

```bash
charicha56 --version
```

### Step 5: Access it from anywhere

You can now change to another directory:

```bash
cd /tmp
```

Run:

```bash
charicha56 --help
```

You can also use it from:

```bash
cd ~/Downloads
charicha56 analyze /bin/ls
```

No virtual environment activation is necessary.

---

# 5. Command Reference

charicha56 provides four main commands.

## A. Analyze a file

Identify the file type, entropy, encoding candidates, cryptographic indicators, and embedded signatures.

```bash
charicha56 analyze sample.bin
```

Analyze a Linux executable:

```bash
charicha56 analyze /bin/ls
```

## B. Decode a string

Test a string against supported encoding formats.

```bash
charicha56 decode 'SGVsbG8gV29ybGQ='
```

Other examples:

```bash
charicha56 decode '48656c6c6f'
```

```bash
charicha56 decode 'Uryyb'
```

## C. Identify a hash

Check possible hash algorithms from a digest.

```bash
charicha56 hash '5f4dcc3b5aa765d61d8327deb882cf99'
```

Example SHA-256-shaped digest:

```bash
charicha56 hash 'b811eac3a6b0f721b89ea52c67c84d5bd4d7b25c99e1727ab4167eb87452df68'
```

Remember that identifying a hash by its length does not establish the actual algorithm.

## D. Calculate a file hash

Calculate a SHA-256 hash:

```bash
charicha56 calculate --algorithm sha256 sample.bin
```

---

# 6. Working with Binary Files

You can test charicha56 using binary files already available on Linux.

Examples:

```bash
charicha56 analyze /bin/ls
```

```bash
charicha56 analyze /bin/bash
```

Create a sample binary file:

```bash
python3 -c "open('sample.bin','wb').write(bytes([0x48,0x65,0x6c,0x6c,0x6f,0x00,0xff,0x89,0x50,0x4e,0x47]))"
```

Inspect the file:

```bash
file sample.bin
```

View its hexadecimal representation:

```bash
xxd sample.bin
```

Analyze it:

```bash
charicha56 analyze sample.bin
```

---

# 7. JSON Output

For users who want machine-readable results, use the JSON option:

```bash
charicha56 --json analyze sample.bin
```

JSON output can be useful for scripting, automation, and further analysis.

---

# 8. Updating charicha56

If you installed using Git and pipx, navigate to your repository:

```bash
cd ~/CTF/Charicha56
```

Pull the latest changes:

```bash
git pull
```

Reinstall the updated local package:

```bash
pipx install --force .
```

Verify:

```bash
charicha56 --version
```

If you edit source code locally and want the pipx installation to reflect those changes, run the force-install command again.

---

# 9. Troubleshooting

### Problem: `charicha56: command not found`

Check whether the virtual environment is active:

```bash
source .venv/bin/activate
```

If using pipx, check:

```bash
pipx list
```

Check your PATH:

```bash
echo $PATH
```

Ensure pipx has configured its executable directory:

```bash
pipx ensurepath
```

### Problem: `ModuleNotFoundError`

Make sure you are installing from the correct project directory:

```bash
pip install -e .
```

Or, for pipx:

```bash
pipx install --force .
```

### Problem: Old banner still appears

Reinstall the updated source:

```bash
pipx install --force .
```

Then refresh the shell command cache:

```bash
hash -r
```

### Problem: Virtual environment is not active

Activate it again:

```bash
source .venv/bin/activate
```

---

# 10. Project Structure

```text
Charicha56/
│
├── charicha56/
│   ├── __init__.py
│   ├── main.py
│   ├── cli.py
│   │
│   ├── detectors/
│   │   ├── encoding.py
│   │   ├── hashing.py
│   │   ├── encryption.py
│   │   └── filetype.py
│   │
│   ├── analyzers/
│   │   ├── entropy.py
│   │   ├── signatures.py
│   │   └── metadata.py
│   │
│   └── utils/
│       ├── file_reader.py
│       └── output.py
│
├── tests/
├── README.md
├── requirements.txt
├── setup.py
└── .gitignore
```

---

# 11. Purpose

charicha56 is intended for:

- Capture The Flag (CTF) challenges.
- Digital forensics learning.
- Cryptography education.
- File-format investigation.
- Encoding and hash identification.
- Basic malware and suspicious-file triage.

It is an analysis assistant, not a replacement for dedicated forensic, cryptographic, or malware-analysis tools.

---

# 12. Disclaimer

This project is intended for educational purposes, cybersecurity research, digital forensics, and authorized security testing.

Always obtain permission before analyzing systems or files that you do not own or have authorization to investigate.

---

# Author

**charicha56**

Cryptographic Analysis Toolkit

GitHub: https://github.com/Charicha56
linkedln:https://www.linkedin.com/in/charicha56/

---

*Built for cybersecurity learners, ethical hackers, and digital forensic enthusiasts.*
