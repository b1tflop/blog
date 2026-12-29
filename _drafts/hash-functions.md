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
SHA-2 is one of the most commonly used hashing algorithms today. However,
it is not appropriate for all use-cases, as I'll soon discuss. Nonetheless,
it is worthwhile developing some understanding surrounding how it works, as
it is nonetheless fairly ubiquitous.

At SHA-2's core is a *compression function*. A compression function takes two
inputs and produces an output which is the same length as one of these inputs.
The inputs themselves may differ in length.

There is a particular variant of compression function used with SHA-2: SHA-2
constructs a compression function using a block cipher. For more details
on block ciphers, see
[my article on encryption]({% post_url 2026-12-26-confidentiality %}).
However, SHA-2 does not use a block cipher like the Advanced Encryption Standard
(AES) as its compression function. This can largely be attributed to AES only
supporting 128-bit blocks (only the key length is variable). In short, this is
not enough to provide collision resistance for SHA-2's use-case.

SHA-2 applies a compression function constructed using the Davies-Meyer method
in a *Merkle-Damgård* construction. A Merkle-Damgård construction is
a method of constructing hash functions from such one-way compression functions.
It involves first padding the input so that it is evenly divisible by some
block size. Each block is then processed one at a time with the compression
function. The input of the current block is combined with the output of the
previous block at each stage.

Like any compression function, a compression function built using a block cipher
(Davies-Meyer) takes two inputs and produces an output equal in length to one
of its inputs. In this case, the input bits are used as the key for the block
cipher. It's the state from the previous step which is used as the
"plaintext data" which is encrypted as such. The figure below illustrates how
a compression function (Davies-Meyer method) is used for each block in a 
Merkle-Damgård construction to produce the SHA-2 hash function.

An important theoretical finding with regard to Merkle-Damgård-based hash
functions is as follows:
> If the compression function itself is proven collision-resistant, and an
appropriate padding scheme is used, the hash function will also be 
collision-resistant.

![SHA-2: Merkle-Damgård & Davies-Meyer]({{ "/assets/image/sha2-merkle-damgard.svg" | relative_url }})

From the above figure, I illustrate the behaviour of SHA-2's compression
function. The current input block $$m_{i}$$ (512 bits) is used as the key for
SHA-2's block cipher. The previous state (the output from the previous block,
256 bits), $$H_{i-1}$$, is used as the "plaintext" to be encrypted by our block
cipher. The $$H_{i-1}$$ bits are then subsequently XORd ($$\oplus$$) with the
output of the block cipher to produce $$H_{i}$$: the internal state of the hash
function after processing message block $$i$$.

## Secure Hash Algorithm 3 (SHA-3)

