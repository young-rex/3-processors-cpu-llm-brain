# 47. Three Prerequisites Before Objects, Agents, and People Can Work Together

*Originally published on LinkedIn: <https://lnkd.in/p/gbJCzccY>*

Post 46 proposed a new kind of "program": not code in a single programming language, but objects, agents, and people joined by names and one-way messages. Let's make that concrete with one participant from each of the CPU, LLM, and brain stacks: Alice is an invoice-checking object, Bob is a review agent, and Carol is a finance lead. **What must be in place for them to work together when Alice responds in microseconds, Bob takes seconds, and Carol may take hours?**

Start with three prerequisites: names that reach them, messages they can send and receive, and a digital environment those messages can travel through. Post 45's authority question sits on top of this, so assume here that Carol is already authorized to decide.

## 1. Prerequisite 1: A common name

With only three participants, a tiny fixed lookup from each name to where that participant sits is enough:

```
Alice  →  a wrapper around the object, inside the billing service
Bob    →  the agent's harness
Carol  →  an app on her phone
```

Calling them Alice, Bob, and Carol doesn't make them the same kind of thing inside, and it shouldn't. It lets a sender refer to any of them the same way. That table, with whatever reads it and hands each message over, is what Post 45 called a carrier, at its smallest.

I say **name**, not **address**, on purpose. Three participants need no registries, routing protocols, or global address format. Structured, globally unique addresses become necessary when three grows into three thousand or three billion; scale changes how that lookup is managed.

The same arrangement can later put a team or organization behind one name.

**A common name is the first prerequisite: it is how a sender reaches a participant without caring what sits behind the name or how big it is.**

## 2. Prerequisite 2: A common act, sending a message

A name lets one participant point to another. To do anything together, they need one act that works in all three stacks: **sending a message**. Here is what that takes for each:

```
         When a message arrives                  To send one
Alice    the wrapper calls a method              the wrapper posts the result
Bob      the harness runs the model on it        the harness posts the model's output
Carol    it waits in an inbox until she looks    she types a reply
```

The act is native to Carol: human coordination has run on messages for as long as there have been people and organizations.

For Bob, messaging fits at the interaction surface. Bare model weights cannot listen, hold state, or act, but even the smallest agent is already hybrid, a model combined with CPU objects such as a loop, memory, and tools. That surrounding software is what receives and sends.

Alice is where software engineers pause, and they're right to. Most software today is written around synchronous calls, and an ordinary object sits inert in memory, unable to wake up and read a message. The wrapper does that for it, so Alice joins without ceasing to be a plain object.

Why one-way? A call that **blocks until the recipient answers** cannot be the shared primitive, because it obliges the recipient to answer the waiting caller. A person or an agent may pass the request on, reply through another path, or never answer at all. A one-way message carries no such obligation, so the sender posts it and carries on.

Any reply arrives as a separate message, microseconds or hours later. Request-and-reply can still be built on top whenever code wants to wait.

The style is not new: the actor model made sending messages the basic act of computation [1], Smalltalk was built around objects that send one another messages [2], and message queues carry it today.

A common act does not mean a common language. Alice understands only a strict format, so something like Bob has to translate. Sending unifies reaching, not what goes inside the envelope.

**Sending a message is the second prerequisite: one shared act every participant can perform, natively or through machinery around it, with any reply arriving as a message of its own.**

## 3. Prerequisite 3: A common digital environment where messages can travel

Names and messages stay ideas on a whiteboard until a message from one participant can actually reach another. Alice and Bob have no bodies; they cannot walk down a hallway or hand Carol a piece of paper. For this design, the viable choice is **the digital computing environment**, in practice networked computers and the internet.

Alice and Bob are natives there. Carol is not. A biological brain lives in flesh and blood, so **the brain stack has to make a compromise**: a person joins through a device. That stack doesn't lack organization. What it lacks are **digital-facing units** that people own; today a person is reached through accounts that platforms own.

This floor does not need those units yet. For Carol to take part, three things are enough:

- **A device**, such as a phone or a laptop.
- **An inbox under her name**, where a message from Bob can wait until she looks.
- **A reply that comes back as a message** and says which message it answers, as an email reply already does.

None of this is science fiction. Email and messaging apps already show that programs, bots, and people on devices can share one digital environment.

**A common digital environment is the third prerequisite: all three stacks can share it, and the brain stack enters it through a person using computing devices.**

## 4. The three at work, and where the floor ends

Here is a small piece of billing work, close to the fee change that Post 45 opened with. Each message carries a number, and a reply says which number it answers.

1. **Alice** checks a batch of customer billing adjustments and spots a **fee waiver** that exceeds the limit for automatic approval. Its wrapper marks message #1 as pending and posts it to **Bob** with the invoice record and the rule that tripped.
2. **Bob** reads #1, pulls together the customer's recent history, and writes a three-line plain-English summary. It posts that to **Carol** as #2, and records that #2 was opened to resolve #1.
3. **Carol** opens #2 on her phone, weighs the context, and replies: *"Approve this one, but cap the waiver at 50 dollars."*
4. **Bob** sees that the reply answers #2, which was opened to resolve #1. It turns Carol's words into the structured fields Alice requires and posts them to **Alice** as the answer to #1.
5. **Alice** matches that answer to its pending message, validates the cap against its rules, records the capped waiver, and moves on.

The gap between steps 2 and 3 is where this floor is tested, because Carol may take hours. No thread sits waiting for her. Alice's pending request and Bob's link between the two requests must survive a restart. If Carol never answers, no approval reaches Alice, and the waiver stays unapproved. Reminding her is easy to add. Asking someone else instead raises the question of who else may decide, which belongs to the layer above.

Nothing here asks any of the three to change how it works inside. Still, this is the floor, not the whole house. Three big questions remain for the posts ahead:

1. **How do three names scale to millions?** A name has to become real addressing and carrying across runtimes, languages, and passive objects. I have taken this up in the *Lemina Addressing Metamodel* and its proof-of-concept suite [3].
2. **How does a person get a persistent digital presence of their own?** It should hold their context and filter routine traffic, so their small working memory isn't flooded.
3. **What happens behind the door of a composite brain unit?** Replace **Carol** with **Finance**, **Wonderland** (a restaurant of forty people), or **US** (a nation of hundreds of millions). One name still works at the door, but an organization has no brain of its own. *Who or what* inside receives the message, and how do the people there coordinate?

**A common name, a common act of sending a message, and a common digital environment are the minimal floor for bringing objects, agents, and people onto common ground. Everything harder, from scaling names to persistent digital presence and coordination inside organizations, builds on top of that floor.**

---

## References

[1] Carl Hewitt, Peter Boehler Bishop, and Richard Steiger, "A Universal Modular ACTOR Formalism for Artificial Intelligence," *Proceedings of the Third International Joint Conference on Artificial Intelligence*, pp. 235–244, 1973. <https://www.ijcai.org/proceedings/1973/0031.pdf>. Introduces actors, units of computation that interact by sending one another messages.

[2] Alan C. Kay, "The Early History of Smalltalk," *ACM SIGPLAN Notices* 28(3): 69–95, March 1993. <https://doi.org/10.1145/155360.155364>. Recounts how Smalltalk was built around objects that communicate by sending messages.

[3] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, mediated one-way delivery, and handoff to a registered backing entity.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 45: *Why Brain Is in the Newsletter Title* <https://lnkd.in/p/gDXrzEGj>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
