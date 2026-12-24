[← Decentralized Systems](../README.md) | [Previous: Agreement without an authority](05-Agreement-Without-an-Authority.md) | [Next: Governance and trade-offs →](07-Governance-and-Trade-offs.md)

# Agreement among strangers

> **In short:** if anyone can join, you cannot count votes, because one person can pretend to be thousands. Blockchains count something costly instead: computing work, or money at risk.

This is the most advanced page in the guide. It builds on [blockchains](02-Architectures.md#blockchain) (a chain of blocks, each holding the hash of the one before), the [Sybil attack](04-Identity-and-Trust.md#the-sybil-attack), and [double spending](05-Agreement-Without-an-Authority.md#how-much-agreement-do-you-need).

## The problem

Thousands of strangers each keep a copy of a payment record. Someone must add the next block of payments, and everyone must accept the same one. Who gets to add it?

- *One fixed node?* Then that node is in charge, and the system is no longer decentralized.
- *A vote?* An attacker creates a million fake identities and wins.
- *Someone chosen by a contest or lottery that is expensive to enter?* This works, because fake identities do not make it cheaper to win.

Proof of work and proof of stake are two versions of the third answer.

## Proof of work

To add a block, a node (a **miner**) must solve a puzzle: find a number, the **nonce**, that makes the block's hash start with enough zeros. A hash looks random, so the only method is trial and error. Anyone can check the answer at once:

```csharp
using System.Security.Cryptography;
using System.Text;

foreach (int zeros in new[] { 2, 3, 4 })
{
    int nonce = 0;
    while (!Hash($"block-data:{nonce}").StartsWith(new string('0', zeros))) nonce++;
    Console.WriteLine($"{zeros} zeros: found after {nonce + 1:N0} tries, checked with 1 hash");
}

static string Hash(string s) =>
    Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(s)));

// Output:
// 2 zeros: found after 213 tries, checked with 1 hash
// 3 zeros: found after 3,041 tries, checked with 1 hash
// 4 zeros: found after 44,509 tries, checked with 1 hash
```

Each extra zero makes the search about 16 times longer on average, because these hashes are written with 16 possible symbols per position. Checking always takes one hash. Real networks set the difficulty more finely, by requiring the hash to be below a target number, and adjust it so that blocks keep a steady pace.

### Why this protects the past

Nodes follow the valid chain containing the **most total work**. Suppose an attacker wants to undo a payment 6 blocks back:

1. Changing that block changes its hash, so its puzzle must be solved again.
2. The next block contained the old hash, so it must be redone too, and so on for all 6.
3. Meanwhile, honest miners keep adding new blocks, so the attacker must also overtake them.

That is hopeless without a large share of the total computing power. With more than half, the attacker eventually succeeds. This is a **51% attack**.

### Never quite final

Two miners sometimes find a block at nearly the same time. The chain briefly splits (**forks**) until one side gets ahead, and blocks on the losing side are dropped. A payment in the newest block could therefore still disappear.

Each block added on top makes that less likely. In Bitcoin, where blocks arrive about every 10 minutes, people often wait for several before trusting a large payment. Agreement is **probabilistic**: ever more certain, but never absolutely final.

## Proof of stake

Proof of work costs a great deal of energy. **Proof of stake** replaces the energy with money at risk. Participants called **validators** lock up funds, their **stake**. The protocol picks validators to propose blocks, and the others vote. A validator that provably cheats, for example by signing two conflicting blocks, loses some or all of its stake (**slashing**).

Creating a thousand identities does not help, because the same money would only be divided among them.

Ethereum works roughly like this:

1. Time is divided into **slots** of 12 seconds, and 32 slots form an **epoch** (6.4 minutes).
2. In each slot, one randomly chosen validator proposes a block, and a group of others votes on it.
3. The first block of each epoch is a **checkpoint**. Votes link one checkpoint to the next.
4. When validators holding at least **two-thirds** of all stake have voted for those links, the earlier checkpoint becomes **final**. This normally takes about two epochs.
5. Reversing a finalized block would cost the attackers at least one-third of all staked funds.

The two-thirds figure echoes the previous page: voting is safe while less than one-third misbehave. Here the thirds are of *money*, not of nodes.

## Side by side

| | BFT voting (previous page) | Proof of work | Proof of stake |
| --- | --- | --- | --- |
| **Who takes part** | A known list | Anyone with hardware | Anyone with a stake |
| **What counts as a vote** | One node | Computing power | Locked money |
| **Safe while attackers hold** | Under 1/3 of nodes | Under about 1/2 of computing power | Commonly under 1/3 of stake |
| **Is a decision final?** | Yes, at once | Never fully, only more likely | Often yes, after a delay |
| **Main cost** | Many messages | Energy | Locked money, complexity |

## Do you need this?

Usually not. Work down this list and stop at the first "yes":

1. Can each item have **one owner**? The owner's signature settles it.
2. Can changes be **merged** in any order? Use a CRDT.
3. Are the participants **known**? Use voting: BFT if some may lie, or [crash-tolerant consensus](../../distributed-systems/docs/07-Consensus.md) if they trust each other.
4. Must strangers agree on one shared record? Only then is open, blockchain-style consensus the right tool.
