---
layout: post
title: Hash functions and message authentication codes (MACs)
tags: [cryptography]
math: true
---

## Hash functions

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

Why is finding a collision so much easier than finding a second pre-image? The
reason is the **birthday paradox**. In a room of only 23 people, the chance
that two share a birthday already exceeds 50%, even though a year has 365 days.
The catch is that you are not matching a single fixed date. Instead, you are
checking every pair of people in the room. With $$k$$ people there are
$$\frac{k(k-1)}{2}$$ pairs (253 pairs for 23 people), so the number of pairs
grows quadratically. A match therefore becomes likely once the group reaches
roughly the square root of the available outcomes ($$\sqrt{365} \approx 19$$).

The same square-root effect applies to hash functions, where it is known as the
**birthday bound**. For an $$n$$-bit digest ($$2^n$$ possible outputs), finding
a pre-image or second pre-image by brute force takes roughly $$2^n$$
evaluations, because the target digest is fixed. Finding *any* colliding pair,
however, takes only about $$\sqrt{2^n} = 2^{n/2}$$ evaluations before a
collision becomes likely, since each new digest can match any earlier one.
Collision resistance therefore offers at most $$n/2$$ bits of security:
achieving 128-bit collision resistance (around $$2^{128}$$ work) requires at
least a 256-bit digest, as in SHA-256.

### Secure Hash Algorithm 2 (SHA-2)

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

### Secure Hash Algorithm 3 (SHA-3)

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

#### Why capacity matters: preventing length-extension attacks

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

### SHAKE and cSHAKE: extendable-output functions (XOFs)

Fixed-length hashes such as SHA3-256 always stop after a single squeeze because
their digest fits inside one rate block. However, as we saw with the sponge
construction, we can keep squeezing. By applying `Keccak-f[1600]` repeatedly
and reading another $$r$$ rate bits each time, we can generate output of
arbitrary length.

That idea gives us *Secure Hash Algorithm Keccak* (SHAKE), the SHA-3 family's
extendable-output function (XOF). Rather than producing a fixed digest size,
SHAKE accepts both an input message and a desired output length, returning a
digest of arbitrary size. XOFs are useful whenever a protocol needs
variable-length pseudorandom output. Examples include deriving multiple keys,
generating masks, or producing non-standard digest lengths without stitching
separate hash calls together.

Two variants are standardised: **SHAKE128** (capacity 256 bits, rate 1344 bits)
and **SHAKE256** (capacity 512 bits, rate 1088 bits). Note that the number in
the name is the maximum *security strength* in bits, not the output length. A
shorter output limits collision resistance through the birthday bound (a
128-bit output still gives at most 64 bits of collision resistance).
Conversely, requesting more bits cannot push security past the capacity limit
($$c/2$$, giving 128 or 256 bits). SHAKE also uses distinct padding bits from
SHA-3, so a 256-bit digest from SHAKE256 differs completely from SHA3-256 on
the same input.

#### cSHAKE and domain separation

Larger systems often reuse the same hash function for different purposes, such
as hashing a message for a signature and deriving a session key. If both
contexts share the exact same hash function, an output from one place could be
replayed or confused with an output from another. Cryptographers prevent this
with **domain separation**: tweaking the hash function so each context behaves
like its own independent hash function.

**cSHAKE** (*customisable SHAKE*), defined by the National Institute of
Standards and Technology (NIST) in Special Publication 800-185, builds domain
separation directly into SHAKE. Alongside the input and desired output length,
cSHAKE accepts two optional strings:

- a **customisation string** chosen by the application (such as `"order-hash"`
  or `"key-derivation"`) to isolate its use from other contexts;
- a **function-name string** reserved for NIST-standardised constructions built
  on top of cSHAKE.

Before absorbing the message, cSHAKE absorbs an encoded block containing these
two strings, steering the sponge into a distinct starting state. Changing the
customisation string yields an independent hash function, even on identical
inputs. When both strings are empty, cSHAKE falls back to standard SHAKE.

#### TupleHash: hashing structured inputs

Domain separation prevents collisions *between* hash functions, but another
subtle problem appears when hashing *multiple fields* together. Suppose an
application hashes the fields of a purchase order by concatenating them into a
single input string and passing it to cSHAKE:

```
username := "Bob"
item := "speakers"
quantity := "1"
price := "1100"

digest := cshake(
    input = username || item || quantity || price,
    output_length = 256,
    custom_string = "order-hash",
)
```

Here `||` denotes concatenation, so the input string becomes
`"Bobspeakers11100"`. Because the boundaries between fields are lost, ordering
quantity `1` at price `1100` produces the exact same digest as quantity `11` at
price `100`. Both concatenate to `"Bobspeakers11100"`.

**TupleHash**, introduced alongside cSHAKE in the same NIST specification,
removes this ambiguity. It takes a tuple (an ordered list) of separate inputs
and *serialises* them unambiguously by prefixing each field with its length
before hashing. Conceptually (omitting bit-level encoding details), the order
above becomes:

```
digest := cshake(
    input = "3" || "Bob" || "8" || "speakers" || "1" || "1" || "4" || "1100",
    output_length = 256,
    function_name = "TupleHash",
    custom_string = "order-hash",
)
```

Now the two orders encode differently: `"1" || "1" || "4" || "1100"` cannot be
confused with `"2" || "11" || "3" || "100"`. TupleHash also passes
`"TupleHash"` via cSHAKE's `function_name` parameter, separately from the
caller's `custom_string`. That keeps TupleHash digests domain-separated from
plain cSHAKE calls and from other applications.

### Password hashing

As noted earlier, general-purpose hash functions such as SHA-2 are not suitable
for every use case. Password storage is the classic example.

When a service authenticates users with passwords, it should never store those
passwords in plaintext. If the database leaks, every user's credentials are
exposed - and because people reuse passwords across sites, the damage extends
beyond that one service. Encrypting stored passwords is not the right answer
either. The server never needs to recover a password, only verify it. Keeping a
decryption key on the server only shifts the secret rather than removing it.

Hashing looks like the natural fit. When a user registers, the server hashes
their password and stores the digest. When they log in, the server hashes the
submitted password and checks whether the digests match. Thanks to pre-image
resistance, an attacker who steals the database cannot invert a digest back
into the password.

Yet hashing passwords with a plain general-purpose hash such as SHA-256 fails
badly in practice, for two separate reasons.

#### Why plain hashes fail: salting

Unlike random cryptographic keys, human-chosen passwords have low entropy and
follow predictable patterns. Storing $$H(\text{password})$$ directly creates
two immediate weaknesses:

1. **Identical passwords produce identical digests.** Anyone viewing the
   database can immediately see which users share a password.
2. **Precomputed lookup tables.** An attacker can hash billions of common
   passwords once, or build compressed lookup structures called *rainbow
   tables*, and match stolen digests almost instantly. That single upfront
   effort compromises every account across every unsalted breach.

The fix is a **salt**: a unique, random value (at least 128 bits) generated
freshly for each password. Instead of hashing the password alone, the server
hashes the salt and password together - conceptually
$$H(\text{salt} \mathbin{\|} \text{password})$$ - and stores the salt in
plaintext alongside the digest.

A salt does not need to be secret. Its purpose is uniqueness: two users with
the same password receive different salts and therefore unrelated digests.
Precomputed tables become useless, forcing an attacker to mount a separate
guessing attack against each user's hash.

#### Why fast hashes fail: dedicated password hashers

Salting defeats precomputed attacks, but it does not solve the second problem:
general-purpose hash functions such as SHA-256 and SHA3-256 are built to be
*fast*. Speed is a virtue when verifying a multi-gigabyte file download, yet
for password storage it helps the attacker.

Once a password database leaks, an attacker runs an *offline* cracking attack
on their own hardware, with no rate limits or login lockouts. Modern GPUs and
specialised hardware such as Application-Specific Integrated Circuits (ASICs)
can evaluate billions of SHA-256 hashes per second. Even with unique salts, an
attacker can burn through huge password dictionaries and common variations at
that speed.

A legitimate user, by contrast, only logs in occasionally. Spending a few
hundred milliseconds to verify a password is barely noticeable to a human, yet
it raises an attacker's cost per guess by orders of magnitude.

Password storage therefore relies on dedicated **password hashing functions** -
a specialised class of *key derivation functions* (KDFs) - that are
intentionally slow. They expose a tunable *work factor* so defenders can raise
the cost as hardware improves. Two design strategies matter in practice:

- **Key stretching (CPU cost).** Earlier designs slow attackers down by
  iterating a fast primitive many thousands of times. **PBKDF2**
  (*Password-Based Key Derivation Function 2*) repeatedly applies a
  pseudorandom function such as a Hash-based Message Authentication Code (HMAC)
  built on SHA-256. **bcrypt**, based on the Blowfish cipher's expensive key
  setup, adds a small 4 KB state that makes naive GPU implementations harder.
  Both are huge improvements over bare SHA-256, yet neither needs much RAM, so
  parallel GPUs and ASICs still enjoy a large advantage over a server CPU.
- **Memory-hard functions.** Modern password hashers raise the cost of massive
  parallelism by requiring each hash call to allocate and access a large block
  of RAM (tens of megabytes or more). Fast memory is expensive to duplicate
  across thousands of GPU cores or custom ASICs, narrowing the gap between
  attacker hardware and a defender's server. **scrypt** pioneered this
  approach, and **Argon2** - winner of the 2015 Password Hashing Competition -
  refined it into the current standard.

#### What to use in practice

Argon2 comes in three variants:

- **Argon2d** accesses memory in patterns that depend on the password, giving
  maximum resistance to GPU and ASIC cracking at the risk of side-channel
  leaks.
- **Argon2i** uses data-independent memory access to resist side-channel
  attacks, trading away some resistance to hardware trade-off attacks.
- **Argon2id** combines both approaches - starting with data-independent passes
  before switching to data-dependent ones - and is the recommended default for
  password storage.

Argon2id lets you independently tune three parameters: *memory cost* (RAM per
hash), *time cost* (iterations), and *parallelism* (threads). You pick the
highest memory and time settings your authentication servers can sustain while
keeping login latency acceptable.

| Function | Approach | Memory-hard? | Practical guidance |
|---|---|---|---|
| **Argon2id** | Tunable memory, time, and parallelism | Yes | Recommended default for new systems |
| **scrypt** | Tunable memory and CPU cost | Yes | Solid fallback when Argon2id is unavailable |
| **bcrypt** | Expensive Blowfish key setup | Limited (4 KB) | Widely deployed, though weaker against custom hardware and truncates inputs at 72 bytes |
| **PBKDF2** | Repeated HMAC (for example, HMAC-SHA-256) | No | Use with high iteration counts only when required for compliance |

For new systems, **Argon2id** with a unique random salt per password is the
clear default. Where Argon2id is unavailable, **scrypt** or **bcrypt** are
solid fallbacks, and **PBKDF2** with a high iteration count remains an option
where compliance rules require it. Never hash passwords with bare SHA-2 or
SHA-3.

Finally, rely on a well-maintained library rather than assembling these pieces
by hand. Standard libraries generate the salt automatically and bundle the
algorithm, parameters, salt, and digest into one stored string, making future
work-factor upgrades painless. They also compare digests in *constant time* to
prevent timing side-channel leaks.

## Message authentication codes (MACs)
<!---
Content to come here ...
-->
