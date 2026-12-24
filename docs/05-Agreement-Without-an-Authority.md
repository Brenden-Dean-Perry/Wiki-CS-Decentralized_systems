[← Decentralized Systems](../README.md) | [Previous: Identity and trust](04-Identity-and-Trust.md) | [Next: Agreement among strangers →](06-Agreement-Among-Strangers.md)

# Agreement without an authority

> **In short:** agreement is the most expensive thing a decentralized system can do, so first find out how much you need. Often copies can simply be merged. If not, known participants can vote, even when some of them lie.

This page covers merging, and voting among *known* participants. The [next page](06-Agreement-Among-Strangers.md) covers what happens when anyone can join.

## How much agreement do you need?

| Level | Meaning | Example | Cost |
| --- | --- | --- | --- |
| **None** | Each node's view stands alone | File sharing, email | Lowest |
| **Eventual** | Copies may differ, but become the same after exchanging updates | Shared notes, a like counter | Low |
| **Total order** | Everyone agrees on one sequence of events | Money, unique names | Highest |

Why does money need the last one? Suppose Ana has 5 coins, and sends the same 5 to Ben and to Cara. Each payment looks valid alone, but both cannot be. Somebody must decide **which came first**. This is the **double-spend problem**.

A like counter has no such conflict. Whichever like arrives first, the total is the same.

**Consensus** is the formal word for that strongest kind of agreement: all honest nodes settle on the same decision, and it stays decided.

## Agreement by merging: CRDTs

A **conflict-free replicated data type** (CRDT) is a data structure designed so that copies can be changed separately and always merge to the same result.

The simplest is a counter that only grows. Suppose you count likes on a phone and a laptop, both offline.

- **A single number fails.** The phone counts 3 and the laptop counts 2. On merging, is the total 3, 2, or 5? If the same update arrives twice, is it 7?
- **One slot per device works.** Each device increments only its own slot. Merging keeps the larger value in each slot, and the total is the sum of the slots.

```csharp
// Each peer increments only its own slot.
var phone  = new Dictionary<string, int> { ["phone"] = 3 };
var laptop = new Dictionary<string, int> { ["laptop"] = 2 };

var onPhone  = Merge(phone, laptop);
var onLaptop = Merge(laptop, phone);
var repeated = Merge(onPhone, laptop);   // the same update arrives twice

Console.WriteLine($"{onPhone.Values.Sum()} {onLaptop.Values.Sum()} {repeated.Values.Sum()}");

static Dictionary<string, int> Merge(Dictionary<string, int> a, Dictionary<string, int> b) =>
    a.Keys.Union(b.Keys).ToDictionary(
        peer => peer,
        peer => Math.Max(a.GetValueOrDefault(peer), b.GetValueOrDefault(peer)));

// Output:
// 5 5 5
```

All three give 5: merged on the phone, merged on the laptop, and merged again with a repeated update. The order of updates does not matter, nor how they are grouped, nor whether they repeat. (The formal terms are **commutative**, **associative**, and **idempotent**.) Those are exactly the disruptions a peer-to-peer network causes.

**The limit:** a CRDT guarantees that copies end up the same. It does not guarantee a global rule such as "the balance never goes below zero", because each device decides without seeing the others. That is why a CRDT alone cannot solve double spending.

## Agreement among liars: Byzantine faults

If merging is not enough, participants must vote. Voting is harder when some of them lie.

A node that crashes is easy to reason about: it goes silent. A **Byzantine** node may do anything, including telling different peers different things. The name comes from a thought experiment about generals who must agree on a plan although some are traitors.

### How many honest nodes are needed?

Start with **3 nodes, one of them a liar**. You ask everyone, "Did Ana pay Ben?"

- One node may never answer, so you cannot insist on hearing from all three. You must be able to decide after 2 answers.
- If those two answers are "yes" and "no", one is a lie, and you cannot tell which. You are stuck.

Now take **4 nodes, one of them a liar**.

- Again, one may never answer, so you decide after 3 answers.
- The silent node may be honest and merely slow, so the liar may still be among those 3.
- Even then, 2 honest answers outweigh 1 lie.

So 4 nodes can handle 1 liar, and 3 cannot. In general, to tolerate $f$ Byzantine nodes you need

$$
n \ge 3f + 1
$$

nodes in total: 4 for one liar, 7 for two, 10 for three. In other words, **fewer than one-third may be dishonest**.

This is an intuition, not a full proof. The limit applies when messages can be delayed unpredictably, as on the internet. Under stricter assumptions, such as guaranteed delivery times plus digital signatures, fewer nodes can be enough.

Compare this with nodes that only crash and never lie. Then $2f + 1$ is enough, as [Consensus](../../distributed-systems/docs/07-Consensus.md) explains. Lying costs one extra node for every fault.

Protocols that vote this way are called **Byzantine fault tolerant** (BFT). PBFT is a classic example. They are quick, and a decision is final once made. But they need a **fixed list of voters**, and the number of messages grows quickly as voters are added.

What if there is no list, because anyone may join? That is the next page.
