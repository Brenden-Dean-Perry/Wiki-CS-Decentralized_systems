[← Decentralized Systems](../README.md) | [Previous: Finding peers and data](03-Finding-Peers-and-Data.md) | [Next: Agreement without an authority →](05-Agreement-Without-an-Authority.md)

# Identity and trust

> **In short:** with no company to check passwords, people prove who they are with cryptographic keys. That works well, but anyone can create a million keys, so a system must never simply count identities.

A central service answers "who are you?" by checking a password against its database. With no shared database, identity must be something **anyone can verify**.

## Keys as identity

Each participant creates a **key pair**:

- The **private key** stays secret and creates signatures.
- The **public key** is shared, and checks them.

A **digital signature** shows that the holder of the private key approved this exact message.

```csharp
using System.Security.Cryptography;
using System.Text;

// Alice creates her own identity. No server issues it.
using var alice = ECDsa.Create(ECCurve.NamedCurves.nistP256);
byte[] publicKey = alice.ExportSubjectPublicKeyInfo();

byte[] message = Encoding.UTF8.GetBytes("Pay Bob 5");
byte[] signature = alice.SignData(message, HashAlgorithmName.SHA256);

// Any peer holding Alice's public key can check the message offline.
using var verifier = ECDsa.Create();
verifier.ImportSubjectPublicKeyInfo(publicKey, out _);

byte[] tampered = Encoding.UTF8.GetBytes("Pay Bob 500");
Console.WriteLine($"Original: {verifier.VerifyData(message, signature, HashAlgorithmName.SHA256)}");
Console.WriteLine($"Tampered: {verifier.VerifyData(tampered, signature, HashAlgorithmName.SHA256)}");

// Output:
// Original: True
// Tampered: False
```

No server took part. Changing even one character breaks the signature, so untrusted peers can carry a message without being able to alter it. (They can still read it, unless it is also encrypted.)

**One trap: replay.** A valid signature stays valid. If Bob sends "Pay Bob 5" to the network ten times, the signature is correct ten times. Real protocols therefore put a unique number in every signed message and accept each number only once.

## What signatures do not prove

A signature proves *the same key signed this*. It does not prove that the key belongs to the real Alice. Connecting a key to a person is a separate problem, with several partial answers:

| Method | How it works | Weak point |
| --- | --- | --- |
| **Compare in person** | Scan a code on each other's screens | Does not scale |
| **Trust on first use** | Accept the first key seen, and warn if it changes | The first contact could be an impostor |
| **Web of trust** | Friends sign each other's keys | Few people keep it up |
| **Domain names** | The key is published at `alice.example` | Relies on DNS |
| **Certificate authorities** | A recognized organization vouches | Brings back central parties |

### Zooko's triangle

Names would ideally be **human-readable**, **secure** (nobody can claim yours), and **decentralized**. The observation known as **Zooko's triangle** says that simple naming systems achieve only two:

- `alice` on one website: readable and secure, but central
- A public key: secure and decentralized, but unreadable
- Nicknames anyone can choose: readable and decentralized, but not secure

Blockchain name systems try to get all three by having everyone agree on one shared list of names. They take on the cost of consensus to do it.

## Lost and stolen keys

There is no "forgot password" link when nobody runs the service.

- **Lost key:** the identity, and anything it controls, may be gone for good.
- **Stolen key:** the thief *is* you, as far as the system can tell.

Common protections are separate keys per device, **social recovery** (a group of chosen contacts can together approve a new key), and **multi-signature** rules, such as any 2 of 3 keys. Many users choose a company to hold their keys instead, which quietly brings back a central party.

## The Sybil attack

Creating a key pair is free, so one attacker can create a million identities. This is a **Sybil attack**, and it breaks any rule that counts heads: votes, ratings, or "ask 10 random peers".

An honest network of 1,000 peers looks safe until someone adds 9,000 fake ones. Now 9 of every 10 randomly chosen peers belong to the attacker.

The defense is to make influence depend on something that **cannot be copied for free**:

| Limit influence by | Scarce thing | Cost or drawback |
| --- | --- | --- |
| Proof of work ([page 6](06-Agreement-Among-Strangers.md)) | Computing power and energy | High energy use |
| Proof of stake | Money locked in the system | Favors those who already have money |
| Membership | Approval by existing members | No longer open to all |
| Social connections | Real relationships | Can be infiltrated, hard for newcomers |
| Reputation | A record of good behavior over time | Slow to build, and can be sold |

Proof of work and proof of stake are often described as ways to reach consensus. Their first job is this one: deciding **how much each participant's voice counts** when nobody can be counted by name.

### Eclipse attacks

An **eclipse attack** targets one victim: the attacker surrounds a node so that all of its connections lead to attacker-controlled peers. The victim then sees a false view of the network. Connecting to a varied set of peers, on different networks and kept over time, makes this harder.

## Spam

An open network receives messages from anyone, including spammers. With no central filter, each participant or server needs its own **local policy**: block lists, rate limits, or accepting messages from contacts only. Shared block lists save effort, but whoever maintains a popular one gains real power over the network.
