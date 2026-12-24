[← Decentralized Systems](../README.md) | [Previous: Architectures](02-Architectures.md) | [Next: Identity and trust →](04-Identity-and-Trust.md)

# Finding peers and data

> **In short:** a newcomer needs one known contact to get in. After that, peers pass on news like gossip, use arithmetic to work out who holds an item, and check data by its fingerprint.

With a central server, finding things is a database query. Without one, a system must answer three questions: how do I **join**, how does **news spread**, and **who has** the item I want?

## Joining: the bootstrap problem

A new peer knows nobody, and it cannot ask the network where the network is. Common ways in:

- A list of long-running **bootstrap nodes** shipped with the software
- DNS names that return the addresses of active peers
- Peers remembered from last time
- Peers on the same local network, or an invitation from a friend

The first two are small central points. They matter only when joining: if they fail, connected peers carry on, but new ones may be locked out. Good systems use several methods.

### Getting through home routers

*A practical detail. You can skip it on a first read.*

Most home devices sit behind **NAT** (network address translation), where a router shares one public address among many devices and drops unexpected incoming traffic. Two peers behind NAT cannot simply connect. They usually need:

1. A public helper that tells each peer how it appears from outside (**STUN**)
2. **Hole punching:** both peers send at the same moment, so each router believes its own device started the conversation
3. A **relay** (**TURN**) that forwards traffic if that fails

This is why even "serverless" apps often depend on a few servers.

## Spreading news: gossip

In a **gossip protocol**, each node regularly tells a few random peers what it knows, and they do the same. It spreads like a rumor.

If each informed node tells one new node per round, the number informed doubles: 1, 2, 4, 8. Reaching 1,000 nodes takes about $\log_2 1000 \approx 10$ rounds in this ideal case. In reality some messages reach nodes that already know, so it takes somewhat longer, but growth stays logarithmic.

Gossip has no critical node and tolerates losses well. In exchange, it sends duplicates and gives no exact moment when everybody knows.

## Finding data: distributed hash tables

Imagine a library with no catalogue and no librarian, where a rule tells you the shelf: "take the title, compute a number, and go to that shelf". Everyone who follows the rule finds the same shelf, so nobody needs a list.

A **distributed hash table** (DHT) works like that. A rule turns each **key** (the name of an item) into the **node** that should store it. Nodes and keys are given IDs from the same range, and a key is stored on the nodes whose IDs are *closest* to it.

**Kademlia**, the design behind BitTorrent's DHT, measures closeness with **XOR**, a bit-by-bit comparison that gives 1 where the bits differ:

$$
d(a, b) = a \oplus b
$$

Read the result as a number: the smaller it is, the closer the two IDs. This is a distance between *IDs* and has nothing to do with geography.

A small example with 4-bit IDs (Kademlia uses 160 bits). The nodes are sorted by their distance from the key `1011`:

```csharp
int key = 0b1011;
int[] nodes = [0b0010, 0b0111, 0b1000, 0b1010, 0b1110];

foreach (int node in nodes.OrderBy(n => n ^ key))
    Console.WriteLine($"node {node:b4}  XOR {key:b4} = {node ^ key:b4}  (distance {node ^ key})");

// Output:
// node 1010  XOR 1011 = 0001  (distance 1)
// node 1000  XOR 1011 = 0011  (distance 3)
// node 1110  XOR 1011 = 0101  (distance 5)
// node 0010  XOR 1011 = 1001  (distance 9)
// node 0111  XOR 1011 = 1100  (distance 12)
```

The key `1011` belongs on node `1010`. Look at `0111`: it is close to `1011` when compared as ordinary numbers (7 and 11), yet it is the farthest by XOR, because the *leading* bit differs. XOR distance rewards a long shared prefix.

### Why lookups are fast

Each node knows many peers near itself and only a few far away. To find a key, it asks the closest peers it knows, who reply with peers that are closer still.

```mermaid
sequenceDiagram
    participant Y as You (0010)
    participant A as Peer 1110
    participant B as Peer 1000
    participant C as Peer 1010
    Y->>A: Who is near 1011?
    A-->>Y: Try 1000
    Y->>B: Who is near 1011?
    B-->>Y: Try 1010
    Y->>C: Do you have 1011?
    C-->>Y: Yes, here it is
```

Each step fixes at least one more leading bit, which cuts the remaining search space at least in half. A lookup therefore takes about $\log_2 n$ steps for $n$ nodes. For a million nodes that is about 20 steps, and usually fewer.

To cope with **churn** (peers constantly arriving and leaving), a Kademlia node stores each item on the $k$ closest nodes, and asks several peers in parallel. The paper suggests $k = 20$ and 3 parallel requests.

A DHT finds an **exact key**. It cannot answer "files about cats" by itself, so searching by keyword needs a separate index.

## Trusting the answer: content addressing

If a stranger sends you a file, how do you know it is the right one? Name the data by its own hash. This is **content addressing**:

```csharp
using System.Security.Cryptography;
using System.Text;

string address = Address("Meet at noon");

Console.WriteLine(address[..16]);
Console.WriteLine($"Honest peer:    {Address("Meet at noon") == address}");
Console.WriteLine($"Dishonest peer: {Address("Meet at nine") == address}");

static string Address(string content) =>
    Convert.ToHexStringLower(SHA256.HashData(Encoding.UTF8.GetBytes(content)));

// Output:
// 614f2a1619ebb8fd
// Honest peer:    True
// Dishonest peer: False
```

The address *is* the check, so it does not matter who supplied the data. Git, BitTorrent, and IPFS all use this idea.

| | Location address | Content address |
| --- | --- | --- |
| Says | *Where* to look | *What* you want |
| Example | `https://example.com/report.pdf` | A hash such as `614f2a16...` |
| If the host disappears | The link breaks | Any other holder can supply it |
| If the content changes | Same address, different content | A different address |

Two limits: an address works only while somebody still **keeps** a copy, and since every edit creates a new address, "the latest version" needs a separate signed pointer. Signatures are the next topic.
