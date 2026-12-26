---
layout: post
title: Introduction to Cryptography
tags: [cryptography]
---
## Foreword
Cryptography is a large area. For many of us practitioners, some details are not so important on the job;
this prompts a temptation not to concern ourselves with developing an understanding of cryptography at all.
I believe for a software developer, the sweet spot lies somewhere in the middle: there is real value in
understanding cryptographic building blocks ("cryptographic primitives") and their orchestration in protocols
such as *Transport Layer Security* (TLS). However, the burden of understanding nuances in their practical
implementation can be left to cryptographers and other specialists in the field.

That leads me to an early preface: do not implement cryptographic primitives or protocols from scratch in the
applications you write. It's been my philosophy for some time that there is perhaps no better way
to learn about technical topics than to get your hands dirty. Implement a relevant project yourself,
that still holds here. By all means, take on projects in an attempt to deepen your understanding. But tread
with caution when it comes to publishing your work for general use. Cryptography is an area where practical
implementations should almost without exception be left for experts in the field.

As an aside, beyond this: as with any technical subject, I highly encourage those reading to think deeply as
you read and thereafter. Mentally model the interactions you encounter and prompt your LLM of choice with any
questions which you're unsure about; your goal here after all is to develop a strong mental model of the relevant 
concepts. Reading passively typically promotes a more superficial understanding than deep engagement with
thought experiments.

My own background is not in cryptography in any meaningful sense. I worked at IBM on a networking product which
dealt with TLS and mutual TLS (a variant thereof) which prompted me to investigate cryptography at a deeper level.
Suffice to say, though, my experience lies entirely in utilising and developing on top of implementations written
by people much more knowledgeable than myself.

My goal in these articles is to build towards a discussion of TLS 1.3. TLS has been widely adopted to facilitate
secure communications between endpoints on the internet. It is most visible when you access a website in your web
browser. Practically every modern website (and particularly consumer-facing websites) uses TLS, which provides a
set of guarantees which will be discussed in due course. I'll contrast what TLS provides with *end-to-end encryption*,
which you might well have heard of before as well.

## Securing communications
Imagine you have two parties, Alice and Bob, who would like to communicate with each other securely over the internet.
I've used the word "securely" now multiple times, but the term alone is vague; what do we mean when we say we would
like communications to be "secure"? I'll provide an informal definition here to build towards what TLS provides,
but it's worth noting as a foreword: the computer network does not provide any of the following "by default" (i.e.,
without using something like TLS to fill these gaps):
1. **Confidentiality**. An outside observer (or "man in the middle" (MITM)) - a node on the path between Alice and Bob
    generally - should not be able to understand protected contents of message exchanged between Alice and Bob;
    peering at this data should only reveal an obfuscated variant thereof. For this, *encryption* is used.
2. **Integrity**. If Alice and Bob are communicating with each other, they should be able to verify that sensitive
    or relevant content has not been tampered with along its path through the network.

    This is different from providing encryption alone. Note that even when data has been encrypted, an interferer
    may still modify unprotected content if there is no integrity verification (even if it is encrypted, and they cannot
    decrypt it).
3. **Authentication**. When Alice and Bob are communicating with each other, they should be able to verify that they are
    communicating with the intended entity. That is to say, Alice should be satisfied with high confidence that who she
    is communicating with is really Bob, and vice versa in the case of mutual TLS (mTLS), where both entities in the
    exchange (generally *client* and *server*) present proof of their identities to one another.


