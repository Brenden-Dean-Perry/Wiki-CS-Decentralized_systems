# Decentralized Systems

A guide to systems that work without anyone being in charge: how the participants find each other, prove who they are, agree, and keep going.

## What it is

Email has no head office. Your provider, your employer's server, and a server in someone's garage can all exchange messages, because they follow the same rules. If one provider closes, email continues.

That is a **decentralized system**: one in which **no single party controls the whole**. Independent participants cooperate through a shared **protocol**, a public set of message formats and rules.

Compare a messaging app run by one company. It may use thousands of servers, but the company can change the terms, read or delete data, or close the service. It is *distributed* (many machines) but not *decentralized* (one authority). The [comparison guide](../centralized-vs-decentralized-vs-distributed/README.md) covers that difference in detail.

## What problem it solves

| With one operator | With no single operator |
| --- | --- |
| If the operator closes, the service ends | Others continue |
| The operator can block anyone | Each participant decides only for itself |
| Users accept whatever terms it sets | Users can move, or run their own node |
| One break-in can expose everyone | A break-in exposes one part |

The price is that jobs the operator did quietly now need explicit solutions:

| The operator used to... | Now the system needs... | Page |
| --- | --- | --- |
| Keep the directory of users and data | A way to find things with no central list | [3](docs/03-Finding-Peers-and-Data.md) |
| Check passwords and block fakes | Identity that anyone can verify | [4](docs/04-Identity-and-Trust.md) |
| Decide which update came first | Agreement among parties who may lie | [5](docs/05-Agreement-Without-an-Authority.md) and [6](docs/06-Agreement-Among-Strangers.md) |
| Release upgrades and make rules | A way to make decisions together | [7](docs/07-Governance-and-Trade-offs.md) |

## Why these systems were created

The early internet was built so that separately run networks could connect without a central controller, and email grew up the same way. Later systems reacted to new central points: file-sharing networks removed the central index, Bitcoin (2009) removed the bank from digital payments, and networks such as Mastodon and Matrix let communities run their own social and chat servers.

## Words to know first

| Word | Meaning here |
| --- | --- |
| **Node** | Any computer taking part in the system |
| **Peer** | A node that is equal to the others: it both uses and provides the service |
| **Operator** | The person or organization running a node |
| **Protocol** | The shared rules and message formats |
| **Hash** | A short fingerprint computed from data. The same data always gives the same hash, and changing anything gives a different one |
| **Consensus** | Everyone settling on the same decision, for good |

Other terms are explained where they first appear.

## A first example

Ana (`ana@uni.example`) emails Ben (`ben@work.example`):

```mermaid
sequenceDiagram
    participant A as Ana's server (uni.example)
    participant D as DNS
    participant B as Ben's server (work.example)
    A->>D: Which server takes mail for work.example?
    D-->>A: mail.work.example
    A->>B: Message for ben@work.example
    B->>B: Apply my own spam rules
    B-->>A: Accepted
```

1. **Finding:** Ana's server looks up Ben's server in DNS. No email company is involved.
2. **Exchange:** the two servers speak a shared protocol, SMTP, though different people run them, probably with different software.
3. **Local policy:** Ben's server decides for itself whether to accept. Nobody can force it to.

Those three ideas (discovery, a shared protocol, and local policy) appear in nearly every decentralized system.

Notice one more thing: DNS has a single shared root. Even email leans on something more central than itself. Real systems are decentralized **to a degree, and in particular parts**.

## Pages

1. [Control and trust](docs/01-Control-and-Trust.md): what can be decentralized, and how to measure it
2. [Architectures](docs/02-Architectures.md): federated, peer-to-peer, and blockchain designs
3. [Finding peers and data](docs/03-Finding-Peers-and-Data.md): bootstrapping, gossip, hash tables, and content addressing
4. [Identity and trust](docs/04-Identity-and-Trust.md): keys, signatures, and fake identities
5. [Agreement without an authority](docs/05-Agreement-Without-an-Authority.md): merging changes, and voting when some voters lie
6. [Agreement among strangers](docs/06-Agreement-Among-Strangers.md): proof of work and proof of stake
7. [Governance and trade-offs](docs/07-Governance-and-Trade-offs.md): upgrades, moderation, why centers come back, and when to decentralize

| If you want... | Read |
| --- | --- |
| The overview | 1, 2, and 7 |
| How the parts work | Add 3 and 4 |
| How agreement and blockchains work (the hardest part) | Add 5, then 6 |

## Related guides

- [Centralized vs. Decentralized vs. Distributed](../centralized-vs-decentralized-vs-distributed/README.md)
- [Distributed Systems](../distributed-systems/README.md): decentralized systems are nearly always distributed too, so timeouts, clocks, and replication apply here as well

## Further reading

- Paul Baran, [On Distributed Communications: I. Introduction to Distributed Communications Networks](https://www.rand.org/pubs/research_memoranda/RM3420.html) (1964)
- Maymounkov and Mazières, [Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf) (2002)
- [Matrix Server-Server API](https://spec.matrix.org/v1.16/server-server-api/), a complete federation protocol
- ethereum.org, [Proof-of-stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
