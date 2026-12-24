[← Decentralized Systems](../README.md) | [Next: Architectures →](02-Architectures.md)

# Control and trust

> **In short:** "decentralized" is not a yes-or-no label. Look at each layer of a system, and ask how few parties would have to act together to control it.

"Is it decentralized?" rarely has a yes or no answer. The useful question is: **which parts are decentralized, and how much?**

## Control has layers

A system can be open in one layer and centralized in another:

| Layer | Question to ask | Example of a hidden center |
| --- | --- | --- |
| **Protocol** | Who can change the rules? | One company owns the specification |
| **Software** | How many independent implementations exist? | Everyone runs the same program, so one bug hits all |
| **Operators** | How many parties run nodes? | Two providers host most users |
| **Infrastructure** | Where do the nodes run? | Most are in one cloud provider |
| **Identity** | Who can grant or remove an account? | Login depends on one company |
| **Access** | How do people reach it? | One app store or website |

The system as a whole is only as independent as the *most central layer it cannot do without*.

## Measuring it

One simple measure is the **Nakamoto coefficient**: the smallest number of parties that could together take control of, or halt, the system.

Suppose anyone with more than 50% of a network's capacity can control it, and the operators hold these shares:

| Operator | A | B | C | D | 20 others |
| --- | --- | --- | --- | --- | --- |
| Share | 30% | 15% | 10% | 5% | 2% each |

A + B = 45%, which is not enough. A + B + C = 55%, which is. The coefficient is **3**, even though the network has 24 operators. Counting nodes would have given a far more flattering picture.

The number has limits. It treats operators as independent, although two of them could have the same owner, and it measures one layer at a time.

## What "trustless" means

Decentralized systems are sometimes called **trustless**. The term misleads. Trust does not vanish. It moves:

| Design | You no longer trust... | You still trust... |
| --- | --- | --- |
| Federation | One company for the whole network | The server you chose |
| Peer-to-peer with digital signatures ([page 4](04-Identity-and-Trust.md)) | The peer that hands you the data | The cryptography, and that the key really belongs to that person |
| Public blockchain | A bank or operator | The code, the cryptography, and that no group controls most of the network's resources |

A more accurate phrase is **trust-minimized**: you depend on fewer parties, and can check more for yourself.

## Permissionless and permissioned

- **Permissionless:** anyone can join without approval, as in BitTorrent or Bitcoin. Openness means the system must assume that some participants are hostile.
- **Permissioned:** known members are admitted, such as a group of banks. It is easier to secure and faster, but someone must decide who gets in.

This choice shapes everything that follows. If you know who the members are, you can count votes. If anyone can join, one person can appear as a thousand, and counting votes stops working. Page 4 returns to this problem, the **Sybil attack**.

## Four kinds of participant

When designing a protocol, assume that nodes may be:

1. **Honest:** they follow the rules.
2. **Faulty:** they crash or go offline without warning.
3. **Selfish:** they follow the rules only when it pays, for example downloading without sharing.
4. **Malicious:** they lie, send different answers to different peers, or work together to cause harm.

A distributed system with one operator mainly handles the first two. Decentralized systems must handle all four, which is the main reason they are harder to build.
