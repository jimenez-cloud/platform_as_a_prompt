# Platform as a Prompt (PaaP)

**Your AI agent asks. The platform delivers. Nobody touches the servers.**

Platform as a Prompt is a way to run shared infrastructure for people who
build with AI agents but are not, and do not want to be, infrastructure
engineers.

Instead of giving people an account, a cluster or a console, you give their
**agent** a catalog. The agent reads it, works out which ready-made
components solve the problem, and opens an **issue** asking for them. A
human operator reviews the request, switches the components on and hands
back a URL and a key. The agent then builds against a small, documented API.

The interface to the platform is not a dashboard or a CLI. It is a prompt:
a catalog written so that an agent can understand it, plus an issue that
the agent writes.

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

## Where this came from

This repository is the public description of a pattern first put into
practice in December 2026 by [@rogithub](https://github.com/rogithub),
who acted as the "IT department" for his siblings.

One of them, who designs kitchens, asked for a way to show 3D models to his
clients on their phones and collect their comments. Instead of giving him
access to the servers, his agent read a catalog, opened an issue, and
received a static site publisher, a mailbox with photo uploads, and phone
notifications: three generic components, each with a key and enforced
limits, that anyone else can now request.

The first request through this public repository is the page that explains
the idea itself: **<https://paap.xplaya.com>**, requested in issue #1 and
published with the same components described in the catalog.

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
