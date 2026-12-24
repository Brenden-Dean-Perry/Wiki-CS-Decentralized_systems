[← Decentralized Systems](../README.md) | [Previous: Agreement among strangers](06-Agreement-Among-Strangers.md)

# Governance and trade-offs

> **In short:** removing the operator does not remove decisions, it makes them slower and shared. Centers also tend to grow back. Decentralize when independence is a real requirement, and not to improve uptime.

Technology removes the central operator. It does not remove the need to make decisions. This page covers how decisions get made, why centers tend to return, and when decentralizing is worth it.

## Changing the rules

With one operator, an upgrade is a deployment. Here, many independent operators each choose whether to upgrade.

- A **backward-compatible** change lets old and new software keep working together. Blockchains call this a **soft fork**.
- An **incompatible** change separates those who upgrade from those who do not. Blockchains call it a **hard fork**. If enough people stay behind, two networks result.

Protocols therefore need these from the first version:

1. **Version numbers** in messages, so that nodes can discover what the other side supports
2. A rule for **unknown fields**, usually "ignore, but pass along"
3. **Extension points**, so that new features do not require changing the core

Slowness has a benefit too: nobody can impose a change that users reject. The other side of that is security fixes, which also spread slowly.

## Who decides?

| Model | How it works | Risk |
| --- | --- | --- |
| Standards body | Published, reviewed specifications (IETF, W3C) | Slow |
| Core developers | Maintainers propose, operators choose to adopt | Informal power that is hard to see |
| Token voting | Votes in proportion to holdings | Rule by the richest |
| Foundation | A non-profit guides development | Can become the new center |

Every system has governance. If nobody has described it, it still exists but is hidden.

## Moderation and law

No one can remove content everywhere. In a federation, each server sets its own rules and can refuse to connect to another (**defederation**). In peer-to-peer systems, the choice moves to each user.

This resists censorship, and also makes it harder to deal with abuse. Legal duties do not disappear either. A person who asks for their data to be deleted may find that copies exist on servers nobody can compel, or in a ledger designed never to forget. **Keep personal data out of permanent shared records.**

## Why centers come back

Decentralized systems tend to **recentralize** over time:

- **Economies of scale:** large operators run nodes more cheaply.
- **Steadier income:** Bitcoin miners join **pools** that share rewards, so a few pools direct much of the computing power.
- **Convenience:** most people prefer a large provider to running a server. Email is an open protocol, yet a few providers hold a large share of mailboxes.
- **Reputation:** large mail servers tend to distrust small unknown ones, which pushes users to the large ones.
- **Shared tools:** if most apps reach a network through one company's gateway, that company can block or watch them.

Ways to push back:

- Keep the cost of running a node low
- Make it easy to **move** between providers with your identity and data intact
- Support several independent implementations
- Measure concentration regularly, using something like the Nakamoto coefficient from [page 1](01-Control-and-Trust.md)

## The trade-offs

| You gain | You pay |
| --- | --- |
| No single party can shut it down | No single party can fix it quickly |
| Users are not locked in | Users carry more responsibility, such as keeping keys safe |
| Harder to censor | Harder to moderate |
| Survives the loss of any operator | Quality varies between operators |
| Open to new participants | Open to attackers |
| Rules cannot change on a whim | Improvements take years |

## When to decentralize

**Good signs**

- The participants are independent and will not accept one of them, or an outsider, being in charge.
- The system must outlive any single organization.
- Being blocked or shut down is a realistic threat.
- Participants gain directly from running nodes.

**Warning signs**

- "We need better uptime." Use redundancy with one operator. See [Distributed Systems](../../distributed-systems/README.md).
- All the participants already trust one organization, or have contracts with each other.
- You need fast changes, strict deletion, or quick support.
- One company would run most of the nodes anyway.

## Design checklist

- [ ] We can name the power we are removing, and who holds it today.
- [ ] We have listed every remaining center: bootstrap nodes, DNS, app stores, clouds, gateways.
- [ ] New nodes can join even if our own servers disappear.
- [ ] Creating many identities does not bring extra influence.
- [ ] Users can recover from a lost key, or clearly understand that they cannot.
- [ ] We use the weakest form of agreement that is still correct.
- [ ] Old and new versions can work together.
- [ ] The way decisions are made is written down.
