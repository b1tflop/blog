---
layout: post
title: Providing confidentiality with encryption
tags: [cryptography]
math: true
---
## Introduction

[Imagine again]({% post_url 2026-12-10-introduction-cryptography %}) an exchange
between Alice and Bob over the internet. Encryption provides
**confidentiality**. When Alice and Bob wish to exchange data, encryption's
responsibility is ensuring that no eavesdropper can understand
protected contents in the messages exchanged between Alice and Bob. We'll
refer to this eavesdropper as *Eve* going forward.

For now, we can assume that Eve plays the role of a *passive* "man in the
middle" (MITM). This means that Eve observes messages in transit, but does
not modify them or pretend to be a valid participant in the exchange.

We'll distinguish between two categories of encryption:

1. **Symmetric encryption**, and
2. **Asymmetric encryption**.

When encrypting or decrypting data, a common concept is that of a *key*: a
value used to encrypt and/or decrypt message contents. This is a relevant
idea in both symmetric and asymmetric encryption, although there is a
difference in their usage in each case. In symmetric encryption, the key
is always kept secret. In asymmetric encryption, by contrast, some keys
are intended to be made publicly known.

Keys may be "random-looking" or structured. Symmetric keys are
unstructured as such, while asymmetric keys are structured. For example,
the *Advanced Encryption Standard* (AES) is a symmetric cipher with a
"random-looking" key. The *Rivest, Shamir, Adleman* (RSA) asymmetric
algorithm by contrast contains a modulus for example, and is hence
structured.

**Note:** "random-looking" here refers to *pseudorandom*, which I'll define as
follows:
> Pseudorandom describes output that is produced by a deterministic process from
a short input (a *seed*, such as a key), yet can't in practice be told apart
from truly random output by anyone who doesn't know that input.

Symmetric keys are therefore pseudorandom values.

This is a good place to describe *Kerckhoffs's principle*, a common idea in
cryptography. Kerckhoffs's principle is the rule that an algorithm and its
design, protocol and hardware can be made public, and only the key is kept
secret.

## Symmetric encryption

With symmetric encryption, a single secret key is used for both encryption and
decryption. A participant holding the key can encrypt plaintext (unencrypted
data) into ciphertext (encrypted data), and decrypt that ciphertext back into
the original plaintext using the same key.

![Symmetric encryption simplified]({{ "/assets/image/symmetric-encryption-simple.png" | relative_url }})

Note what this does not imply: that the encryption and
decryption functions are identical. In the AES (symmetric) block cipher, as
we'll soon see, decryption is actually the *inverse* cipher - a different
function from encryption.

I'll describe two categories of symmetric encryption algorithm relevant to us:

1. **Block ciphers**;
2. **Stream ciphers**.

### Block ciphers

A *block cipher* takes a fixed-size block and a secret key, and outputs a
fixed-sized output deterministically. The most common block cipher in use today
is AES, which has a 128-bit block size and supports 128-, 192- and 256-bit keys.

Using a block cipher on a **plaintext** block of size $$n$$ bits, the output of
the block cipher function is its corresponding **ciphertext** of size $$n$$ bits.

A block cipher is a *function*. This means that for a given key and plaintext
block, the cipher can produce exactly one ciphertext.

A block cipher is also a **permutation** over all possible $$2^n$$ blocks, 
and hence reversible. For each key, every $$n$$-bit input maps to a *unique*
$$n$$-bit output. Hence, given a ciphertext and the same key used for its
encryption, the block cipher can produce exactly the corresponding plaintext.

A good block cipher is deterministic for a given block but not predictable;
a given input should always yield the same output from a block cipher function.
If a sender flips even a single bit in the plaintext or ciphertext input, the
output should look independent of what was output before the bit was flipped.
This property is known as the *avalanche effect*. More formally, a good block
cipher behaves like a *pseudorandom permutation*.

The same secret key is used for both encryption and decryption, as with all
symmetric encryption algorithms.

Because block ciphers take a fixed-size block as input, it's necessary to
repeatedly apply the block cipher function on subsequent plaintext
segments which exceed the block size. For instance, if Bob wishes to encrypt a
512-bit plaintext with AES, he must split it into four 128-bit blocks. He starts
by encrypting the first block (bits $$[0..n-1]$$, where $$n$$ is the block size),
then repeats this process for each subsequent block until he has a 512-bit
ciphertext. As we'll see shortly, this naive approach has a name: *Electronic
Codebook (ECB)* mode.

![Block ciphers in their basic application]({{ "/assets/image/blockcipher-example.png" | relative_url }})

#### Block cipher modes

The deterministic nature of block ciphers can present an issue, however, as
repeatedly applying a block cipher to different plaintext blocks can reveal
patterns in the plaintext. This is because each $$n$$-bit block of input is
treated as entirely independent of the blocks which came before and those
that follow. For example, if bits $$[0..n-1]$$ are identical to bits $$[n..2n-1]$$,
applying a block cipher independently on two identical plaintext blocks
yields identical ciphertext blocks.

An unwanted third-party can therefore observe that these blocks must have been
identical in the plaintext, even if the exact meaning of these ciphertext blocks
is still hidden. Information surrounding what the data might represent
therefore leaks, which is not desirable.

We therefore consider how we can do better: this is where block cipher **modes**
come in. Using a block cipher to encrypt each block independently, as we've done
thus far, is referred to as *Electronic Codebook (ECB)* mode.

The classic illustration of ECB's weakness is encrypting an uncompressed bitmap
of Tux, the Linux mascot, with AES in ECB mode. Large regions of uniform colour
contain repeated plaintext blocks, which ECB encrypts into identical ciphertext
blocks - leaving the penguin's outline clearly visible:

<figure>
  <img src="{{ '/assets/image/tux-ecb.png' | relative_url }}" alt="Tux penguin encrypted using AES in ECB mode">
  <figcaption>Tux encrypted with AES in ECB mode: identical plaintext blocks produce identical ciphertext blocks, preserving the outline.</figcaption>
</figure>

Instead, we can use the *Cipher Block Chaining (CBC)* mode with our block
cipher. CBC links each plaintext block to the previous ciphertext block,
starting the chain with an *Initialisation Vector (IV)* - a pseudorandom
sequence of bits whose length matches the cipher's block size. When using AES
in CBC mode, for example, the IV is 128 bits.

CBC combines blocks using the bitwise **exclusive OR** (XOR) operation, written
$$\oplus$$. Given two bits, XOR outputs `1` if the bits differ and
`0` if they are the same (and on multi-bit blocks, it applies this rule bit by
bit):

| $$a$$ | $$b$$ | $$a \oplus b$$ |
|-------|-------|----------------|
| 0     | 0     | 0              |
| 0     | 1     | 1              |
| 1     | 0     | 1              |
| 1     | 1     | 0              |

Notice two useful identities from this table: XORing any value with itself
gives zero ($$b \oplus b = 0$$), and XORing any value with zero leaves it
unchanged ($$a \oplus 0 = a$$). Together, these make XOR *self-inverse*:
applying XOR with the same value twice undoes the operation, because
$$(a \oplus b) \oplus b = a \oplus (b \oplus b) = a \oplus 0 = a$$.

For encryption, the IV is XORd with the first plaintext block, $$P_1$$, before
passing through the AES encryption function $$E_K$$ (under secret key $$K$$) to
produce the first ciphertext block, $$C_1$$.

For each subsequent plaintext block $$P_i$$, the previous ciphertext block
$$C_{i-1}$$ (which, in the case of AES, is likewise 128 bits) is XORd with
$$P_i$$ before encryption. Treating the IV as $$C_0$$, we can write CBC
encryption as:

$$
C_i = E_K(P_i \oplus C_{i-1}), \quad C_0 = \text{IV}
$$

This means that repeated plaintext blocks result in different ciphertext blocks,
so patterns in the plaintext no longer show up as repeated blocks in the
ciphertext.

For decryption, this process is effectively reversed: the recipient first
applies the AES decryption function $$D_K$$ (the inverse cipher, using the same
secret key $$K$$) to each ciphertext block $$C_i$$, and the result is then XORd
with the previous ciphertext block $$C_{i-1}$$ (or the IV for the first block),
which cancels out the XOR applied during encryption:

$$
P_i = D_K(C_i) \oplus C_{i-1}, \quad C_0 = \text{IV}
$$

![Using AES in CBC mode]({{ "/assets/image/cbc-enc-dec-tikz.png" | relative_url }})

Encrypting the same Tux bitmap with AES in CBC mode shows the difference
immediately. Because each block is chained to the previous ciphertext block,
uniform regions no longer repeat and the output looks indistinguishable from
random noise:

<figure>
  <img src="{{ '/assets/image/tux-cbc.png' | relative_url }}" alt="Tux penguin encrypted using AES in CBC mode">
  <figcaption>The same image encrypted with AES in CBC mode: chaining breaks up repeated blocks, hiding every visual pattern.</figcaption>
</figure>

Because the recipient needs the IV to recover the first plaintext block, whoever
encrypts a message picks a fresh IV and sends it in cleartext alongside the
ciphertext. Provided the recipient possesses the same secret key, they can use
the key and the IV to decrypt the message.

Generating a fresh random IV for each message also means that encrypting the
*same message twice* under the same key produces different ciphertexts. Without
a fresh IV, two messages starting with the same plaintext would share an
identical first ciphertext block, leaking that their beginnings match.

Sending the IV in cleartext is not problematic, but the IV must be both unique
and *unpredictable* for each message in an exchange. Never re-use an IV. If Eve
can predict the next IV, she can craft chosen plaintexts that cancel out that IV
via XOR and test guesses about earlier blocks. This weakness was exploited in
Transport Layer Security (TLS) 1.0 - the successor to Secure Sockets Layer
(SSL) - by the Browser Exploit Against SSL/TLS (BEAST) attack. In TLS 1.0, the
final ciphertext block of one record served as the IV for the next, making it
predictable. For this reason, a counter is *not* a safe CBC IV, unlike the
stream-cipher nonces we'll meet later, which only need to be unique.

#### Input size and padding

It is likely that a given plaintext message has a length which is not evenly
divisible by the block size. In this case, the sender must "pad"
the plaintext (append extra bits) until it is evenly divisible by the block
size. The recipient can then remove this padding after decryption,
provided it is clear where padding starts and ends.

Padding is only needed for modes that feed plaintext blocks directly into the
block cipher, such as ECB and CBC. Counter-based modes such as *Counter (CTR)*
and *Galois/Counter Mode (GCM)* (covered next), as well as stream ciphers, do
not need padding.

The *Public-Key Cryptography Standards* (PKCS) are a widely adopted family of
cryptographic specifications. Although the name mentions public-key
cryptography, [PKCS#7](https://datatracker.ietf.org/doc/html/rfc5652#section-6.3)
defines the Cryptographic Message Syntax (now standardised in Request for
Comments (RFC) 5652, section 6.3). Because that format wraps symmetrically
encrypted messages alongside public-key data, it includes a widely used
symmetric padding scheme.

Given a block size of $$b$$ bytes and a plaintext length of $$\ell$$ bytes:

1. Calculate the number of padding bytes needed: $$p = b - (\ell \bmod b)$$, so
   that $$1 \le p \le b$$.
2. Append $$p$$ bytes to the plaintext, each with value $$p$$.

To remove padding after decryption, the recipient reads the value of the final
byte, $$p$$, checks that the last $$p$$ bytes all equal $$p$$, and strips those
$$p$$ bytes from the end. That is how the recipient knows where the padding
starts.

Notice a key edge case in the formula: if the plaintext length $$\ell$$ is
already a multiple of $$b$$, then $$\ell \bmod b = 0$$ and $$p = b$$. An entire
extra block of padding is appended (for AES, 16 bytes of `10` in hexadecimal,
since `0x10` equals 16). Without this rule, a message legitimately ending in
`01` would be ambiguous: the recipient could not tell whether `01` was data or
a one-byte pad.

For example, imagine that Bob has a 12-byte plaintext to encrypt with AES,
which has a 16-byte block. Here $$p = 16 - (12 \bmod 16) = 4$$, so Bob appends
four padding bytes, each set to `04` (in hexadecimal): `04 04 04 04`. If Bob's
plaintext were 16 bytes long instead, he would append a full extra block of
sixteen `10` bytes.

![PKCS#7 padding for a 12-byte plaintext and a 16-byte plaintext]({{ "/assets/image/pkcs7-padding.svg" | relative_url }})

#### Modern modes

CBC is useful for understanding how block cipher modes work, but it is no
longer current practice. On its own, CBC provides no integrity protection. An
active attacker can flip bits in the ciphertext to make predictable changes to
the plaintext, or exploit padding errors in *padding oracle attacks*. We'll see
how integrity protection prevents tampering like this in the next post.

Modern protocols avoid raw CBC altogether. TLS 1.3 allows only *Authenticated
Encryption with Associated Data (AEAD)* modes, such as AES-GCM and
ChaCha20-Poly1305. These modes combine confidentiality and integrity in a single
construction.

Notice the "Counter" in GCM: CTR mode uses a block cipher differently. Instead
of encrypting plaintext blocks directly, CTR mode encrypts a nonce paired with
an incrementing counter to produce a pseudorandom keystream, then XORs that
keystream with the plaintext. Because the keystream can be cut to the exact
message length, CTR mode needs no padding. In effect, it turns a block cipher
into a stream cipher, bridging directly into our next category.

### Stream ciphers

To understand stream ciphers, it helps to start with the *one-time pad*. In a
one-time pad, the sender XORs the plaintext with a truly random key that is at
least as long as the message and never reused. Used properly, a one-time pad
offers perfect secrecy: any plaintext of the same length is equally consistent
with the ciphertext. The catch is practicality - securely sharing a truly random
key as long as every message you ever plan to send is rarely feasible.

A *stream cipher* approximates this idea by stretching a short secret key into a
*keystream*. A keystream is a pseudorandom sequence of bits generated
deterministically from the key (we'll refine this shortly), and it can be
practically unlimited in length. Stream ciphers fundamentally differ from block
ciphers in this way, even though both are symmetric ciphers.

The most widely used modern stream cipher is *ChaCha20*.

Recall from the CBC section that XOR ($$\oplus$$) is self-inverse. You might
then suggest the following:

1. Select a secret key $$k$$ to be used for the exchange.
2. Using $$k$$, generate keystream $$s_{k}$$ (stream of bits produced using
    $$k$$) of length $$\ell$$ to match the message length.
3. Calculate ciphertext $$c$$ by XORing the keystream bits with the message
    bits.

The result is a ciphertext of length $$\ell$$ to match the message length.
Note that for a given secret key $$k$$, keystream $$s_{k}$$, message $$m$$
and ciphertext $$c$$:

$$
m \oplus s_{k} = c
$$

and

$$
c \oplus s_{k} = m
$$

We're almost there now, but this approach alone presents a serious issue
if we'd like to encrypt multiple messages. Consider two messages $$m_1$$ and
$$m_2$$, encrypted into ciphertexts $$c_1$$ and $$c_2$$ using the same keystream
$$s_k$$. Because XOR is self-inverse, XORing the two ciphertexts cancels the
keystream completely:

$$
c_{1} \oplus c_{2} = (m_{1} \oplus s_{k}) \oplus (m_{2} \oplus s_{k}) = m_{1} \oplus m_{2}
$$

This failure is referred to as the "two-time pad", and it is fatal to
confidentiality:

- **Known plaintext:** If Eve knows or guesses part of $$m_1$$ (such as an HTTP
  header or a file's magic bytes), XORing her guess with $$m_1 \oplus m_2$$
  immediately reveals the matching bytes of $$m_2$$. Worse, XORing her guess
  with $$c_1$$ recovers that segment of the keystream $$s_k$$ itself, which
  decrypts the same positions in every other message encrypted under $$s_k$$.
- **Without known plaintext:** Even without known bytes, Eve can use
  *crib-dragging* - sliding a common word such as `" the "` along
  $$m_1 \oplus m_2$$ and looking for readable text emerging in the other
  message.

Crucially, the cipher itself is not broken here; the vulnerability comes from
reusing a keystream. Real-world failures include:

- The Soviet *Venona* project, where reused one-time pad pages let analysts
  decrypt diplomatic cables.
- *Wired Equivalent Privacy (WEP)*, whose 24-bit IV forced keystream reuse on
  busy Wi-Fi networks.
- *Key Reinstallation Attacks (KRACK)*, which tricked WPA2 devices into
  resetting and reusing a nonce.

![Two-time pad showing two images encrypted with the same keystream overlaid after XORing]({{ "/assets/image/two-time-pad.svg" | relative_url }})

We need a way to ensure every message gets a fresh keystream. This is where the
concept of a **number used once** (*nonce*) comes into play. The corrected
recipe mirrors our naive one, with the keystream now depending on both the key
$$k$$ and a per-message nonce $$N$$:

1. Share a secret key $$k$$ once between Alice and Bob.
2. For each message, pick a fresh nonce $$N$$ (never reused under $$k$$) and
   generate keystream $$s_{k, N}$$ of length $$\ell$$ from $$k$$ and $$N$$.
3. Compute $$c = m \oplus s_{k, N}$$ and send $$N$$ in cleartext alongside
   $$c$$.
4. Bob regenerates $$s_{k, N}$$ from $$k$$ and the received $$N$$, then
   computes $$m = c \oplus s_{k, N}$$.

Contrast a stream-cipher nonce with a CBC IV: a stream-cipher nonce must be
*unique* for a given key, but it does not need to be unpredictable. An
incrementing counter is therefore safe as a stream-cipher nonce, unlike a CBC
IV.

| Property | CBC IV | Stream-cipher nonce |
|---|---|---|
| Sent in cleartext? | Yes | Yes |
| Must be unique per key? | Yes | Yes |
| Must be unpredictable? | Yes (prevents attacks like BEAST) | No |
| Counter safe to use? | No | Yes |

#### How ChaCha20 works

At a high level, ChaCha20 builds its keystream from a 256-bit key, a 96-bit
nonce, and a 32-bit block counter. It arranges these inputs into a 4×4 grid of
sixteen 32-bit words (64 bytes): four constants, eight key words, one block
counter word, and three nonce words.

ChaCha20 runs 20 rounds of *add-rotate-XOR (ARX)* mixing over that grid, then
adds the original starting grid back to the result. Adding the original grid
back is essential: without it, an attacker who saw a keystream block could run
the 20 rounds backwards to recover the key. The resulting 64 bytes become one
block of keystream; ChaCha20 increments the counter and repeats for the next 64
bytes.

![ChaCha20 4×4 state grid and keystream generation flow]({{ "/assets/image/chacha20-state.svg" | relative_url }})

This design has two convenient side effects. First, no padding is needed, since
any extra bytes in the final 64-byte keystream block are left unused. Second,
any block can be computed directly from its counter value (*random access*),
which helps when seeking in large files or handling out-of-order packets.

#### Where nonces come from

Random 96-bit nonces are fine for a moderate number of messages, but the
*birthday bound* means collision risk grows after billions of messages under one
key. Where applications want to generate nonces randomly without tracking a
counter, *XChaCha20* extends the nonce to 192 bits, making random nonces safe
for effectively unlimited messages. XChaCha20 is not "more secure" in core
strength - it uses the same ChaCha20 core, adding only a setup step to accept a
wider nonce safely.

Protocols like TLS 1.3 avoid both random collisions and sending nonces on the
wire. Instead, they derive a per-connection IV during the handshake and XOR it
with each record's incrementing sequence number, guaranteeing that nonces never
repeat.

Like CBC, raw stream-cipher encryption gives no integrity protection: stream
ciphers are *malleable*, meaning flipping bit $$i$$ of the ciphertext $$c$$
flips bit $$i$$ of the plaintext $$m$$. That is why ChaCha20 is deployed in
practice as the AEAD cipher *ChaCha20-Poly1305*, which we'll cover in the post
on integrity.

Before moving on, notice an assumption running through all of symmetric
encryption: Alice and Bob already share the same secret key $$k$$. How did they
agree on $$k$$ in the first place over an untrusted network where Eve is
listening? This is the *key distribution problem*, and solving it brings us to
asymmetric encryption.

## Asymmetric encryption

To solve the key distribution problem, Alice and Bob need a way to establish
secrets over an untrusted network without having shared a key beforehand.
*Asymmetric encryption* achieves this by separating the key that locks data
from the key that unlocks it. Rather than sharing a single secret key, each
party has a *key pair*: a *public key* and a *private key*.

A helpful analogy is an open padlock. Bob can hand out copies of his open
padlock (his public key) to anyone in the world. Anyone can put a message in a
box and snap Bob's padlock shut, and once it clicks closed, not even the sender
can reopen it. Only Bob's matching physical key (his private key) can open the
lock.

![The padlock analogy for asymmetric encryption]({{ "/assets/image/asymmetric-padlock.svg" | relative_url }})

In our example with Alice and Bob, each party has their own key pair: Alice has
her own private key and public key, and Bob has his. That makes four keys in
total, compared with the single shared key used in symmetric encryption.

The private key must be kept secret by each participant. It should never be sent
over the wire: only Alice should ever know her private key, and only Bob should
ever know his. Public keys, as the name implies, can be shared freely: Alice can
make her public key known to Bob and vice versa.

If Alice encrypts a message using Bob's public key, only Bob can decrypt it.
This is because with asymmetric encryption, private and public keys are
mathematically related. Given Bob's public key, an unintended observer cannot
feasibly compute Bob's private key: it is possible in principle, but would take
impractically long. This rests on mathematical problems believed to be hard,
such as factoring large numbers (RSA) or computing discrete logarithms,
including over elliptic curves (Diffie-Hellman, ECDH). Given a message encrypted
using Bob's public key, its data can only be decrypted using the corresponding
private key.

You may occasionally hear a shorthand that asymmetric keys work "in both
directions" - that encrypting with a private key can be undone with the public
key. Treat that as a loose simplification of *textbook RSA*, not a general rule.
First, applying a private key in that way gives no confidentiality, because
anyone holding the public key could undo it. Second, modern signature algorithms
such as *Elliptic Curve Digital Signature Algorithm (ECDSA)* and *Ed25519*
cannot encrypt data at all. Real-world RSA signing (using *Probabilistic
Signature Scheme (PSS)*) is not the same operation as encryption either. Digital
signatures are a distinct primitive - $$\text{Sign}(sk, m) \rightarrow \sigma$$
and $$\text{Verify}(pk, m, \sigma) \rightarrow \text{yes/no}$$, typically
computed over a cryptographic hash of $$m$$ - rather than "reverse encryption".

For confidentiality, asymmetric cryptography is used to establish shared
symmetric keys in two main ways:

1. **Key transport**;
2. **Key exchange**.

Asymmetric cryptography is also used for digital signatures, which provide
integrity and authentication rather than confidentiality; we'll cover those in
the post on authentication.

### Key transport

Asymmetric encryption is significantly slower than symmetric encryption. Hence,
it has often been used for the purpose of securely communicating a symmetric
key to the other party. This pattern, using asymmetric encryption to move the
key and symmetric encryption for the data itself, is known as *hybrid
encryption*.

Imagine that Alice generates a (symmetric) secret key $$k$$. She would like to
communicate securely with Bob, but sending $$k$$ in cleartext to Bob over the
wire could risk compromising the secret key. What if an unintended recipient
in the path from Alice to Bob intercepted the message and compromised the secret
key? They could use this key to decrypt communications between Alice and Bob,
defeating the purpose of encryption entirely.

Instead, Alice can bootstrap the process using asymmetric encryption. Bob
generates a key pair: a private key $$sk_B$$ and a public key $$pk_B$$. He
shares $$pk_B$$ with Alice. How Alice knows that $$pk_B$$ really belongs to Bob,
and not to an attacker who substituted their own public key, is the
authentication problem, which we'll cover in the next post.

Alice starts the process in this case. She takes the symmetric secret key she
generated, $$k$$, and encrypts it using Bob's public key, $$pk_B$$. She then
sends this encrypted data to Bob. If an unintended third party intercepts this
message, they cannot decrypt it to discover the value of $$k$$.

Only Bob, who holds the private key $$sk_B$$, can decrypt a message encrypted
under $$pk_B$$. Bob decrypts the message using his private key $$sk_B$$ to
uncover the secret key $$k$$. From here onwards, Alice and Bob can communicate
with each other using symmetric encryption with the shared secret key $$k$$.

![Key transport sequence diagram showing what Alice, Eve, and Bob see]({{ "/assets/image/key-transport-sequence.svg" | relative_url }})

### Key exchange (Diffie-Hellman)

Key transport has a serious long-term weakness. Suppose Eve passively records
all encrypted traffic between Alice and Bob today, and Bob's long-term private
key $$sk_B$$ leaks years later. Eve can decrypt the recorded key-transport
message, recover $$k$$, and decrypt the past conversation.

*Diffie-Hellman* key exchange avoids sending $$k$$ over the wire at all.
Instead of Alice choosing $$k$$ and encrypting it for Bob, both parties
contribute to deriving the same shared secret over a public channel.

The classic analogy is mixing paint. Alice and Bob publicly agree on a starting
colour, say yellow. Each chooses a secret colour (Alice picks red; Bob picks
blue) and mixes it with the yellow base. Alice sends her orange mixture to Bob,
and Bob sends his green mixture to Alice. Eve sees yellow, orange, and green on
the wire, yet separating a paint mixture back into its ingredients is hard - the
analogue of the discrete logarithm problem. Finally, Alice adds her secret red
to Bob's green, and Bob adds his secret blue to Alice's orange. Both arrive at
the same shared brown without ever sending it over the network.

![Diffie-Hellman key exchange paint-mixing analogy]({{ "/assets/image/dh-paint-mixing.svg" | relative_url }})

To protect past sessions against future key compromise, Alice and Bob generate
fresh, temporary (*ephemeral*) key pairs for every session and discard them once
the shared secret is derived. This is *Diffie-Hellman Ephemeral (DHE)*, or
*Elliptic-Curve Diffie-Hellman Ephemeral (ECDHE)* when performed over elliptic
curves. Because the ephemeral private keys no longer exist after the session,
stealing a long-term key later reveals nothing about past traffic - a property
called *forward secrecy*.

Because RSA key transport lacks forward secrecy (and has historically been prone
to subtle implementation flaws), TLS 1.3 dropped it completely and mandates
ephemeral Diffie-Hellman key exchange. Looking ahead to quantum computers, which
could break classical elliptic-curve exchanges, modern TLS deployments
increasingly pair ECDHE with a post-quantum *Key-Encapsulation Mechanism (KEM)*.
Hybrid exchanges such as *X25519 + ML-KEM* keep the session secure as long as
either scheme holds.

## Summary

Modern encryption combines symmetric and asymmetric cryptography so that Alice
and Bob can establish a shared secret over an untrusted network and then encrypt
bulk data efficiently:

| Property | Symmetric encryption | Asymmetric encryption |
|---|---|---|
| **Keys** | One shared secret key | Key pair per party (public and private) |
| **Speed** | Fast (suitable for bulk data) | Much slower |
| **Typical use** | Encrypting message payloads | Key exchange and key transport (plus digital signatures) |
| **Examples** | AES (such as AES-GCM), ChaCha20 | RSA, ECDH / ECDHE |

Together, asymmetric key exchange and symmetric encryption protect Alice and
Bob's messages from a passive eavesdropper like Eve. As we saw with CBC and
stream ciphers, however, encryption alone does not stop an *active* attacker
from tampering with messages in transit. Nor does it prove to Alice that a
public key really belongs to Bob. Those are the *integrity* and *authentication*
problems, which we'll tackle in the next post.
