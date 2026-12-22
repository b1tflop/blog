---
layout: post
title: Providing confidentiality with encryption
tags: [cryptography]
---

Let's imagine again an exchange between Alice and Bob over the internet. 
Encryption provides **confidentiality** in protected data exchanged between Alice and Bob.
Encryption's responsibility is ensuring that no intermediate entity can ascertain
protected contents in the messages exchanged between Bob and Alice.

We'll distinguish between two categories of encryption:
1. **Symmetric encryption**, and
2. **Asymmetric encryption**.

When encrypting or decrypting data, a common concept is that of a *key*: a random-looking value
used to encrypt and/or decrypt message contents. This is a relevant idea in both symmetric
and asymmetric encryption, although there is a difference in their usage in each case.

# Symmetric encryption
With symmetric encryption, you use a single secret key which covers encryption and decryption. 
Given the secret key, a party can encrypt plaintext (unencrypted, plain data) 
or decrypt ciphertext (already encrypted data), provided the key used for encryption and decryption is identical. 
If you use the same key and algorithm as for encryption on a ciphertext, the result is 
the corresponding plaintext.

![Symmetric encryption simplified]({{ "/assets/image/symmetric-encryption-simple.png" | relative_url }})

## Symmetric encryption algorithm categories
I'll describe two categories of symmetric encryption algorithm relevant to us:
1. **Block ciphers**;
2. **Stream ciphers**.

### Block ciphers
A *block cipher* takes a fixed-size block and a secret key, and outputs a fixed-sized
output deterministically.

Using a block cipher on a **plaintext** block of size *n* bits, the output of the block cipher function
is its corresponding **ciphertext** of size *n* bits.

The most common block cipher in use today is the *Advanced Encryption Standard* (AES).

A block cipher is a form of **permutation**; for a given key and plaintext, a block cipher can produce
exactly one ciphertext: another arrangement of *n* bits.
The function must also be invertible; given a ciphertext and the same key used for its encryption, 
the block cipher can produce exactly the corresponding plaintext.
Note that if you take out the restriction on input and output sizes, this describes generically
the mechanism of symmetric encryption algorithms as a whole.

Because block ciphers take fixed-size blocks as input, it's necessary to repeatedly apply the block cipher
function on subsequent plaintext segments for inputs which exceed the block size. 
For instance, if Bob wants to encrypt a 512-bit plaintext, he must start by encrypting the first segment equal to the
block size (bits `0..n-1`, where `n` is the block size). For subsequent blocks, he must repeat this process until
he has a 512-bit ciphertext.

A good block cipher is deterministic for a given block but not predictable; a given
input should always yield the same output from a block cipher function. If a sender flips even a single bit in 
the plaintext or ciphertext input, the output should look independent to what was output before the flip.

![Block ciphers in their basic application]({{ "/assets/image/blockcipher-example.png" | relative_url }})

#### Block cipher modes
The deterministic nature of block ciphers can present an issue, however, as repeatedly applying a block cipher
to plaintext blocks can reveal patterns in the plaintext. A client treats each *n*-bit block of input as entirely 
independent. 

For example, if bits `[0, n-1]` are identical to bits `[n, 2n-1]`, applying a block cipher
independently on two identical plaintext blocks yields identical ciphertext blocks.
An unintended observer therefore observes that these blocks must have been identical in the plaintext, even if
the exact meaning of these ciphertext blocks is still obfuscated. Information surrounding what the data
might represent therefore leaks, which is not desirable.

We therefore consider how we can do better: that's where block cipher **modes** come in. 
Using a block cipher to encrypt each block independently, as we've done thus far, is the 
*Electronic Codebook (ECB)* mode. 

Instead, we can use the *Cipher Block Chaining (CBC)* mode. This introduces an
*Initialisation Vector (IV)*, which is a random-looking sequence of bits in length matching the cipher's
block size. When using AES in CBC mode, for example, the IV is 128 bits. Both parties in the exchange must
know the IV in order to encrypt or decrypt a message. When Bob would like to encrypt a message, he includes
the IV he used in encryption (in cleartext) alongside the encrypted message content that he sends.
Provided Alice possesses the same secret key, she can use the secret key and the IV which Bob sent to
decrypt the ciphertext.
If Alice would like to send an encrypted message back to Bob, she can herself generate an IV and use it
for encryption. When she sends the encrypted message content to Bob, she includes the IV alongside 
the encrypted message content, so that Bob can decrypt that message.

For encryption, the IV is **exclusive OR**'d (*XOR*) with the first input block before
passing through the AES function. For subsequent blocks, the encrypted output of the previous block
(which, in case of AES, is likewise 128 bits) is then XOR'd with the input for the current block.
For decryption, this process is effectively reversed: the client uses AES first to decrypt the block, 
and this is then XOR'd with the IV or previous ciphertext block. This means that repeated plaintext
blocks result in different ciphertext blocks, so patterns in the plaintext cannot leak in the ciphertext.

![Using AES in CBC mode]({{ "/assets/image/cbc-enc-dec-tikz.png" | relative_url }})

Sending the IV in cleartext is not problematic, but it is important that the IV value be unpredictable,
and that it is different for each message in an exchange. Never re-use an IV; it functions as a kind of
"number used once" (nonce), which is a common concept in cryptography.

#### Input size and padding
Another consideration when using a block cipher is that it is likely that a given plaintext message
has a length which is not evenly divisible by the block size. In this case, the encrypting client must "pad"
the plaintext (append extra bits) until it is evenly divisible by the block size. The decrypting client can
then remove this padding after decryption, provided it is clear where padding starts and ends.

The *Public-Key Cryptography Standards* (PKCS) is a set of specifications pertinent to cryptography which
have been widely adopted. It defines a common padding scheme in [PKCS#7](https://en.wikipedia.org/wiki/PKCS_7):
1. Calculate the number of bytes necessary for padding, *p*.
2. For each byte appended in padding, its value must be equal to *p*.

For example, imagine that Bob must append four padding bytes to his plaintext so that it is evenly divisible by the block size for encryption.
In this case, he must set all padding bytes all bytes to this value, 8-bit integer 4. Bob therefore appends the following bytes to his plaintext:
`0b0100`, `0b0100`, `0b0100`, `0b0100` (where `0b0100` is the binary integer representation of 4, each with leading zeroes to match eight bits per byte).

### Stream ciphers

