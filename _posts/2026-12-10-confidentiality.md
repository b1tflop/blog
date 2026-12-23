---
layout: post
title: Providing confidentiality with encryption
tags: [cryptography]
math: true
---
## Introduction

Imagine again an exchange between Alice and Bob over the internet.
Encryption provides **confidentiality**. When Alice and Bob wish to exchange data,
encryption's responsibility is ensuring that no intermediate entity can understand
protected contents in the messages exchanged between Alice and Bob.

We'll distinguish between two categories of encryption:

1. **Symmetric encryption**, and
2. **Asymmetric encryption**.

When encrypting or decrypting data, a common concept is that of a *key*: a
random-looking value used to encrypt and/or decrypt message contents.
This is a relevant idea in both symmetric and asymmetric encryption,
although there is a difference in their usage in each case.

## Symmetric encryption

For symmetric encryption, a single secret key is used. This key covers
encryption and decryption.
Given the secret key, a party can encrypt plaintext (unencrypted, plain data)
or decrypt ciphertext (already encrypted data), provided the key used for
encryption and decryption is identical.
If the same key and algorithm used for encryption are used on a ciphertext,
the result is the corresponding plaintext.

![Symmetric encryption simplified]({{ "/assets/image/symmetric-encryption-simple.png" | relative_url }})

### Symmetric encryption algorithm categories

I'll describe two categories of symmetric encryption algorithm relevant to us:

1. **Block ciphers**;
2. **Stream ciphers**.

#### Block ciphers

A *block cipher* takes a fixed-size block and a secret key, and outputs a
fixed-sized output deterministically. The most common block cipher in use today
is the *Advanced Encryption Standard* (AES).

Using a block cipher on a **plaintext** block of size *n* bits, the output of
the block cipher function is its corresponding **ciphertext** of size *n* bits.

A block cipher is a form of **permutation**; for a given key and plaintext, a
block cipher can produce exactly one ciphertext: another arrangement of *n*
bits. The function must also be reversible; given a ciphertext and the same key
used for its encryption, the block cipher can produce exactly the corresponding
plaintext.

Note that if you take out the restriction on input and output sizes, this
describes generically the mechanism of symmetric encryption algorithms as a
whole. The same secret key is used for both encryption and decryption.

Because block ciphers take a fixed-size block as input, it's necessary to
repeatedly apply the block cipher function on subsequent plaintext
segments which exceed the block size. For instance, if Bob wishes to encrypt a
512-bit plaintext, he must start by encrypting the first segment equal to the
block size (bits `0..n-1`, where `n` is the block size). For subsequent blocks,
he must repeat this process until he has a 512-bit ciphertext.

A good block cipher is deterministic for a given block but not predictable;
a given input should always yield the same output from a block cipher function.
If a sender flips even a single bit in the plaintext or ciphertext input, the
output should look independent to what was output before the bit was flipped.

![Block ciphers in their basic application]({{ "/assets/image/blockcipher-example.png" | relative_url }})

##### Block cipher modes

The deterministic nature of block ciphers can present an issue, however, as
repeatedly applying a block cipher to different plaintext blocks can reveal
patterns in the plaintext. This is because each *n*-bit block of input is
treated as entirely independent of the blocks which came before and those
that follow. For example, if bits `[0, n)` are identical to bits `[n, 2n)`,
applying a block cipher independently on two identical plaintext blocks
yields identical ciphertext blocks.

An unwanted third-party can therefore observe that these blocks must have been
identical in the plaintext, even if the exact meaning of these ciphertext blocks
is still obfuscated. Information surrounding what the data might represent
therefore leaks, which is not desirable.

We therefore consider how we can do better: this is where block cipher **modes**
come in. Using a block cipher to encrypt each block independently, as we've done
thus far, is referred to as using the *Electronic Codebook (ECB)* mode.

Instead, we can use the *Cipher Block Chaining (CBC)* mode with our block
cipher. This introduces an *Initialisation Vector (IV)*, which is a
random-looking sequence of bits in length matching the cipher's block size. When
using AES in CBC mode, for example, the IV is 128 bits. Both parties in the
exchange must know the IV in order to encrypt or decrypt a message. When Bob
would like to encrypt a message, he includes the IV he used in encryption
(in cleartext) alongside the encrypted message content that he sends.
Provided Alice possesses the same secret key, she can use the secret key and
the IV which Bob sent to decrypt the ciphertext.

If Alice would like to send an encrypted message back to Bob, she can herself
generate an IV and use it for encryption. When she sends the encrypted message
content to Bob, she includes the IV alongside the encrypted message content,
so that Bob can decrypt that message.

For encryption, the IV is **exclusive OR**'d (*XOR*) with the first input block
before passing through the AES function. For subsequent blocks, the encrypted
output of the previous block (which, in case of AES, is likewise 128 bits) is
then XOR'd ($$\oplus$$) with the input for the current block.

For decryption, this process is effectively reversed: the client uses AES first
to decrypt the block, and this is then XOR'd with the IV or previous ciphertext
block. This means that repeated plaintext blocks result in different ciphertext
blocks, so patterns in the plaintext cannot leak in the ciphertext.

![Using AES in CBC mode]({{ "/assets/image/cbc-enc-dec-tikz.png" | relative_url }})

Sending the IV in cleartext is not problematic, but it is important that the IV
value be unpredictable, and that it is different for each message in an
exchange. Never re-use an IV; it functions as a kind of "number used once"
(nonce), which is a common concept in cryptography.

##### Input size and padding

It is likely that a given plaintext message has a length which is not evenly
divisible by the block size. In this case, the encrypting client must "pad"
the plaintext (append extra bits) until it is evenly divisible by the block
size. The decrypting client can then remove this padding after decryption,
provided it is clear where padding starts and ends.

The *Public-Key Cryptography Standards* (PKCS) is a set of specifications
pertinent to cryptography which have been widely adopted. It defines a common
padding scheme in [PKCS#7](https://en.wikipedia.org/wiki/PKCS_7):

1. Calculate the number of bytes necessary for padding, $$p$$.
2. For each byte appended in padding, its value must be equal to $$p$$.

For example, imagine that Bob must append four padding bytes to his plaintext
so that it is evenly divisible by the block size for encryption.

In this case, he must set all padding bytes to this value, 8-bit integer 4.
Bob therefore appends the following bytes to his plaintext:
`0b0100`, `0b0100`, `0b0100`, `0b0100` (where `0b0100` is the binary integer
representation of 4, each with leading zeroes to match eight bits per byte).

#### Stream ciphers

Stream ciphers fundamentally differ from block ciphers, despite each being
examples of symmetric ciphers. A stream cipher uses a key to generate a
so-called *keystream*. A keystream is a random-looking sequence of bits which
can be generated deterministically given the key. You can continue to generate
more bits of the keystream indefinitely.

The most common example of a stream cipher is *ChaCha20*, or its more modern
variant, *XChaCha20*.

Recall that the logical *exclusive-or* (XOR) operation is used in AES (a block
cipher). A useful property of the XOR operation is that it is reversible: if
you calculate some $$a \oplus b = c$$, then $$c \oplus b = a$$.

A stream cipher follows:

1. Given message of length $$n$$, select secret key $$k$$.
2. Using $$k$$, generate keystream $$s_{k}$$ (stream of bits produced using
    $$k$$) of length $$n$$ to match the message length.
3. Calculate ciphertext $$c$$ by XORing the keystream bits with the message
    bits.

The result is a ciphertext, of length $$n$$ to match the plaintext length.
Note that for a given secret key $$k$$, keystream $$s_{k}$$, plaintext $$p$$
and ciphertext $$c$$:

$$
p \oplus s_{k} = c
$$

and

$$
c \oplus s_{k} = p
$$

## Asymmetric encryption

Asymmetric encryption differs from symmetric encryption: rather than having
a single secret key, which both Alice and Bob must possess, several keys are
used.

In our example with Alice and Bob, each party has a *key pair*: both Alice
and Bob each have their own *private* key and *public* key. In this example
exchange, there are four independent keys in total. In contrast, using
symmetric encryption, there was only one key involved in such an exchange with
two parties.

The private key must be kept secret by each participant. This means that it
should never be sent over the wire: only Alice should ever know her private key,
and only Bob should ever know his private key. As the name implies, public keys
contrast this; Alice can generally make her public key known to Bob and vice
versa.

If Alice encrypts a message using Bob's public key, it ensures that only Bob can
decrypt it. This is because with asymmetric encryption, private and public keys
are mathematically related.
Given Bob's public key, an unintended observer cannot find the value for Bob's
private key. However, given a message encrypted using Bob's public key, its
data can only be decrypted using the corresponding private key.

A similar idea applies if a message is instead encrypted using a private key:
only the corresponding public key can be used to undo that operation. It's
useful to think of this more generally as "a private key undoes an operation
performed using the corresponding public key, and vice versa".

Asymmetric cryptography is used for two purposes which concern us:

1. Key transport;
2. Digital signatures

### Key transport

Asymmetric encryption is significantly slower than symmetric encryption. Hence,
it has often been used for the purpose of securely communicating a symmetric
key with the desired third-party.

Imagine that Alice generates a symmetric private key $$k$$. She would like to
communicate securely with Bob, but sending $$k$$ in cleartext to Bob over the
wire could risk compromising the secret key. What if an unintended recipient
in the path from Alice to Bob intercepted the message and compromised the secret
key? They could use this key to decrypt communications between Alice and Bob,
defeating the purpose of encryption entirely.

Instead, Alice can bootstrap the process using asymmetric encryption. Both her
and Bob generate public-private keypairs:

- Alice generates $$p_a$$ and $$P_a$$ (her private and public keys,
    respectively);
- Bob generates $$p_b$$ and $$P_b$$ (his private and public keys, respectively).

Each party makes known to one another their public keys: Bob is made aware of
$$P_a$$, and Alice is made aware of $$P_b$$.

Alice starts the process in this case. She takes the symmetric secret key she
generated, $$k$$, and encrypts it using Bob's public key, $$P_b$$. She then
sends this encrypted data to Bob. If an unintended third-party intercepts this
message, they cannot decrypt it to discover the value of $$k$$.

Only on Bob's machine, where he stores the private key $$p_b$$, can he decrypt
the message contents. This follows from what was described before: remember that
only the appropriate private key can undo an operation applied using the
corresponding public key. Bob decrypts the message using his private key
$$p_b$$ to uncover the secret key $$k$$. From here onwards, Alice and Bob
can communicate with each other using symmetric encryption with the shared
secret key $$k$$.

### Digital signatures

For key transport, a public key is used on the plain data (Alice's role, using
Bob's public key). This ensures that only the holder of the corresponding
private key (Bob) can decrypt the message data.

Digital signatures involve instead using a private key to "encrypt" some data.
Imagine for a moment that Alice knows for sure what Bob's public key is,
$$P_b$$. However, she would like to verify that the party she is currently
communicating with is, in fact, Bob.

For this purpose, Alice might ask Bob to **digitally sign** some data of her
choosing. Alice generates some data, which we'll denote $$d$$, and asks the
party she is communicating with to encrypt it using their private key. When she
receives a response, $$d_{\text{signed}}$$, she can use the public key $$P_b$$
(which she knows to belong to Bob) to undo this operation.

If the resulting data matches $$d$$, she can be sure that she is communicating
with the holder of the private key corresponding to $$P_b$$. This is because
the public key undoes any operation performed using the *corresponding* private
key. If any other private key were used, the data would not match the data
$$d$$ prior to its encryption under $$P_b$$.
