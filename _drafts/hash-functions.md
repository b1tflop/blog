---
layout: post
title: Hash functions
tags: [cryptography]
math: true
---

## Introduction
Hash functions take arbitrary input data and produce a global, fixed-length
identifier. The data could be anything - whether text data, a video or a PDF
document, with arbitrary length. What's important is that the output length
is fixed. For example *Secure Hash Algorithm 2* (SHA-2) has a variant with
256-bit outputs, SHA-256. SHA-256 takes an input of arbitrary length and
produces a 256-bit output, called a *digest*.

### Properties of hash functions
1. Pre-image resistance
2. Second pre-image resistance
3. Collision resistance

**Pre-image resistance** means that given only a hash digest $$H$$, you should
not be able to tell what the input was which produced that digest. In other
words, the hash function should not be easily reversible.

**Second pre-image resistance** means that if you are given an input $$i_{1}$$
and its associated digest $$H_{1} = h(i_{1})$$ (where $$h$$ is the hash
function), it should not be computationally feasible to find another input
$$i_2$$ such that $$H_{2} = h(i_{2}) = H_{1}$$.

**Collision resistance** differs from second pre-image resistance in that the
first hash and its input are not set. It's a stronger requirement: when you can
freely choose any inputs $$x, y$$, it should not be computationally feasible
to find any two values where $$h(x) = h(y)$$.

<figure>
  <img src="{{ '/assets/image/second-preimage-vs-collision-resistance.jpg' | relative_url }}" alt="The difference between second pre-image resistance and collision resistance">
  <figcaption>The difference between second pre-image resistance and collision resistance</figcaption>
</figure>

<!---
... Something here about the birthday bound, and it's relevance to collision resistance
-->

## Secure Hash Algorithm 2 (SHA-2)
SHA-2 is one of the most commonly used hashing algorithms today. However, it is
not appropriate for all use-cases, as I'll soon discuss. Nonetheless, it is
worth understanding how it works, as it remains widely deployed.

At SHA-2's core is a *compression function*. A compression function takes two
inputs (which may differ in length) and compresses them into one shorter
output, matching the length of one input. For SHA-256, for example, it
compresses a 512-bit message block and a 256-bit state into a 256-bit output.

SHA-2 builds its compression function out of a dedicated block cipher. (For
more details on block ciphers, see
[my article on encryption]({% post_url 2026-12-26-confidentiality %}).)
However, SHA-2 does not use a block cipher like the Advanced Encryption Standard
(AES) inside its compression function. AES only supports 128-bit blocks (only
its key length varies). A 128-bit output gives only around $$2^{64}$$ collision
resistance under the birthday bound - far too weak for SHA-2's use-case.

SHA-2 applies a compression function built with the *Davies-Meyer* method
inside a *Merkle-Damgård* construction. A Merkle-Damgård construction builds a
full hash function from a one-way compression function:

1. Pad the input so its length divides evenly into fixed-size blocks, always
   including the original message's length in the padding (known as
   *Merkle-Damgård strengthening*).
2. Start from a fixed, public *Initialisation Vector (IV)* $$H_{0}$$ (unlike
   the random IV used in encryption, this is a standard constant).
3. Process each padded block $$m_{i}$$ one at a time through the compression
   function, combining it with the previous state $$H_{i-1}$$ to produce the
   next state $$H_{i}$$.

An important theoretical finding for Merkle-Damgård-based hash functions is as
follows:

> If the compression function itself is proven collision-resistant, and an
appropriate padding scheme is used, the hash function will also be
collision-resistant.

The figure below illustrates how the Merkle-Damgård construction and the
Davies-Meyer compression function fit together, using SHA-256 as our running
example:

![SHA-2: Merkle-Damgård & Davies-Meyer]({{ "/assets/image/sha2-merkle-damgard.svg" | relative_url }})

Inside the compression function, the current message block $$m_{i}$$ (512 bits)
serves as the **key** for SHA-256's block cipher. The previous internal state
$$H_{i-1}$$ (256 bits) serves as the "plaintext" input to be encrypted.

Crucially, $$H_{i-1}$$ is then fed forward and combined with the block cipher's
output to produce $$H_{i}$$: the internal state after processing block $$i$$.
General Davies-Meyer combines this feed-forward using exclusive OR (XOR),
written $$\oplus$$, while SHA-256 specifically uses word-wise addition modulo
$$2^{32}$$. Without this feed-forward step, anyone knowing $$m_{i}$$ could
decrypt the cipher output and invert the compression function, breaking its
one-wayness.

Once the final padded block $$m_{n}$$ has been processed, SHA-256 outputs the
entire final internal state $$H_{n}$$ directly as the 256-bit digest. (As we'll
see next, exposing the entire internal state like this has important security
implications.)

## Secure Hash Algorithm 3 (SHA-3)
The third generation of the Secure Hash Algorithm (SHA) family is SHA-3. Unlike
SHA-2, SHA-3 does not rely on a block cipher or a Merkle-Damgård construction;
instead, it is built on a *sponge construction*.

At the heart of a sponge construction is a fixed, unkeyed *permutation*: a
reversible, one-to-one (*bijective*) mapping between all inputs and outputs of
the same size. Every possible input maps to a unique output, and vice versa.

Specifically, SHA-3 uses the *Keccak-f* permutation (written `Keccak-f[1600]`),
which operates on 1600-bit inputs and produces 1600-bit outputs. It helps to
imagine this as a fixed function that takes any 1600-bit state and maps it
unpredictably, yet deterministically, onto another 1600-bit state.

With SHA-256, we processed input in 512-bit blocks (using each message block as
the compression function's key), and the internal state $$H_{i}$$ was 256 bits.
With SHA-3, by contrast, our internal state is a whole 1600 bits!

These 1600 bits of internal state are split into two parts with distinct roles:
the *rate* ($$r$$ bits) and the *capacity* ($$c$$ bits), where $$r + c = 1600$$.

Different SHA-3 variants trade off $$r$$ and $$c$$ depending on their target
security level. A larger rate $$r$$ processes more input bits per permutation
call (making hashing faster), while a larger capacity $$c$$ provides stronger
security. For fixed-length SHA-3 variants with an $$n$$-bit digest, the
capacity is set to $$c = 2n$$ bits. For instance, SHA3-256 has a capacity of
512 bits and a rate of 1088 bits ($$1088 + 512 = 1600$$), whereas SHA3-512 uses
a 1024-bit capacity and a 576-bit rate.

SHA-3 starts by initialising all 1600 bits of the internal state to zero. We
then pad the input so that it divides evenly into $$r$$-bit blocks. Padding is
always applied, even if the input length is already a multiple of $$r$$, so
that padded and unpadded messages can never be confused. Where SHA-256 split
the input into 512-bit blocks to match its block cipher's key size, SHA-3 uses
a block size of $$r$$ bits.

Processing the message then proceeds in two phases: **absorbing** and
**squeezing**.

In the **absorbing** phase, we feed the padded input into the state one
$$r$$-bit block at a time:

1. XOR the current $$r$$-bit input block with the $$r$$ rate bits of the
   internal state. The $$c$$ capacity bits are left alone (no XOR operation).
2. Pass all 1600 bits of the state (rate and capacity together) through the
   permutation function $$f$$ (`Keccak-f[1600]`). Only this step touches all
   1600 bits, mixing the absorbed input across both the rate and the capacity.

We repeat these two steps for every remaining $$r$$-bit block of the padded
input.

Once all blocks are absorbed, the **squeezing** phase extracts the digest by
reading bits from the rate portion of the state (never directly from the
capacity). For SHA3-256, the rate is 1088 bits, so we obtain our 256-bit digest
by reading the first 256 bits of the rate.

![SHA-3: The Sponge Construction]({{ "/assets/image/sha3-sponge-construction.svg" | relative_url }})

If you need more than $$r$$ output bits, you can keep squeezing. Apply the
permutation $$f$$ again, read up to another $$r$$ bits from the rate, and
repeat to generate output of arbitrary length. None of the fixed-length SHA-3
variants need extra squeezing calls, because their rate is always larger than
their digest length. However, repeated squeezing is what makes
*extendable-output functions* (XOFs) in the SHA-3 family - such as SHAKE128 and
SHAKE256 - possible.

### Why capacity matters: preventing length-extension attacks

At first glance, the capacity $$c$$ might look like wasted space: input is never
XORd into it directly, and digest bits are never read from it. Yet this hidden
portion of the internal state gives SHA-3 two crucial security properties.

First, capacity governs the sponge's security margin. Even though
`Keccak-f[1600]` is reversible, an attacker who only sees rate bits cannot
invert it, because the capacity bits remain unknown.

Second, keeping the capacity hidden makes SHA-3 immune to **length-extension
attacks**. In a Merkle-Damgård hash that outputs its entire internal state -
such as SHA-256 or SHA-512 - the final digest $$H(m)$$ *is* the complete state
after processing $$m$$. Given only $$H(m)$$ and the length of $$m$$, an
attacker can feed $$H(m)$$ back into the compression function to hash an extra
block $$m'$$. That yields a valid digest
$$H(m \mathbin{\|} \text{pad} \mathbin{\|} m')$$ without ever knowing $$m$$.

As a result, a naive secret-prefix construction like
$$H(\text{key} \mathbin{\|} m)$$ is unsafe under SHA-256: an attacker can forge
extended digests without knowing the key.

With SHA-3, that attack fails. Because SHA-3 never exposes its capacity bits
(and fixed-length variants only reveal part of the rate), an attacker cannot
reconstruct the full 1600-bit internal state from $$H(m)$$. Without the
complete state, they cannot run `Keccak-f[1600]` forward to continue absorbing
new message blocks.

<figure>
  <img src="{{ '/assets/image/length-extension-sha2-vs-sha3.jpg' | relative_url }}" alt="Comparison of length-extension attacks on SHA-256 versus SHA3-256">
  <figcaption>SHA-256 outputs its full internal state, letting an attacker continue the hash chain; SHA3-256 keeps its capacity hidden, blocking length-extension attacks.</figcaption>
</figure>
