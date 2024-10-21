# Welcome to the HTB Challenges SPG Cryptografi

![image](https://github.com/user-attachments/assets/7542a97b-07fd-428c-863d-c1abd004327f)


**About Challenge**
After successfully joining the academy, there is a process where you have to log in to eclass in order to access notes in each class and get the current updates for the ongoing prank labs. When you attempt to log in, though, your browser crashes, and all your files get encrypted. This is yet another prank for the newcomers. The only thing provided is the password generator script. Can you crack it, unlock your files, and log in to the spooky platform?

here I will give directions to find the flag in the HTB challenge.
When starting we will be given 1 file that says SPG. Please extract it to get a file called crypto_spg.
oh yeah, the password is **hackthebox**

![Screenshot 2024-10-22 001527](https://github.com/user-attachments/assets/dacd6d37-a449-4092-b9df-7961a94038db)

OK, after that, let's open the crypto_spg file and we will find 2 files, namely output and source

![Screenshot 2024-10-22 002059](https://github.com/user-attachments/assets/a37097ed-f871-4c1d-a918-223ece003690)

We are given the Python source code used to encrypt the flag:

![Screenshot 2024-10-22 002517](https://github.com/user-attachments/assets/68251788-41ad-4ef6-8900-7e97ec32fb49)

_This Python code is part of a cryptography challenge, which involves generating a password and encrypting a flag using AES encryption. Let’s break it down step by step._
***
and we are also given a password and a flag to crack:

Your Password : t*!zGnf#LKO~drVQc@n%oFFZyvhvGZq8zbfXKvE1#*R%uh*$M6c$zrxWedrAENFJB7xz0ps4zh94EwZOnVT9&h

Encrypted Flag : GKLlVVw9uz/QzqKiBPAvdLA+QyRqyctsPJ/tx8Ac2hIUl8/kJaEvHthHUuwFDRCs
***

Source code analysis
Basically, the script takes a secret value MASTER_KEY and generates a password based on it. Then, the value of MASTER_KEY is used to derive an AES key using SHA256 to encrypt the flag. That’s what we have in main:

![image](https://github.com/user-attachments/assets/15d2bfbe-beb3-4e5a-8e3f-bf95f58ed85c)

Therefore, the objective is to find out the value of MASTER_KEY, so that we can derive the same AES key and decrypt the ciphertext.

To achieve this, we must use the generated password, which comes from generate_password:


![image](https://github.com/user-attachments/assets/474f823b-c633-48a3-90e1-d3c920d51f5c)

As we can see, it takes MASTER_KEY(interpreted as a little-endian integer) to select a random character from the ALPHABET

![image](https://github.com/user-attachments/assets/54910d94-83b2-4886-a3f3-3375da5232ed)

The key point is that if the bit is 1, the character is taken randomly from the first half of ALPHABET, whereas if the bit is 0, the character is taken from the second half.

## Solution

### Imports
The code imports several modules:

1. hashlib: used for creating SHA-256 hashes.

2. string and random: used for creating the password from a character set.

3. Crypto.Cipher and Crypto.Util.Padding from pycryptodome: used for AES encryption and padding.

4. base64: used to encode the encrypted data for easy storage or transmission.


This challenge requires the participant to decrypt the AES-encrypted flag using the MASTER_KEY and password, likely by reversing or recovering the key from clues in the challenge. The provided generate_password() function suggests that the structure of the password can give hints about the key used for encryption.

![image](https://github.com/user-attachments/assets/ba66c532-7ffe-444e-adee-c33ef55cfc6a)

Now we can use this main function to find MASTER_KEY and decrypt the ciphertext:

![image](https://github.com/user-attachments/assets/460a5725-2527-4b9d-9f7c-d19a32b5cd74)


now we just have to run it to get the flag:

![image](https://github.com/user-attachments/assets/cb6436a1-bc36-48df-a2ae-6a65c4e4bbc9)

Thank you for reading, happy hacking :)


