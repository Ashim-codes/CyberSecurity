# Caesar Cipher -- Cyber Security Lab Report 

## 1. Experiment Title
Implementation of Caesar Cipher for Encryption and Decryption Using Python

## 2. Objectives
The objectives of this experiment are:
To understand the basic concepts of classical cryptography.
To study the working principle of the Caesar Cipher.
To implement encryption and decryption using Python.
To understand the role of a secret key in cryptography.
To develop a menu-driven Python program for encryption and decryption.

## 3. Introduction
Cryptography is the technique of securing information by converting readabledata into 
an unreadable format to prevent unauthorized access. It plays an importantrole in maintaining
the confidentiality and security of information during communication.
Caesar Cipher is one of the simplest and oldest encryption techniques. It is a type of 
substitution cipher in which each letter in the plaintext is replaced by another letter
at a fixed number of positions down the alphabet.
It is named after Julius Caesar, who is traditionally associated with using this
technique to communicate securely.
In Caesar Cipher, a numerical key determines how many positions each character is shifted.
The same key is used for both encryption and decryption.

## 4. Theory
Caesar Cipher is a monoalphabetic substitution cipher. It replaces each alphabetic character with
another character based on a fixed shift value.
For example, if the key is 3:
Plaintext A B C D E
Ciphertext D E F G H
Each character is shifted three positions forward.

Encryption Formula
[ C = (P + K) \bmod 26{=tex} ]

Decryption Formula
[ P = (C - K) \bmod 26{=tex} ]
Where:
P = Position of the plaintext character.
C = Position of the ciphertext character.
K = Secret key (shift value).
26 = Total number of letters in the English alphabet.
The modulo operation ensures that shifting continues from the beginning of the alphabet after reaching Z.

## 5. Working Principle
Caesar Cipher works in two main stages.

### A. Encryption
Take the plaintext as input.
Take the shift key from the user.
Convert each alphabetic character into its corresponding numerical position.
Shift the position forward according to the key.
Apply modulo 26 to keep the result within the alphabet range.
Convert the resulting position back into a character.
Display the encrypted message (ciphertext).
### B. Decryption
Take the ciphertext as input.
Take the same shift key used during encryption.
Convert each character into its numerical position.
Shift the position backward according to the key.
Apply modulo 26.
Convert the resulting position back into a character.
Display the original message (plaintext).

## 6. Algorithm
Start the program.
Display the menu:
       a. Encryption
       b. Decryption
       c. Exit
Read the user's choice.
If the choice is 1:
      Read plaintext.
      Read the shift key.
      Apply the encryption formula.
      Display ciphertext.
If the choice is 2:
      Read ciphertext.
      Read the shift key.
      Apply the decryption formula.
      Display plaintext.
If the choice is 3, terminate the program.
Otherwise, display an invalid choice message.
Repeat the process until the user selects Exit.
Stop.
