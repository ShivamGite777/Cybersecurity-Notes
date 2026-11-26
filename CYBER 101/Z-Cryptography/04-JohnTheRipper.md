# John the Ripper & RockYou Wordlist

## 1. Introduction

In this room, we use two important things:

1. **John the Ripper (Jumbo John)** – A password hash cracking tool.
2. **RockYou Wordlist** – A collection of commonly used passwords.

These are used together for password security testing in authorized labs.

---

## 2. What is John the Ripper?

John the Ripper is a password security testing tool used to recover passwords from their hashes.

It tries possible passwords and compares their hashes with the given hash.

**Example:**
- We have a password hash.
- John tries passwords from a wordlist.
- If a password matches, John can recover the original password.

## 3. What is Jumbo John?

Jumbo John is an extended version of John the Ripper.

It provides additional features and tools that are not available in the basic version.

**Important tools:**

| Tool | Purpose |
|---|---|
| `zip2john` | Extracts password hashes from ZIP files |
| `rar2john` | Extracts password hashes from RAR files |

---

## 4. Checking John the Ripper in Kali Linux

John the Ripper is generally pre-installed in Kali Linux and TryHackMe AttackBox.

**Command:**

```bash
john
```

**Purpose:** Checks whether John the Ripper is installed and displays its usage information.

Example version:

```text
John the Ripper 1.9.0-jumbo-1
```

If the usage guide appears, John is available.

---

## 5. What is a Wordlist?

A wordlist is a text file containing many possible passwords.

It is used in dictionary attacks to test possible passwords against a password hash.

**Example:**

```text
password
admin
welcome
123456
qwerty
```

John the Ripper can use these words to test password hashes.

## 6. What is RockYou?

RockYou is a famous password wordlist obtained from a data breach involving the RockYou website in 2009.

It contains many commonly used passwords.

**Important details:**
- File name: `rockyou.txt`
- Used for password security testing.
- Available in Kali Linux.
- Commonly used in cybersecurity training labs.

---

## 7. Location of Wordlists in Kali Linux

Kali Linux stores several wordlists in this directory:

```bash
/usr/share/wordlists
```

**Open the directory:**

```bash
cd /usr/share/wordlists
```

**List available files:**

```bash
ls
```

**Check RockYou file:**

```bash
ls -l rockyou*
```

---

## 8. Compressed and Extracted Files

A compressed file is a file whose size has been reduced to save storage space.

**Difference:**

| Compressed File | Extracted File |
|---|---|
| `rockyou.txt.gz` | `rockyou.txt` |
| Compressed format | Normal text file |
| Needs extraction | Ready to use |

**Extraction command:**

```bash
sudo gzip -d rockyou.txt.gz
```

**Command breakdown:**

- `sudo` – Runs the command with administrative permission.
- `gzip` – Compression tool.
- `-d` – Decompresses the file.
- `rockyou.txt.gz` – Compressed file name.

**Note:** If `rockyou.txt` is already extracted, there is no need to extract it again.

---

## 9. Useful RockYou Commands

**1. Display the first entries:**

```bash
head rockyou.txt
```

Shows the first 10 lines by default.

**2. Display the last entries:**

```bash
tail rockyou.txt
```

Shows the last 10 lines by default.

**3. Count total lines:**

```bash
wc -l rockyou.txt
```

Counts the total number of lines in the wordlist.

**4. Display a specific line:**

```bash
sed -n '20p' rockyou.txt
```

Displays only the 20th line.

**5. Display file contents:**

```bash
cat rockyou.txt
```

Displays the contents of the file in the terminal.

---

## 10. What is SecLists?

SecLists is a collection of wordlists used for cybersecurity testing.

It contains different types of lists, such as:

- Password lists
- Username lists
- Directory lists
- Common security testing lists

RockYou can also be found in the SecLists repository under:

`Passwords/Leaked-Databases`

---

## 11. What is AttackBox?

AttackBox is a browser-based virtual machine provided by TryHackMe.

It allows users to practise cybersecurity without installing a separate Linux operating system.

John the Ripper is already available in the AttackBox.

---

## 12. What is SSH?

SSH stands for Secure Shell.

It is used to securely connect to and control another computer over a network.

**Command:**

```bash
ssh user@MACHINE_IP
```

