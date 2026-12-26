---
layout: post
title: Authentication and digital signatures
tags: [cryptography]
math: true
---

### Digital signatures

Suppose Alice knows for certain what Bob's public key is, $$pk_B$$, and wants
to verify that the party she is currently communicating with really is Bob.
She can use a **digital signature** scheme to check that the other party holds
the corresponding private key, $$sk_B$$.

A digital signature scheme is its own cryptographic primitive made up of two
algorithms:

- $$\text{Sign}(sk, h) \rightarrow \sigma$$, which uses a private key to
  produce a signature $$\sigma$$;
- $$\text{Verify}(pk, h, \sigma) \rightarrow \text{yes/no}$$, which uses the
  corresponding public key to check whether $$\sigma$$ is valid for that input.

Rather than signing raw data directly, real signature schemes sign a
cryptographic hash $$H(d)$$ of the data. Hashing maps arbitrary-length inputs
to a fixed-size digest and prevents structural attacks that would be possible
against raw inputs.

To prove Bob's identity, Alice generates a fresh random challenge (a nonce)
$$d$$ and sends it to the other party. Making $$d$$ a fresh random nonce stops
*replay attacks*: an attacker who captured an earlier signature from Bob cannot
reuse it to answer a new challenge.

Bob computes the hash $$H(d)$$, signs it with his private key to produce
$$\sigma = \text{Sign}(sk_B, H(d))$$, and returns $$\sigma$$ to Alice. Alice
then checks $$\text{Verify}(pk_B, H(d), \sigma)$$. If verification succeeds,
she can be confident that the responder holds the private key $$sk_B$$
corresponding to $$pk_B$$, because no one without $$sk_B$$ can feasibly forge a
valid signature for her fresh challenge.
