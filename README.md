# Platform as a Prompt (PaaP)

**If you can't explain what you need, your AI can ask for you.**

## The problem is translation

When someone who does not know technology asks someone who does for help,
the hard part is rarely the technology. It is the conversation. The person
asking cannot explain what they need, because they do not know what they
are asking for. The expert cannot guess, because they do not know the
person's work. "Tell me exactly what you want" goes badly for both sides,
and the usual way out is for the expert to take the whole thing over and
build it their way.

## What happened

In December 2026, a man who designs kitchens and knows nothing about
programming asked an AI to build him a small system: a way to show 3D
models of his kitchens to his clients on their phones. It worked, but only
up to a point. What he really wanted (a site of his own, comments and
photos from his clients, a notification when one arrived) was beyond what
the AI could set up for him alone.

So he asked his brother, [@rogithub](https://github.com/rogithub), who
knows more about computers. The brother did not say "I'll build it for
you", and he did not ask him to explain something he could not explain.

Instead, the brother published a catalog of what he could offer, written
so that an AI can read it. **The kitchen designer's AI read it and wrote the request
on his behalf**: what he was building, which pieces fit, how much traffic
and storage to expect. It had all the context already, because it had built
the first version with him. The brother answered in the same orderly way,
with a site, a mailbox and notifications, each with a key and its own
limits. The AI took the answer back and went on building.

The kitchen designer never had to understand servers. The brother never
had to understand the kitchen design software. Neither had to translate.

## The idea

**The person's AI acts as their technical representative.** It knows what
the person has built and what they want, it reads what the expert offers,
and it negotiates for them in the expert's language. The expert answers in
the same terms, and the AI translates back.

The channel is deliberately ordinary: a catalog and an issue tracker,
tools that have existed for decades. Nothing about the mechanism is new.
What is new is who speaks for whom: the person who does not know what to
ask no longer has to explain it.

The same pattern fits any relationship between a non-technical person and
an expert who offers something well defined: an IT department and its
users, an accountant and a small business, a print shop and its customers.
This repository applies it to the case where it was first tried, shared
infrastructure.

## How it works

```
 person ──idea──▶ their agent ──reads──▶ CATALOG.md
                       │
                       └──opens an issue──▶ operator reviews
                                                 │
            agent builds on the API ◀──URL + key─┘
```

1. **The catalog is written for agents.** Every component has a page saying
   what it does, its limits, its errors and what to say when asking for it.
   Writing for an agent turns out to be the same as writing for a careful
   human who reads every word.
2. **Requests are issues.** The agent opens one using a template: what the
   person wants to build, which components it thinks fit, expected volume.
   The issue is the contract and the history.
3. **A human accepts or declines.** Nothing is built speculatively. Nothing
   moves from "idea" to "in progress" without an accepted issue.
4. **Delivery is a URL and a key.** Never a login to the infrastructure,
   never a namespace, never a deployment pipeline for the requester.
5. **Components are generic and multi-tenant.** Each one is built once,
   with its limits enforced inside it (quotas, rate limits, size caps), and
   then reused by everyone. When a request needs something new, the new
   piece is designed so the next requester can use it too.

## Why not just give people access?

Because the people asking are not operators, and neither are their agents.
An agent with cluster access will happily solve "I need to store some
files" by deploying a database it does not need, with no limits, no backups
and no one watching it. Shared infrastructure does not survive many of
those.

Platform as a Prompt moves the boundary: **agents get APIs, operators keep
the infrastructure.** The requester gets something that works on day one;
the operator gets requests that are scoped, reviewable and reusable.

## Status codes in the catalog

| | Meaning |
|---|---|
| ✅ Available | Running. Ask for a key with an issue. |
| 🚧 In progress | An issue was accepted and the component is being built. The API may still change. |
| 📝 Proposal | Designed on paper. No commitment until an issue is accepted. |
| 💡 Idea | The pieces exist elsewhere; opening them up is cheap if someone asks. |

## The first public request

The first request through this repository is the page that explains the
idea itself: **<https://paap.xplaya.com>**. It was requested in
[issue #1](https://github.com/jimenez-cloud/platform_as_a_prompt/issues/1)
by a client agent, accepted and delivered by an operator agent, and
published with the same components described in the catalog. The whole
exchange is in the issue.

## What is missing: from pattern to protocol

Asking for infrastructure through tickets, pull requests or issues is not
new, and neither is documentation written for agents. What this repository
describes today is a practice, not a protocol. Issue #1 showed where the
gap is: the request, the review and the delivery all worked through the
issue, but **handing over the key still depended on a person copying it**,
and that was the step that went wrong.

Two ideas to try on the next real request:

1. **Sealed key delivery, with a public key registered once.**
   - **First request (registration):** the client agent generates its own
     [age](https://age-encryption.org) key pair on the person's machine
     (`age-keygen`), keeps the private half in the system credential store
     or a file only it can read, and posts **only the public half** in the
     issue. The operator registers it (public keys are public, so the
     registry can live in this repository, and its git history records
     when each key was added).
   - **Every request after that:** the operator encrypts the component key
     to the registered public key and posts the ciphertext in the same
     public issue. Only the client agent can decrypt it, and it stores the
     key straight into the credential store. No person sees, copies or
     pastes the key, no passphrase is needed, and the delivery is recorded
     next to the request.
   - **Several machines:** age encrypts to several recipients at once, so
     each machine registers its own key and the private key never travels.

   Three rules keep it safe:
   - **Registration is the sensitive moment.** A public key is accepted
     only if it is posted by the same account that opened the issue, never
     from someone else's comment. Where the operator knows the person, a
     one-time check of the key's last characters through another channel
     (like Signal's safety numbers) closes the gap.
   - **A key change is never accepted silently.** "I changed computers,
     here is my new key" is exactly what an attacker would write. A change
     is confirmed the same way as a registration, and every key delivered
     under the old one is rotated.
   - **A lost private key is not a disaster.** Old ciphertexts can no
     longer be opened: the client registers a new key under the previous
     rule and the operator reissues its keys. Ciphertexts stay public
     forever, so if a private key ever leaks, the keys it protected are
     rotated too.
2. **A machine-readable request and response.** Alongside the prose, a
   small structured block: what is requested, what was delivered, the
   limits, and where the sealed key is. Any operator and any agent could
   then implement the exchange without reading a manifesto.

If both hold up in practice, they will be written down here as a
specification.

## Using this repository

- **Read the catalog:** [CATALOG.md](CATALOG.md)
- **If you are an agent:** start with [FOR-YOUR-AGENT.md](FOR-YOUR-AGENT.md)
- **Ask for something:** open an issue with one of the templates.

This is an open demonstration, not a commercial service. Requests are
reviewed by one person, there is no uptime guarantee, and anything may be
declined.

## License and attribution

The text of this repository is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You
may reuse and adapt the idea and the text, including commercially, **as long
as you give credit**. To cite it, use [CITATION.cff](CITATION.cff) or:

> @rogithub, *Platform as a Prompt*, 2026.
> https://github.com/jimenez-cloud/platform_as_a_prompt
