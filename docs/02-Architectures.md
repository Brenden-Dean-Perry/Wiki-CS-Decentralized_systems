[← Decentralized Systems](../README.md) | [Previous: Control and trust](01-Control-and-Trust.md) | [Next: Finding peers and data →](03-Finding-Peers-and-Data.md)

# Architectures

> **In short:** there are three main shapes. In a *federation*, independent servers cooperate. In *peer-to-peer*, users' own devices do. A *blockchain* adds one shared record that everyone agrees on.

Decentralized systems come in a few standard shapes. They differ mainly in **who runs the nodes** and **how much each node must know**. The table at the [end of the page](#comparison) puts them side by side.

## Federated

Independent servers each serve their own users, and exchange data using a shared protocol.

```mermaid
flowchart LR
    subgraph U["uni.example"]
        SA[Server A]
    end
    subgraph W["work.example"]
        SB[Server B]
    end
    subgraph H["hobby.example"]
        SC[Server C]
    end
    Ana --> SA
    Ben --> SB
    Cara --> SC
    SA <--> SB
    SB <--> SC
    SA <--> SC
```

**An address names the server**, as in `ana@uni.example`, so finding a user is easy: ask that server.

Federated systems differ in *what they copy*:

- **Email** delivers a message to the recipient's server, and that is all.
- **Mastodon** and other apps using **ActivityPub** (a W3C standard) deliver posts to the servers of followers.
- **Matrix** copies a room's history to every server with a member in the room, so the room survives if any one of those servers disappears.

**Weakness:** if your server closes, your address goes with it, unless the protocol lets an identity move between servers.

## Peer-to-peer

Every participant's device is a **peer** that both uses and provides the service. The connections between peers form an **overlay network**, a logical network on top of the internet. Two peers that are neighbors in the overlay may be on different continents.

### Unstructured

Peers connect to whichever others they happen to know. To find something, a peer asks its neighbors, who ask theirs (**flooding**). A **time-to-live** (TTL), a hop limit that counts down, stops messages from circulating forever.

With 5 new neighbors at each hop and a TTL of 4, one search sends about $5 + 25 + 125 + 625 = 780$ messages, and can still miss a rare file that is 5 hops away.

### Structured

Each peer is responsible for a defined part of the data, set by a mathematical rule. Any peer can then work out *who should have it*, and reach that peer in a few steps. This is a **distributed hash table** (DHT), covered in [Finding peers and data](03-Finding-Peers-and-Data.md).

### Super-peers

Some devices are fast, always on, and reachable. **Super-peers** take on extra work such as indexing for weaker peers. It is efficient, and it also shows a pattern that keeps returning: decentralized systems tend to grow centers.

## Blockchain

Participants all keep a copy of the same ordered record. Updates are grouped into **blocks**, and each block contains the **hash** (a short fingerprint) of the one before.

```mermaid
flowchart LR
    B1["Block 1<br/>previous: none"] --> B2["Block 2<br/>previous: hash of 1"]
    B2 --> B3["Block 3<br/>previous: hash of 2"]
```

Changing block 1 changes its hash, which no longer matches the value stored in block 2, and so on up the chain. Tampering is therefore easy to **detect**. The chain alone does not **prevent** someone from producing a whole alternative version. That takes a consensus mechanism, covered in [Agreement among strangers](06-Agreement-Among-Strangers.md).

A **full node** is one that stores the record and checks every block itself. Because every full node repeats the same work, adding nodes makes a basic blockchain more resilient but **not** faster.

## Local-first software

A related approach keeps the main copy of the data on each user's device. The app works offline and merges changes when devices meet. Servers may help with syncing, but are not the authority. Merging relies on data types designed for it (**CRDTs**), covered on [page 5](05-Agreement-Without-an-Authority.md#agreement-by-merging-crdts).

## Comparison

| Architecture | Who runs nodes | Shared state? | Good at | Weak at | Examples |
| --- | --- | --- | --- | --- | --- |
| Federated | Many server operators | No | Usability, moderation by community | Users depend on their server | Email, Matrix, Mastodon |
| Unstructured P2P | Users | No | Simplicity, coping with change | Finding rare items | Early Gnutella |
| Structured P2P | Users | No | Finding exact items efficiently | Constant upkeep, fuzzy search | BitTorrent's peer lookup |
| Super-peer | Users, some doing more | No | Practical speed | Super-peers become targets | Later Gnutella |
| Blockchain | Anyone, or known members | **Yes** | One shared record without an owner | Throughput, cost | Bitcoin, Ethereum |

## Which to start from

- People want an account that "just works", and communities want their own rules → **federated**.
- Large public files, and users with spare bandwidth → **structured P2P**.
- Strangers must agree on one shared record → **blockchain**.
- A few people share documents and are often offline → **local-first**.
