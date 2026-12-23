# Lab Report: Polyalphabetic Cipher (Vigenère Cipher)

## 1. Objective

- To understand the working of substitution ciphers.
- To understand the difference between monoalphabetic and polyalphabetic ciphers.
- To implement the polyalphabetic (Vigenère) cipher in Python for encryption and decryption.
- To analyse its strengths and weaknesses.

## 2. Theory

### 2.1 Polyalphabetic Cipher

A polyalphabetic cipher is a substitution cipher that uses **more than one substitution alphabet**. Unlike the Caesar cipher, where every letter is shifted by the same amount, here the shift changes from letter to letter, so the same plaintext letter can produce different ciphertext letters.

The **Vigenère cipher** is the best-known example. It uses a keyword that is repeated along the length of the plaintext. Each key letter gives a shift value (A = 0, B = 1, ..., Z = 25).

### 2.2 Formulas

**Encryption:**

$$
C_i = (P_i + K_i) \bmod 26
$$

**Decryption:**

$$
P_i = (C_i - K_i) \bmod 26
$$

Where:

- `P_i` = i-th plaintext letter (0-25).
- `K_i` = i-th key letter (0-25), with the key repeated as needed.
- `C_i` = i-th ciphertext letter (0-25).

### 2.3 Worked Example

**Plaintext:** `ATTACKATDAWN`

**Key:** `LEMON`

| **Plaintext** | **A** | **T** | **T** | **A** | **C** | **K** | **A** | **T** | **D** | **A** | **W** | **N** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Key (repeated)** | L | E | M | O | N | L | E | M | O | N | L | E |
| **Ciphertext** | L | X | F | O | P | V | E | F | R | N | H | R |

**Ciphertext:** `LXFOPVEFRNHR`

Notice that the plaintext `A` becomes `L`, `O`, `E` and `N` at different positions, and `T` becomes `X` and `F`. This hides letter frequencies.

## 3. Requirements

- Python 3.x
- No external libraries

## 4. Algorithm

### A. Encryption

1. Read the plaintext and the key; convert both to uppercase.
2. For each plaintext letter at position `i`, take the key letter at position `i mod len(key)`.
3. Convert both letters to numbers 0-25 (`ord(ch) - ord('A')`).
4. Compute `c = (p + k) mod 26`.
5. Convert `c` back to a letter and append it to the ciphertext.

### B. Decryption

1. Convert ciphertext and key to uppercase.
2. For each ciphertext letter, take the corresponding repeated key letter.
3. Compute `p = (c - k) mod 26`.
4. Convert `p` back to a letter and append it to the plaintext.
