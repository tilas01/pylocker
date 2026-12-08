
# pylocker
An easy-to-use python application to encrypt/decrypt files.

---

### Notice regarding Post Quantum Secure Encryption

**I do not recommend using this project to store data** as it **does not implement PQS (Post Quantum Secure) Encryption** which may be a future requirement for reliably securely encrypting data that is not possible to decrypt, as of writing this.

If you use this project anyway your files **could be vulnerable** to a **harvest now, decrypt later attack**, meaning anything encrypted with this program could be decrypted by anyone who has the encrypted file data harvested **if** the encryption used by sdcrypt eventually becomes no longer impossible to decrypt without the correct key and salt by using Quantum Computing as well as recent advancements in AI and any other contributing factors leading to the encryption being defeated, I am not responsible for this, you have been warned.

---

### Notice regarding outdated encryption algorithms that are not PQS.

This script saves your password hash and randomly generated salt locally, meaning an attacker with access to your machine can easily use a GPU to brute force the password offline with no rate-limiting.
It also uses older algorithms that are easier to brute-force the password for encryption with the salt being on the disk also for the password hash.
Due to the **weaker algorithms used by this script it takes far less compute and therefore overall time than it generally would to brute-force the password to decrypt your data than if it was using the latest and most secure algorithms made with all protocols made with PQS in mind.**

---

# Project Update

This repo is being replaced by [`sdcrypt`](https://www.github.com/tilas01/sdcrypt) I will keep this repo up but it will no longer be updated. If you wish to continue using this tool I recommend you switch to [`sdcrypt`](https://www.github.com/tilas01/sdcrypt).

You can move programs by copy and pasting your "config" folder into the [`sdcrypt`](https://www.github.com/tilas01/sdcrypt) path.

[`sdcrypt`](https://www.github.com/tilas01/sdcrypt) Improvements:

* Recursive Encryption/Decryption

* Folder name encryption

* Better code

* More reliable

* Clearer errors

* Minor modifications to UI

* Will receive any changes I make

The only reason I would recommend you not to switch is if you need folder encryption that is not recursive or that does not encrypt the folders names as these features are not toggleable (yet).

![pylockerdemo](img/pylockerdemo.gif)

Contents
========

 * [Disclaimer](#Disclaimer)
 * [Why?](#why)
 * [Requirements](#requirements)
 * [Installation](#installation)
 * [Use](#use)
 * [Features](#features)
 * [Note](#note)
 * [To-Do](#to-do)
 * [License](#license)

### Disclaimer
---
Use this program at your own risk. I am not responsible your data. Always keep a backup

### Why?
---
Mostly for fun/learning but also to provide a simple tool for cryptographically secure encryption/decryption in python.

### Requirements
---
To use this program you will require [`python`](https://www.python.org/) 3.9 or higher

### Installation
---
Install with [`git`](https://git-scm.com/)
```
$ git clone https://github.com/tilas0/pylocker.git
$ cd pylocker
$ pip3 install -r requirements.txt
$ python3 main.py
```

### Use
---
To reset your password:

``
Ensure all files are in a decrypted state. Then delete the "hash" file located in the config directory.
``

To reset your salt:

``
Ensure all files are in a decrypted state. Then delete the "hash" and "salt" files located in the config directory. This will also reset your password.
``

To use a backed up salt:

``
Create a "config" directory in the same location as pylocker. Then in that config directory create an extensionless file named "salt" and put the salt into that file.
``


### Features
---
- Cryptographically secure encryption/decryption, password hashing and salt generation
- Any file or folder can be encrypted
- Filename encryption/decryption
- Password input is not displayed
- Cross-platform support

### Note
---
Recursive encryption/decryption is not supported.

### To-Do
---
- Command-line arguments
- ASCII Art
- Graphical UI

### License
---
Licensed under the [MIT License](LICENSE)
