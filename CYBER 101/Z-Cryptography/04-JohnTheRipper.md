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



# John the Ripper – Basic Hash Cracking

## 1. Introduction

There are multiple ways to use John the Ripper to crack simple hashes. In this task, we learn different methods of cracking hashes using John the Ripper.

The main methods are:

1. Automatic Cracking
2. Identifying Hashes
3. Format-Specific Cracking

---

## 2. John Basic Syntax

The basic syntax of John the Ripper commands is:

```bash
john [options] [file path]
```

### Explanation

- **john:** Invokes the John the Ripper program.
- **[options]:** Specifies the options you want to use.
- **[file path]:** The file containing the hash you are trying to crack.

If the file is in the same directory where you are currently working, you do not need to provide the complete path. You can simply enter the filename.

### Example

```bash
john hash1.txt
```

Here, John attempts to crack the hashes stored inside `hash1.txt`.

---

## 3. Automatic Cracking

John has built-in features to detect the type of hash being provided and select appropriate rules and formats to crack it.

However, automatic detection is not always reliable.

If you cannot identify the hash type, you can try automatic cracking.

### Syntax

```bash
john --wordlist=[path to wordlist] [path to file]
```

### Explanation

- **john:** Runs John the Ripper.
- **--wordlist=:** Specifies that John should use wordlist mode.
- **[path to wordlist]:** Location of the wordlist file.
- **[path to file]:** Location of the file containing the hash.

### Example

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt
```

### What happens?

1. John reads the hash from the file.
2. John reads password candidates from `rockyou.txt`.
3. It tries each password candidate.
4. It hashes the candidate and compares it with the target hash.
5. If a match is found, John displays the cracked password.

**Note:** Hash cracking is password guessing and verification, not decryption.

---

## 4. Identifying Hashes

Sometimes, John cannot automatically recognise the hash format correctly.

In that situation, we can use another tool to identify the possible hash type.

One such tool is **hash-identifier**.

### What is hash-identifier?

- It is a Python-based tool.
- It helps identify possible hash formats.
- It provides a list of probable hash types.
- It helps us decide which format to try with John.

### Step 1: Download hash-identifier

```bash
wget https://gitlab.com/kalilinux/packages/hash-identifier/-/raw/kali/master/hash-id.py
```

**Explanation:**

- `wget`: Downloads a file from the internet.
- The URL: Location of the Python file.
- `hash-id.py`: The downloaded Python script.

### Step 2: Run the tool

```bash
python3 hash-id.py
```

**Explanation:**

- `python3`: Runs a Python 3 program.
- `hash-id.py`: The Python script that identifies hashes.

After launching the tool, enter the hash you want to identify.

### Example Output

```text
HASH: 2e728dd31fb5949bc39cac5a9f066498

Possible Hashs:
[+] MD5
[+] Domain Cached Credentials - MD4(MD4(($pass)).(strtolower($username)))
```

This output suggests two possible hash types:

1. MD5
2. Domain Cached Credentials

**Important:** Hash-identifier gives possible formats, not guaranteed results. You may need to test more than one format.

---

## 5. Format-Specific Cracking

After identifying the possible hash type, we can tell John exactly which format to use.

### Syntax

```bash
john --format=[format] --wordlist=[path to wordlist] [path to file]
```

### Explanation

- `john`: Runs John the Ripper.
- `--format=`: Tells John which hash format to use.
- `[format]`: The hash format.
- `--wordlist=`: Specifies the wordlist.
- `[path to wordlist]`: Location of the wordlist.
- `[path to file]`: File containing the hash.

### Example

```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt
```

Here:

- `--format=raw-md5`: Specifies that the hash format is Raw MD5.
- `--wordlist=/usr/share/wordlists/rockyou.txt`: Uses the RockYou wordlist.
- `hash_to_crack.txt`: Contains the target hash.

---

## 6. A Note on Formats

When working with standard hash types, such as MD5, John often uses the `raw-` prefix.

Examples:

| Hash Type | John Format |
|---|---|
| MD5 | `raw-md5` |
| SHA-1 | `raw-sha1` |
| SHA-256 | `raw-sha256` |
| SHA-512 | `raw-sha512` |

However, this prefix does not apply to every format.

For example, Whirlpool uses the format name:

```bash
whirlpool
```

### How to check supported formats?

```bash
john --list=formats
```

This command displays the formats supported by John the Ripper.

To search for a specific format:

```bash
john --list=formats | grep -iF "md5"
```

### Explanation

- `john --list=formats`: Lists supported formats.
- `|`: Sends the output to the next command.
- `grep`: Searches for specific text.
- `-i`: Performs a case-insensitive search.
- `-F`: Searches for the exact text as a fixed string.
- `"md5"`: The format name being searched.

For Whirlpool:

```bash
john --list=formats | grep -iF "whirlpool"
```

This checks whether Whirlpool formats are available in John.

---

## 7. Practical – Task 04

The practical files are located at:

```bash
~/John-the-Ripper-The-Basics/Task04/
```

### Navigate to the directory

```bash
cd ~/John-the-Ripper-The-Basics/Task04/
```

### List the files

```bash
ls
```

The directory contains:

```text
hash1.txt
hash2.txt
hash3.txt
hash4.txt
```

### Hash1

Hash:

```text
2e728dd31fb5949bc39cac5a9f066498
```

Possible formats identified:

- MD5
- Domain Cached Credentials

Cracking command:

```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
```

**Result:**

- Hash Type: MD5
- Cracked Password: `biscuit`

### Hash2

Hash:

```text
1A732667F3917C0F4AA98BB13011B9090C6F8065
```

It contains 40 hexadecimal characters. The format used successfully was Raw SHA-1.

Cracking command:

```bash
john --format=raw-sha1 --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt
```

**Result:**

- Hash Type: SHA-1
- Cracking: Successfully cracked.
- Password: Check the John output using `--show`.

### Hash3

Identified hash type from our practical:

- SHA-256

John format:

```text
raw-sha256
```

Cracking command:

```bash
john --format=raw-sha256 --wordlist=/usr/share/wordlists/rockyou.txt hash3.txt
```

The cracked password must be confirmed from the terminal output.

### Hash4

The hash-identifier output suggested these possible formats:

- SHA-512
- Whirlpool
- SHA-512 (HMAC)
- Whirlpool (HMAC)

These are possible suggestions, not confirmed identification.

To try SHA-512:

```bash
john --format=raw-sha512 --wordlist=/usr/share/wordlists/rockyou.txt hash4.txt
```

To try Whirlpool:

```bash
john --format=whirlpool --wordlist=/usr/share/wordlists/rockyou.txt hash4.txt
```

The correct format and cracked password must be confirmed through practical results.

---

## 8. Displaying Cracked Passwords

To display passwords already cracked by John:

```bash
john --show hash1.txt
```

For a specific format:

```bash
john --show --format=raw-md5 hash1.txt
```

`--show` displays previously cracked results stored by John in its password database (pot file).

---






# John the Ripper – Task 05: NTHash / NTLM

## 1. Introduction – Authentication Hashes

Now that we understand the basic syntax and usage of John the Ripper, we will move on to cracking more complicated hashes.

### What are Authentication Hashes?

Authentication hashes are hashed versions of passwords stored by operating systems.

- Operating systems store passwords in hashed form.
- These hashes are used for authentication.
- Sometimes, these hashes can be cracked using brute-force or wordlist methods.
- To obtain these hashes, we often need to be a privileged user.

---

## 2. NTHash / NTLM

**NTHash** is the hash format used by modern Windows operating systems to store user and service passwords.

It is also commonly referred to as **NTLM**.

NTLM references the previous version of Windows password hashing known as LM (LAN Manager).

### Important Terms

- **NTHash:** Hash format used to store Windows user and service passwords.
- **NTLM:** Commonly used name associated with Windows authentication.
- **LM:** Older Windows password-hashing format.

---

## 3. History of NT

- NT originally stood for **New Technology**.
- It was first used with Windows NT.
- It identified products that were not built from the MS-DOS operating system.
- Eventually, the NT line became Microsoft's standard operating system type.
- Later, the NT name was dropped from product names but continued to appear in some Microsoft technologies.

---

## 4. SAM – Security Account Manager

In Windows, **SAM (Security Account Manager)** is used to store user account information.

It includes:

1. Usernames
2. Hashed passwords

### How can we acquire NTHash / NTLM hashes?

According to the material, there are different methods:

**1. SAM Database**

Dumping the SAM database from a Windows machine can provide NTHash / NTLM hashes.

**2. Mimikatz**

Mimikatz is a tool that can be used to obtain credentials and hashes.

**3. NTDS.dit**

`NTDS.dit` is the Active Directory database file. It can also be used to acquire NTHash / NTLM hashes.

---

## 5. Pass the Hash Attack

Sometimes, cracking the hash is not necessary to continue privilege escalation.

An attacker may use a technique called **Pass the Hash**.

### What is Pass the Hash?

Pass the Hash is an attack technique where an attacker uses a stolen password hash instead of knowing the original plaintext password.

### Important Points

- It may allow authentication without cracking the password.
- It uses the stolen password hash.
- Password cracking can still be useful when an organisation has a weak password policy.

### Password Cracking vs Pass the Hash

| Password Cracking | Pass the Hash |
|---|---|
| Attempts to find the original password | Uses a stolen hash for authentication |
| Tries password candidates | Does not require recovering the plaintext password |

---
<img width="765" height="337" alt="image" src="https://github.com/user-attachments/assets/6b556dfe-df37-468e-8942-a87b15b524ad" />


## 6. Practical – Cracking NTLM Hash

Now we will use the techniques learned in the previous task to crack an NTLM hash.

### Given File

```text
ntlm.txt
```

### File Location

```bash
~/John-the-Ripper-The-Basics/Task05/
```

### Step 1: Navigate to Task05

```bash
cd ~/John-the-Ripper-The-Basics/Task05/
```

### Step 2: List the files

```bash
ls
```

This command displays the files available in the Task05 directory.

### Step 3: Identify the hash format

The given hash is an NTLM hash.

For John the Ripper, the required format is:

```text
NT
```

### Step 4: Crack the hash

```bash
john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt ntlm.txt
```

### Command Explanation

- `john`: Runs John the Ripper.
- `--format=NT`: Specifies the NT hash format.
- `--wordlist=`: Specifies wordlist mode.
- `/usr/share/wordlists/rockyou.txt`: Location of the RockYou wordlist.
- `ntlm.txt`: File containing the hash.

### Step 5: Display the cracked password

```bash
john --show --format=NT ntlm.txt
```

This command displays the password if John successfully cracks the hash.

---
## IMP
  Windows stores passwords in hashed form. For local Windows accounts, these password hashes are stored in the SAM database.
  Cybersecurity professionals use tools like John the Ripper during authorised security testing to check whether weak passwords can be cracked.





  # John the Ripper – Task 06: Linux Password Hashes

## 1. What is `/etc/shadow`?

Linux stores users' password hashes in a file called `/etc/shadow`.

**Simple meaning:**
- Linux does not normally store the actual password in this file.
- It stores a hashed version of the password.
- Each user has a separate entry.
- Usually, only the root user can access this file.

**Remember:** `/etc/shadow` = Linux password hashes.

## 2. Why do we need `/etc/passwd`?

Linux has two important files:

| File | What does it contain? |
|---|---|
| `/etc/passwd` | User information, like username and home directory |
| `/etc/shadow` | Password hashes and password-related information |

**Simple example:**

Think of `/etc/passwd` as a user's information record and `/etc/shadow` as the place containing their password hash.

## 3. What is Unshadow?

John the Ripper needs the user information and password hash together in a suitable format.

The `unshadow` tool combines information from:

- `/etc/passwd`
- `/etc/shadow`

**Command:**

```bash
unshadow local_passwd local_shadow > unshadowed.txt
```

**Understand this:**
- `unshadow` combines the two files.
- `local_passwd` contains user information.
- `local_shadow` contains password hashes.
- `>` saves the combined result into `unshadowed.txt`.

**Remember:** Unshadow = combines passwd and shadow information.

## 4. How does John crack the password?

After getting the required hash information, we can give the file to John the Ripper.

John uses a wordlist such as `rockyou.txt` to try possible passwords.

**Command:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

**Understand this:**
1. John reads the password hash.
2. It takes a possible password from the wordlist.
3. It hashes that password.
4. It compares the result with the stored hash.
5. If they match, John has found the password.

John is not decrypting the hash. It is testing password guesses.

## 5. What is SHA-512crypt?

In the example on the website, the password hash starts with:

```text
$6$
```

This indicates the SHA-512crypt format.

John the Ripper identifies this format as:

```text
sha512crypt
```

**Remember:**
- `$6$` = SHA-512crypt indicator.
- `sha512crypt` = John the Ripper format name.

## 6. Task 06 – What are we learning practically?

The task provides a file containing the root user's password hash.

Our goal is to use John the Ripper to find the root password.

### Main steps

1. Open the Task06 folder.
2. Check the provided hash file.
3. Identify the hash format.
4. Run John with the RockYou wordlist.
5. Display the cracked password.

### Commands

```bash
cd ~/Downloads/John-the-Ripper-The-Basics/Task06/
```

```bash
ls
```

```bash
cat etc_hashes.txt
```

If the hash uses SHA-512crypt (`$6$`), run:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt etc_hashes.txt
```

To display the result:

```bash
john --show --format=sha512crypt etc_hashes.txt
```
<img width="903" height="450" alt="image" src="https://github.com/user-attachments/assets/cf31b4e5-3811-448a-9cf0-13fb2070af00" />




## Main concept

**Linux stores password hashes in `/etc/shadow`; we can combine the required account information using `unshadow` and use John the Ripper with a wordlist to attempt cracking those hashes.**







# Linux Password Files & Unshadow – Practical Notes

## 1. What is the Linux Terminal?

Linux terminal is a place where we type commands to communicate with the operating system.

### Basic Commands

| Command | Meaning |
|---|---|
| `pwd` | Shows current folder location |
| `ls` | Shows files and folders |
| `ls -l` | Shows files with permissions |
| `cd foldername` | Opens a folder |
| `cat filename` | Displays file content |
| `sudo` | Runs a command with administrator privileges |

Example:

```bash
pwd
```

This tells us where we are currently working.

---

## 2. What is `/etc/passwd`?

`/etc/passwd` is a Linux file that stores user account information.

It contains information such as:

- Username
- User ID (UID)
- Group ID (GID)
- Home directory
- Login shell

### View the file

```bash
cat /etc/passwd
```

### Example output

```text
root:x:0:0:root:/root:/bin/bash
```

### How to analyse this output?

| Field | Meaning |
|---|---|
| `root` | Username |
| `x` | Password information is stored separately |
| `0` | User ID (UID) |
| `0` | Group ID (GID) |
| `root` | User information |
| `/root` | Home directory |
| `/bin/bash` | Login shell |

**Remember:** `/etc/passwd` contains user account information, not the actual password.

---

## 3. What is `/etc/shadow`?

`/etc/shadow` is a Linux file that stores users' password hashes.

It also contains password-related information, such as:

- Last password change
- Password expiry information
- Password ageing details

Usually, only root or users with sufficient privileges can access it.

### View the file

```bash
sudo cat /etc/shadow
```

### Example structure

```text
root:$6$salt$hashed_value:20000:0:99999:7:::
```

### How to analyse it?

| Field | Meaning |
|---|---|
| `root` | Username |
| `$6$...` | Password hash |
| `20000` | Last password change information |
| `0` | Minimum password age |
| `99999` | Maximum password age |
| `7` | Password expiry warning period |

**Remember:** `/etc/shadow` stores password hashes, not normally readable plaintext passwords.

---

## 4. Difference Between `/etc/passwd` and `/etc/shadow`

| `/etc/passwd` | `/etc/shadow` |
|---|---|
| Stores user information | Stores password hashes |
| Contains username | Contains username |
| Contains UID and GID | Contains password ageing information |
| Contains home directory | Contains password hash |

**Easy way to remember:**

- `/etc/passwd` = Who is the user?
- `/etc/shadow` = What is the user's password hash?

---

## 5. What is Unshadow?

Unshadow is a tool provided with John the Ripper.

Its job is to combine the required information from two files:

1. `/etc/passwd`
2. `/etc/shadow`

Why do we use it?

John the Ripper may need the user information and password hash together in a suitable format.

### Basic Syntax

```bash
unshadow local_passwd local_shadow
```

- `unshadow` = Runs the tool.
- `local_passwd` = File containing user information.
- `local_shadow` = File containing password hashes.

---

## 6. How to Use Unshadow?

First, create copies of the two files in your own practice folder.

### Step 1: Create a practice folder

```bash
mkdir ~/unshadow-lab
cd ~/unshadow-lab
```

- `mkdir` creates a folder.
- `cd` enters that folder.

### Step 2: Copy the files

```bash
sudo cp /etc/passwd local_passwd
sudo cp /etc/shadow local_shadow
```

- `sudo` gives administrator privileges for the command.
- `cp` copies a file.
- `local_passwd` and `local_shadow` are our working copies.

### Step 3: Check the files

```bash
ls -l
```

This displays the files and their permissions.

### Step 4: Combine both files

```bash
sudo sh -c 'unshadow local_passwd local_shadow > unshadowed.txt'
```

This creates a new file called `unshadowed.txt`.

**Understanding the command:**

- `unshadow` combines the information.
- `local_passwd` is the first input.
- `local_shadow` is the second input.
- `>` saves the output into a file.
- `unshadowed.txt` is the output file.

**Why use `sudo sh -c`?**

Because the `>` redirection is also executed with administrator privileges. This avoids permission problems when writing the output file.

---

## 7. How to Analyse `unshadowed.txt`?

After running unshadow, check the new file:

```bash
cat unshadowed.txt
```

### Example output structure

```text
root:$6$salt$hashed_value:0:0:root:/root:/bin/bash
```

Now analyse it:

| Part | Meaning |
|---|---|
| `root` | Username |
| `$6$...` | Password hash |
| `0` | UID |
| `0` | GID |
| `root` | User information |
| `/root` | Home directory |
| `/bin/bash` | Login shell |

### Important observation

The combined file contains both:

- User account information from `/etc/passwd`.
- Password hash information from `/etc/shadow`.

This is the main purpose of unshadow.

---

## 8. How to Identify the Hash Format?

Look at the beginning of the password hash.

| Prefix | Hash format |
|---|---|
| `$1$` | MD5-based crypt |
| `$5$` | SHA-256 crypt |
| `$6$` | SHA-512 crypt |
| `$y$` | yescrypt |

Example:

```text
$6$salt$hashed_value
```

The `$6$` prefix indicates SHA-512crypt.

John the Ripper uses the format name:

```text
sha512crypt
```

**Important:** `sha512crypt` and `raw-sha512` are different formats.

---

## 9. What is John the Ripper?

John the Ripper is a password-cracking tool.

It uses password guesses from a wordlist and checks whether any guess matches the given hash.

### What is RockYou?

`rockyou.txt` is a wordlist containing commonly used passwords.

John tries passwords from this list one by one.

### Example command

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

### Command explanation

| Part | Meaning |
|---|---|
| `john` | Runs John the Ripper |
| `--wordlist=` | Selects a wordlist |
| `rockyou.txt` | Password candidate list |
| `--format=sha512crypt` | Specifies hash format |
| `unshadowed.txt` | Input file |

### How does cracking work?

1. John reads the password hash.
2. It takes a password guess from RockYou.
3. It calculates the hash of that guess.
4. It compares the result with the stored hash.
5. If they match, the password has been found.

**Remember:** John does not decrypt the hash. It tests password guesses.

To display results:

```bash
john --show --format=sha512crypt unshadowed.txt
```

---

## 10. When Should We Use Unshadow?

| Files available | What should we do? |
|---|---|
| Only `local_passwd` | Cannot combine yet |
| Only `local_shadow` | Cannot combine yet |
| Both passwd and shadow files | Use `unshadow` |
| Already prepared combined file | Usually no need to run unshadow again |

**Example:**

If TryHackMe gives you only `etc_hashes.txt`, check its contents first. It may already contain the prepared hash data. Do not assume that it needs unshadowing.

---

## 11. Complete Practical Workflow

```text
Step 1: Read /etc/passwd
        |
        v
Step 2: Read /etc/shadow
        |
        v
Step 3: Make copies of both files
        |
        v
Step 4: Run unshadow
        |
        v
Step 5: Create unshadowed.txt
        |
        v
Step 6: Analyse the combined file
        |
        v
Step 7: Identify the hash format
        |
        v
Step 8: Use John with a wordlist
        |
        v
Step 9: Check the cracking result
```





# Task 07 – Single Crack Mode (John the Ripper)

## 1. Introduction to Single Crack Mode

Single Crack Mode is a password-cracking mode in John the Ripper.

- In Wordlist Mode, John uses an existing wordlist to guess passwords.
- In Single Crack Mode, John uses information provided in the username to generate possible password guesses.
- It makes guesses by changing letters, numbers and symbols in the username.

**Example:**

If the username is `Markus`, John may generate guesses such as:

- Markus1
- Markus2
- Markus3
- MArkus
- MARkus
- Markus!
- Markus$
- Markus*

## 2. Word Mangling

Word Mangling means modifying an existing word to create new possible password guesses.

- John builds a dictionary based on the information provided to it.
- It uses mangling rules to modify the starting word.
- It creates possible password guesses based on relevant information about the target.
- It helps identify weak passwords that are related to usernames or service information.

**Example:**

Original word: `Markus`

Modified words: `Markus1`, `MARKUS`, `Markus!`

## 3. GECOS

GECOS stands for **General Electric Comprehensive Operating System**.

- John supports GECOS field information in UNIX/Linux for word mangling.
- In Linux, `/etc/passwd` stores user account information.
- The fields in `/etc/passwd` are separated by colons (`:`).
- The fifth field is called the GECOS field.
- It contains general user information such as full name, office number and phone number.
- John can use information such as the user's full name and home directory name to add possible words to its wordlist when cracking `/etc/shadow` hashes with Single Crack Mode.

### Fields in /etc/passwd

| Field | Information |
|---|---|
| 1 | Username |
| 2 | Password placeholder |
| 3 | User ID (UID) |
| 4 | Group ID (GID) |
| 5 | GECOS information |
| 6 | Home directory |
| 7 | Login shell |

## 4. Single Crack Mode Syntax

**Syntax:**

`john --single --format=[format] [path to file]`

**Example:**

`john --single --format=raw-sha256 hashes.txt`

### Command Explanation

- `john` – Runs John the Ripper.
- `--single` – Enables Single Crack Mode.
- `--format=[format]` – Specifies the hash format.
- `[path to file]` – Specifies the input hash file.

## 5. File Format in Single Crack Mode

In Single Crack Mode, the input file must contain the username before the hash.

This allows John to understand which username information it should use to generate possible password guesses.

**Before:**

`1efee03cdcb96d90ad48ccc7b8666033`

**After:**

`mike:1efee03cdcb96d90ad48ccc7b8666033`

- `mike` – Username
- `:` – Separates username and hash.
- Remaining value – Password hash.

**Important:** The required format is:

`username:hash`

## 6. Practical – Task 07

**Objective:** Crack the given hash using Single Crack Mode, assuming the username is `Joker`.

**Location:** `~/John-the-Ripper-The-Basics/Task07/`

### Step 1: Navigate to the Task07 directory

`cd ~/Downloads/John-the-Ripper-The-Basics/Task07`

- `cd` changes the current directory.

### Step 2: List the files

`ls`

- Displays the files in the current directory.
- The hash file is `hash07.txt`.

### Step 3: View the hash

`cat hash07.txt`

- Displays the contents of the hash file.
- The file contains the hash value.

### Step 4: Create a new file

`nano joker_single.txt`

- Nano is a command-line text editor in Linux.
- It is similar to Notepad in Windows.
- It is used to create and edit text files.

Write the following format inside Nano:

`Joker:YOUR_HASH`

Replace `YOUR_HASH` with the actual hash from `hash07.txt`.

### Step 5: Save the file

1. Press `Ctrl + O` to save.
2. Press `Enter` to confirm the filename.
3. Press `Ctrl + X` to exit Nano.

### Step 6: Verify the file

`cat joker_single.txt`

- Checks whether the username and hash are saved correctly.
- The file should contain `Joker:hash`.

### Step 7: Run Single Crack Mode

`john --single --format=raw-md5 joker_single.txt`

**Explanation:**

- `john` – Runs John the Ripper.
- `--single` – Enables Single Crack Mode.
- `--format=raw-md5` – Specifies the MD5 hash format.
- `joker_single.txt` – Input file containing the username and hash.

John uses the username `Joker` to generate possible password guesses and tests them against the given hash.

### Step 8: Display the result

`john --show --format=raw-md5 joker_single.txt`

- Displays passwords cracked by John.
- If the password is successfully cracked, the result will show the username and password.





# Task 08 – Custom Rules (John the Ripper)

## 1. What are Custom Rules?

Custom Rules allow us to define our own password-mangling patterns, which John the Ripper uses to generate passwords dynamically.

- We can define rules according to the password patterns used by a target.
- John modifies existing words from a wordlist using these rules.
- It helps generate possible passwords based on known password structures.
- It is useful when we have information about how a target creates passwords.

**Example:**

Original word:

`polopassword`

Generated password:

`Polopassword1!`

## 2. Common Custom Rules

Many organisations enforce password complexity to protect against dictionary attacks.

A password may require at least one character from each of the following:

1. Lowercase letter
2. Uppercase letter
3. Number
4. Symbol

**Example of a complex password:**

`Polopassword1!`

Password structure:

- `P` – Uppercase letter
- `olopassword` – Lowercase letters
- `1` – Number
- `!` – Symbol

### Password Complexity Predictability

- Users often follow predictable patterns while creating passwords.
- They commonly place a capital letter at the beginning.
- They may add a number and symbol at the end.
- These familiar patterns are memorable and reused by users.
- Attackers can exploit this predictability to generate password guesses dynamically from wordlists.

## 3. How to Create Custom Rules

Custom Rules are defined in the `john.conf` file.

### Location of john.conf

| Environment | File Location |
|---|---|
| TryHackMe AttackBox | `/opt/john/john.conf` |
| Package manager installation or source build | `/etc/john/john.conf` |

## 4. Custom Rules Syntax

The first line defines the name of the custom rule.

**Example:**

`[List.Rules:THMRules]`

- `List.Rules` – Defines a custom rule section.
- `THMRules` – Name of the custom rule.
- This name is used to call the rule through a John command argument.

### Common Modifiers

| Modifier | Meaning |
|---|---|
| `Az` | Appends defined characters to the end of a word. |
| `A0` | Prepends defined characters to the beginning of a word. |
| `c` | Capitalises the character positionally. |

These modifiers can be combined to define where and how words should be modified.

## 5. Character Sets

Character sets are defined inside square brackets `[ ]`.

| Character Set | Meaning |
|---|---|
| `[0-9]` | Numbers from 0 to 9 |
| `[0]` | Only number 0 |
| `[A-z]` | Uppercase and lowercase letters |
| `[A-Z]` | Only uppercase letters |
| `[a-z]` | Only lowercase letters |
| `[a]` | Only letter a |
| `[!£$%@]` | Symbols !, £, $, %, and @ |

## 6. Complete Custom Rule Example

To generate password guesses matching `Polopassword1!`, assuming `polopassword` is present in the wordlist, we can create the following rule:

**Rule Name:**

`[List.Rules:PoloPassword]`

**Rule Definition:**

`cAz"[0-9] [!£$%@]"`

### Explanation

| Part | Meaning |
|---|---|
| `c` | Capitalises the first letter. |
| `Az` | Appends characters to the end of the word. |
| `[0-9]` | Adds a number from 0 to 9. |
| `[!£$%@]` | Adds one of the listed symbols. |

**Example:**

- Original word: `polopassword`
- Capitalised word: `Polopassword`
- Number and symbol appended: `Polopassword1!`

## 7. Using Custom Rules

We use the `--rule` flag to call a custom rule in John the Ripper.

**Syntax:**

`john --wordlist=[path to wordlist] --rule=RuleName [path to file]`

**Example:**

`john --wordlist=rockyou.txt --rule=PoloPassword hashes.txt`

### Command Explanation

| Command | Meaning |
|---|---|
| `john` | Runs John the Ripper. |
| `--wordlist` | Specifies the wordlist to use. |
| `rockyou.txt` | Existing password wordlist. |
| `--rule=PoloPassword` | Calls the custom rule named PoloPassword. |
| `hashes.txt` | File containing password hashes. |

John applies the specified custom rule to words from the wordlist and generates modified password guesses.

## 8. Existing Custom Rules in Jumbo John

- Jumbo John already contains an extensive collection of custom rules.
- These rules contain modifiers for many common password patterns.
- If custom rule syntax is not working, existing rules can be checked.
- TryHackMe suggests looking around line 678 in the configuration file.

Reference: https://www.openwall.com/john/doc/RULES.shtml

## 9. Important Points

1. Custom Rules allow us to define our own password-mangling patterns.
2. They exploit predictable password complexity patterns.
3. Custom Rules are defined in `john.conf`.
4. `Az` appends characters to the end of a word.
5. `A0` prepends characters to the beginning of a word.
6. `c` capitalises characters positionally.
7. `[0-9]` represents numbers from 0 to 9.
8. `[A-Z]` represents uppercase letters.
9. `--rule=RuleName` is used to call a custom rule.
10. Custom Rules modify existing wordlist words to generate new password guesses.

## 10. TryHackMe Questions and Answers

**Q1. What do custom rules allow us to exploit?**

Answer: Password complexity predictability.

**Q2. What rule would we use to add all capital letters to the end of the word?**

Answer: `Az"[A-Z]"`

**Q3. What flag would we use to call a custom rule called THMRules?**

Answer: `--rule=THMRules`

## 11. Difference Between Single Crack Mode and Custom Rules

| Single Crack Mode | Custom Rules |
|---|---|
| Uses username and available user information. | Uses user-defined password patterns. |
| Generates guesses using username-related information. | Generates guesses by modifying existing wordlist words. |
| Uses `--single`. | Uses `--rule`. |



# Task 08 – Custom Rules Practical (John the Ripper)

## 1. Objective

To create and use a custom password-mangling rule in John the Ripper to generate password guesses and crack a sample MD5 hash.

**Tools Used:**

- Kali Linux
- John the Ripper
- Nano Text Editor
- MD5 Hashing (`md5sum`)

**Practical Folder:** `~/custom-rule-lab`

---

## 2. Create a Practice Directory

**Command:**

```bash
mkdir ~/custom-rule-lab
```

**Meaning:**

- `mkdir` = Make Directory.
- Creates a new directory named `custom-rule-lab`.

Enter the directory:

```bash
cd ~/custom-rule-lab
```

Check the current location:

```bash
pwd
```

---

## 3. Create a Wordlist

**Command:**

```bash
nano words.txt
```

Add the following words:

```text
password
welcome
kali
security
hacker
polopassword
```

Save the file:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

**Meaning:**

- `nano` = Linux command-line text editor.
- `words.txt` = Our custom wordlist.
- John uses these words to generate password guesses.

Verify the wordlist:

```bash
cat words.txt
```

---

## 4. Create a Custom Rule

**Command:**

```bash
nano myrules.conf
```

Add the following rule:

```text
[List.Rules:PoloPassword]
cAz"[0-9][!£$%@]"
```

Save the file using `Ctrl + O` → `Enter` → `Ctrl + X`.

### Custom Rule Explanation

| Part                        | Meaning                       |
| --------------------------- | ----------------------------- |
| `[List.Rules:PoloPassword]` | Defines the custom rule name  |
| `c`                         | Capitalises the first letter  |
| `Az`                        | Appends characters to the end |
| `[0-9]`                     | Numbers from 0 to 9           |
| `[!£$%@]`                   | Listed symbols                |

**Example:**

Original word:

`polopassword`

Generated password example:

`Polopassword2!`

The rule generates different combinations using the specified character sets.

---

## 5. Test the Custom Rule

**Command:**

```bash
john --wordlist=words.txt --rules=PoloPassword --config=myrules.conf --stdout
```

### Command Explanation

| Part                    | Meaning                             |
| ----------------------- | ----------------------------------- |
| `john`                  | Runs John the Ripper                |
| `--wordlist=words.txt`  | Uses our custom wordlist            |
| `--rules=PoloPassword`  | Applies our custom rule             |
| `--config=myrules.conf` | Loads our custom configuration      |
| `--stdout`              | Displays generated password guesses |

**Expected examples:**

```text
Password1!
Welcome1!
Kali1!
Polopassword1!
Polopassword2!
```

**Important:** `--stdout` only displays generated guesses. It does not crack any hashes.

---

## 6. Generate a Sample MD5 Hash

For our controlled practical, we selected the sample password:

`Polopassword2!`

**Command:**

```bash
printf '%s' 'Polopassword2!' | md5sum
```

### Command Explanation

| Part               | Meaning                |                                                  |
| ------------------ | ---------------------- | ------------------------------------------------ |
| `printf`           | Outputs the given text |                                                  |
| `%s`               | Represents a string    |                                                  |
| `'Polopassword2!'` | Sample password        |                                                  |
| \`                 | \`                     | Pipe operator; passes output to the next command |
| `md5sum`           | Generates an MD5 hash  |                                                  |

**Output:**

```text
d4ee9c34877e170cab9be46fbe29b988  -
```

The `-` indicates that the input came from standard input. It is not part of the hash.

We copied only the hash value.

---

## 7. Create the Hash File

**Command:**

```bash
nano hashes.txt
```

Paste the generated hash:

```text
d4ee9c34877e170cab9be46fbe29b988
```

Save the file:

1. `Ctrl + O`
2. `Enter`
3. `Ctrl + X`

Verify the file:

```bash
cat hashes.txt
```

**Meaning:**

- `hashes.txt` contains the sample MD5 hash.
- John will use this file as the target hash input.

---

## 8. Actual Password Cracking Using Custom Rules

**Command:**

```bash
john --format=Raw-MD5 --wordlist=words.txt --rules=PoloPassword --config=myrules.conf hashes.txt
```

### Command Explanation

| Command                 | Meaning                             |
| ----------------------- | ----------------------------------- |
| `john`                  | Runs John the Ripper                |
| `--format=Raw-MD5`      | Specifies the MD5 hash format       |
| `--wordlist=words.txt`  | Uses our wordlist                   |
| `--rules=PoloPassword`  | Applies the custom rule             |
| `--config=myrules.conf` | Loads the custom rule configuration |
| `hashes.txt`            | Contains the target hash            |

### What happened internally?

1. John reads the words from `words.txt`.
2. It applies the `PoloPassword` custom rule.
3. It generates modified password guesses.
4. It calculates hashes of the generated guesses.
5. It compares them with the original MD5 hash.
6. When a matching guess is found, the password is cracked.

---

## 9. Display the Cracked Password

**Command:**

```bash
john --show --format=Raw-MD5 hashes.txt
```

**Meaning:**

- `john --show` = Displays previously cracked passwords.
- `--format=Raw-MD5` = Specifies the hash format.
- `hashes.txt` = Target hash file.

**Successful Result:**

```text
Polopassword2!
```

### Practical Result

| Detail                   | Value                              |
| ------------------------ | ---------------------------------- |
| Original sample password | `Polopassword2!`                   |
| Hash format              | Raw-MD5                            |
| MD5 hash                 | `d4ee9c34877e170cab9be46fbe29b988` |
| Wordlist                 | `words.txt`                        |
| Custom rule              | `PoloPassword`                     |
| Configuration file       | `myrules.conf`                     |
| Result                   | Successfully cracked               |

---


# Task 09 – Cracking Password-Protected ZIP Files | John the Ripper

## 1. Objective

In this task, we learn how to crack password-protected ZIP files using John the Ripper.

John cannot directly use a ZIP file as its input. First, we use a tool called `zip2john` to extract the password hash information from the ZIP file. Then we give that information to John for password cracking.

## 2. What is Zip2John?

`zip2john` is a tool included in the John the Ripper suite.

**Purpose:** It extracts password hash information from a password-protected ZIP file and converts it into a format that John the Ripper can understand.

### Syntax

```bash
zip2john [options] [zip file] > [output file]
```

### Example

```bash
zip2john zipfile.zip > zip_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `zip2john` | Extracts hash information from the ZIP file |
| `zipfile.zip` | Input ZIP file |
| `>` | Redirects command output into a file |
| `zip_hash.txt` | Output file containing hash information |

**Important:** The `>` symbol saves the output into a file instead of displaying all of it in the terminal.

## 3. Cracking ZIP Password Using John

After extracting the hash information, we can provide the output file to John the Ripper.

### Syntax

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `john` | Starts John the Ripper |
| `--wordlist` | Specifies the wordlist |
| `/usr/share/wordlists/rockyou.txt` | Path of the RockYou wordlist |
| `zip_hash.txt` | Extracted ZIP hash information |

John tests possible passwords from the wordlist against the ZIP password hash.

If the correct password is present in the wordlist, John can recover it.

## 4. Practical – TryHackMe Task 09

### Step 1: Navigate to the Task 09 directory

```bash
cd ~/Downloads/John-the-Ripper-The-Basics/Task09
```

This command opens the Task09 folder.

### Step 2: Extract hash information from the ZIP file

Our ZIP file name was `secure.zip`.

```bash
zip2john secure.zip > zip-hash.txt
```

**What happened?**

- `secure.zip` was processed by zip2john.
- Password hash information was extracted.
- The output was saved in `zip-hash.txt`.

The terminal displayed information similar to:

```text
secure.zip/zippy/flag.txt
PKZIP Encr: 2b chk
```

This indicated that zip2john had processed the ZIP file and found encrypted content.

**Note:** At this stage, the password was not cracked. Only the hash information was extracted.

### Step 3: Crack the ZIP password

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt zip-hash.txt
```

**What happened?**

- John read the extracted hash information.
- It tested password candidates from RockYou.
- It successfully recovered the password.

### Practical Result

```text
Recovered Password: pass123
```

<badge color="success">Password successfully cracked</badge>

## 5. How to View the Flag Inside the ZIP File

After recovering the password, we can access the ZIP contents.

There are two methods.

### Method 1: Extract the ZIP file

```bash
unzip secure.zip
```

Enter the recovered password when prompted:

```text
pass123
```

This extracts the files from the ZIP archive.

Now read the flag file:

```bash
cat zippy/flag.txt
```

**Explanation:**

- `unzip secure.zip` → Extracts the ZIP contents.
- `cat zippy/flag.txt` → Displays the content of flag.txt.

### Method 2: Display the file without extracting it

```bash
unzip -p secure.zip zippy/flag.txt
```

**Explanation:**

- `unzip` → ZIP utility.
- `-p` → Prints the file content to the terminal.
- `secure.zip` → ZIP archive.
- `zippy/flag.txt` → File inside the ZIP archive.

This command displays the flag directly without extracting the file.

**Note:** The actual flag value is the output displayed by this command.

## 6. Complete Practical Workflow

```text
Password-Protected ZIP File
          |
          v
       zip2john
          |
          v
      zip-hash.txt
          |
          v
   John the Ripper
          |
          v
   RockYou Wordlist
          |
          v
   Password Recovered
          |
          v
        pass123
          |
          v
   Open / Extract ZIP
          |
          v
     Read flag.txt
```

## 7. Difference Between zip2john and John

| zip2john | John the Ripper |
|---|---|
| Extracts hash information from a ZIP file | Attempts to crack the password |
| Converts ZIP information into John-readable format | Tests password candidates |
| Used before cracking | Used for actual cracking |

# Task – Cracking a Password-Protected RAR Archive | John the Ripper

## 1. Objective

In this task, we learn how to crack password-protected RAR archives using John the Ripper.

RAR files are compressed archives created using WinRAR. Similar to ZIP files, RAR files can contain multiple files and folders. They can also be password-protected.

John cannot directly use a RAR archive for password cracking. First, we use `rar2john` to extract the password hash information. Then we provide that information to John the Ripper.

## 2. What is a RAR File?

A RAR file is a compressed archive used to store multiple files and folders in a single file.

Example:

```text
secure.rar
```

A RAR archive can contain:
- Images
- Documents
- Text files
- Folders
- Other files

A RAR file can also be protected with a password.

### ZIP vs RAR

| ZIP | RAR |
|---|---|
| `.zip` extension | `.rar` extension |
| ZIP archive format | RAR archive format |
| `zip2john` | `rar2john` |
| Used for compression | Used for compression |

## 3. What is Rar2John?

`rar2john` is a tool included in the John the Ripper suite.

**Purpose:** It extracts password hash information from a password-protected RAR file and converts it into a format that John the Ripper can understand.

### Syntax

```bash
rar2john [rar file] > [output file]
```

### Example

```bash
rar2john rarfile.rar > rar_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `rar2john` | Extracts hash information from a RAR file |
| `rarfile.rar` | Input RAR archive |
| `>` | Redirects command output into a file |
| `rar_hash.txt` | Output file containing hash information |

The THM example also uses this path:

```bash
/opt/john/rar2john rarfile.rar > rar_hash.txt
```

Depending on the Kali installation, `rar2john` may also be available directly as a command.

## 4. Cracking RAR Password Using John

After extracting the hash information, we give the output file to John the Ripper.

### Command

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `john` | Starts John the Ripper |
| `--wordlist` | Specifies the password wordlist |
| `/usr/share/wordlists/rockyou.txt` | Path of the RockYou wordlist |
| `rar_hash.txt` | Extracted RAR hash information |

John tests possible passwords from the wordlist against the RAR hash.

If the correct password is present in the wordlist, John can recover it.

## 5. Practical Workflow

### Step 1: Navigate to the Task Directory

Go to the directory containing your RAR file.

```bash
cd ~/Downloads/John-the-Ripper-The-Basics/Task10
```

*Note: Replace the directory name if your RAR task uses a different folder.*

### Step 2: Check Available Files

```bash
ls
```

This displays the files and folders in the current directory.

### Step 3: Extract Hash Information Using Rar2John

```bash
rar2john secure.rar > rar_hash.txt
```

**What happens?**

- `secure.rar` is processed by rar2john.
- Password hash information is extracted.
- The output is saved in `rar_hash.txt`.

At this stage, the password is not cracked. Only hash information is extracted.

### Step 4: Crack the RAR Password

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
```

John tests password candidates from RockYou.

If the password is found, John displays the recovered password.

### Step 5: Display the Recovered Password

```bash
john --show rar_hash.txt
```

This displays previously recovered passwords saved by John.

## 6. How to Check the Contents of a RAR File

After recovering the password, we can access the files inside the RAR archive.

### Method 1: List Files Inside the RAR Archive

```bash
unrar l secure.rar
```

This displays the names of files and folders inside the RAR archive.

### Method 2: Extract the RAR Archive

```bash
unrar x secure.rar
```

- `unrar` → RAR archive utility.
- `x` → Extracts files while preserving their directory structure.
- `secure.rar` → Input RAR archive.

If prompted, enter the recovered password.

### Step 7: Find the Flag File

```bash
find . -name "flag.txt"
```

This searches for a file named `flag.txt` in the current directory and its subdirectories.

### Step 8: Read the Flag

If the file is directly inside the current directory:

```bash
cat flag.txt
```

If it is inside a folder:

```bash
cat foldername/flag.txt
```

The output displayed by `cat` is the flag content to submit to TryHackMe.

## 7. Complete Practical Workflow

```text
Password-Protected RAR File
            |
            v
         rar2john
            |
            v
       rar_hash.txt
            |
            v
     John the Ripper
            |
            v
      RockYou Wordlist
            |
            v
     Password Recovered
            |
            v
       Extract RAR File
            |
            v
        Find flag.txt
            |
            v
        Read Flag
```
<img width="633" height="511" alt="image" src="https://github.com/user-attachments/assets/701d861c-d7f3-4b02-8086-dc066d4d324c" />
<img width="606" height="237" alt="image" src="https://github.com/user-attachments/assets/5ec553c7-755e-40a2-9a59-096c11ef7279" />


## 8. ZIP vs RAR Password Cracking

| ZIP Cracking | RAR Cracking |
|---|---|
| `zip2john` | `rar2john` |
| `secure.zip` | `secure.rar` |
| `zip-hash.txt` | `rar_hash.txt` |
| John the Ripper | John the Ripper |
| `unzip` | `unrar` |

The main difference is the extraction tool used for obtaining hash information.




# Task 11 – Cracking SSH Key Passwords | John the Ripper

## 1. Objective

In this task, we learn how to crack the password (passphrase) of an SSH private key using John the Ripper.

SSH private keys are used for key-based authentication to log in to remote machines. A private key can be protected with a passphrase.

In this task, we use `ssh2john` to extract hash information from the private key and then use John the Ripper to attempt to recover its passphrase.

## 2. What is SSH?

SSH stands for **Secure Shell**.

SSH is a network protocol used to securely connect to and manage a remote computer over a network.

Example:

A user can connect to a remote Linux server from their Kali Linux machine using SSH.

There are two common SSH authentication methods:

1. Password-based authentication
2. Key-based authentication

## 3. What is SSH Key-Based Authentication?

SSH key-based authentication uses a pair of cryptographic keys:

### Private Key – `id_rsa`

- It is kept secret by the user.
- It is used during SSH authentication.
- It should be protected carefully.
- It can be encrypted with a passphrase.

### Public Key – `id_rsa.pub`

- It is placed on the remote server.
- It is used by the server to verify the user's authentication.

| Private Key | Public Key |
|---|---|
| `id_rsa` | `id_rsa.pub` |
| Kept secret | Configured on remote server |
| Used by the client | Used by the server for verification |

## 4. What is an SSH Private Key Passphrase?

A passphrase is an additional password used to protect the private key.

When a user tries to use a passphrase-protected private key, SSH may ask for the passphrase to unlock it.

### Important Difference

| SSH Login Password | SSH Private Key Passphrase |
|---|---|
| Used to authenticate to a remote server | Used to unlock the private key |
| Related to the remote account | Protects the private key file |

**In this task, we are recovering the private key passphrase, not the remote server's login password.**

## 5. What is SSH2John?

`ssh2john` is a tool included in the John the Ripper suite.

**Purpose:** It converts an SSH private key (`id_rsa`) into hash information that John the Ripper can understand.

### Syntax

```bash
ssh2john [id_rsa private key file] > [output file]
```

### Example

```bash
ssh2john id_rsa > id_rsa_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `ssh2john` | Invokes the SSH conversion tool |
| `id_rsa` | Input private key file |
| `>` | Redirects output into a file |
| `id_rsa_hash.txt` | Output file containing hash information |

### Alternative Python Script

If `ssh2john` is not directly available, Kali can use:

```bash
python /usr/share/john/ssh2john.py id_rsa > id_rsa_hash.txt
```

The TryHackMe instructions also mention the script at:

```bash
/opt/john/ssh2john.py
```

**Note:** We used the direct `ssh2john` command in our Kali practical, so Python was not required.

## 6. Cracking SSH Private Key Password Using John

After extracting the hash information, we give the output file to John the Ripper.

### Command

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```

### Command Explanation

| Part | Meaning |
|---|---|
| `john` | Starts John the Ripper |
| `--wordlist` | Specifies the password wordlist |
| `/usr/share/wordlists/rockyou.txt` | Path to the RockYou wordlist |
| `id_rsa_hash.txt` | Extracted SSH hash information |

John tests possible passphrases from the wordlist against the extracted hash.

If the correct passphrase is present in the wordlist, John can recover it.

## 7. Practical – TryHackMe Task 11

### Step 1: Navigate to Task11 Directory

```bash
cd ~/Downloads/John-the-Ripper-The-Basics/Task11
```

This opens the Task11 directory.

### Step 2: Check Available Files

```bash
ls
```

This displays the files inside the directory.

We need the `id_rsa` private key file.

### Step 3: Extract Hash Information

We used the direct `ssh2john` command:

```bash
ssh2john id_rsa > id_rsa_hash.txt
```

**What happened?**

- `ssh2john` processed the private key.
- It extracted password verification information.
- It saved the output in `id_rsa_hash.txt`.

At this stage, the passphrase was not yet cracked.

### Step 4: Crack the Passphrase

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```

John tested possible passphrases from the RockYou wordlist.

### Step 5: Display the Recovered Passphrase

```bash
john --show id_rsa_hash.txt
```

This displays the previously recovered passphrase stored by John.

## 8. How to View the Private Key Content

To view the contents of the private key file:

```bash
cat id_rsa
```

The file usually contains a structure similar to:

```text
-----BEGIN OPENSSH PRIVATE KEY-----
...
-----END OPENSSH PRIVATE KEY-----
```

**Important:** `cat` only displays the key file. It does not unlock the private key.

### Verify the Passphrase

```bash
ssh-keygen -y -f id_rsa
```

This command asks for the private key passphrase.

Enter the recovered passphrase. If correct, it prints the corresponding public key.

## 9. Complete Practical Workflow

```text
Password-Protected SSH Private Key
              |
              v
            id_rsa
              |
              v
           ssh2john
              |
              v
        id_rsa_hash.txt
              |
              v
       John the Ripper
              |
              v
       RockYou Wordlist
              |
              v
      Passphrase Recovered
              |
              v
         john --show
              |
              v
       View Recovered Result
```

## 10. ZIP vs RAR vs SSH Key Cracking

| File Type | Conversion Tool | Output File |
|---|---|---|
| ZIP | `zip2john` | `zip-hash.txt` |
| RAR | `rar2john` | `rar_hash.txt` |
| SSH Private Key | `ssh2john` | `id_rsa_hash.txt` |

The basic process is the same:

1. Convert the protected file into John-readable hash information.
2. Save the output in a separate file.
3. Give the file to John.
4. Use a wordlist to test possible passwords.

