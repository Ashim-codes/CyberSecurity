# Caesar Cipher -- Cyber Security Lab Report

## 1. Experiment Title

Implementation of Caesar Cipher for Encryption and Decryption Using Python

## 2. Objectives

The objectives of this experiment are:

1. To understand the basic concepts of classical cryptography.
2. To study the working principle of the Caesar Cipher.
3. To implement encryption and decryption using Python.
4. To understand the role of a secret key in cryptography.
5. To develop a menu-driven Python program for encryption and decryption.

## 3. Introduction

Cryptography is the technique of securing information by converting readable data into an unreadable format to prevent unauthorized access. It plays an important role in maintaining the confidentiality and security of information during communication.

Caesar Cipher is one of the simplest and oldest encryption techniques. It is a type of substitution cipher in which each letter in the plaintext is replaced by another letter at a fixed number of positions down the alphabet.

It is named after Julius Caesar, who is traditionally associated with using this technique to communicate securely.

In Caesar Cipher, a numerical key determines how many positions each character is shifted. The same key is used for both encryption and decryption.

## 4. Theory

Caesar Cipher is a monoalphabetic substitution cipher. It replaces each alphabetic character with another character based on a fixed shift value.

For example, if the key is 3:

Plaintext: A B C D E

Ciphertext: D E F G H

Each character is shifted three positions forward.

### Encryption Formula

\[
C = (P + K) \bmod 26
\]

### Decryption Formula

\[
P = (C - K) \bmod 26
\]

Where:

- **P** = Position of the plaintext character.
- **C** = Position of the ciphertext character.
- **K** = Secret key (shift value).
- **26** = Total number of letters in the English alphabet.

The modulo operation ensures that shifting continues from the beginning of the alphabet after reaching Z.

## 5. Working Principle

Caesar Cipher works in two main stages.

### A. Encryption

1. Take the plaintext as input.
2. Take the shift key from the user.
3. Convert each alphabetic character into its corresponding numerical position.
4. Shift the position forward according to the key.
5. Apply modulo 26 to keep the result within the alphabet range.
6. Convert the resulting position back into a character.
7. Display the encrypted message (ciphertext).

### B. Decryption

1. Take the ciphertext as input.
2. Take the same shift key used during encryption.
3. Convert each character into its numerical position.
4. Shift the position backward according to the key.
5. Apply modulo 26.
6. Convert the resulting position back into a character.
7. Display the original message (plaintext).

## 6. Algorithm

1. Start the program.
2. Display the menu:
   - 1. Encryption
   - 2. Decryption
   - 3. Exit
3. Read the user's choice.
4. If the choice is 1:
   - Read plaintext.
   - Read the shift key.
   - Apply the encryption formula.
   - Display ciphertext.
5. If the choice is 2:
   - Read ciphertext.
   - Read the shift key.
   - Apply the decryption formula.
   - Display plaintext.
6. If the choice is 3, terminate the program.
7. Otherwise, display an invalid choice message.
8. Repeat the process until the user selects Exit.
9. Stop.
