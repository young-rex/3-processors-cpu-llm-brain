# 51. Defining Programming-by-Name: A Composition Layer for Code, AI, and People

*Originally published on LinkedIn: <https://lnkd.in/p/gf4hkZXp>*

In Posts 48 and 49, I used *programming-by-name* as an informal nickname for building programs out of code, AI agents, and people joined by names and one-way messages. A nickname is useful while an idea is taking shape, but a nickname is not a specification. If engineers are going to evaluate this approach—or build with it—it needs a clear definition, a clear boundary, and a clear place in a software architecture.

This post defines **programming-by-name** formally as a composition mechanism across the CPU, LLM, and brain stacks. It explains where programming-by-name sits relative to ordinary objects and code, how it builds on the **Lemina Addressing Metamodel** underneath, and what it deliberately leaves out. The next three posts will then walk through the concrete mechanics of putting each stack behind a name: an object, an LLM or agent, and a person.

## 1. The definition

Here is the definition in one sentence:

> **Programming-by-name** is a composition layer for programs spanning the CPU, LLM, and brain stacks, in which participants compose work solely by sending one-way messages to meaningful names, while a name layer binds each name—statically or dynamically—to an underlying address for mediated delivery.

Take the refund case from Post 48. Handling a customer's late-fee dispute involves three participants: **Billing** (code that checks payment and refund records), **DisputeReviewer** (an AI agent that reads earlier conversations and recommends an action), and **FinanceManager** (a person who approves or caps the refund).

Three commitments define how they compose under programming-by-name:

- **Names are the only handle at the composition surface.** Whether a person, an LLM, or application code is coordinating the work, it refers only to **Billing**, **DisputeReviewer**, and **FinanceManager**—never to object references, HTTP endpoints, message-broker topics, or email headers.
- **One-way messages are the only shared act.** Once the message is accepted, the sender can carry on. The recipient owes no reply. Any reply arrives as a separate message, whether in microseconds from **Billing**, seconds from **DisputeReviewer**, or hours from **FinanceManager**. **Two asynchronous one-way messages can also simulate a synchronous call.**
- **All three stacks stand equal at the name.** Behind a name may sit deterministic software (CPU stack), an AI agent or LLM program (LLM stack), or a person or team (brain stack). The sender uses the same act for all three.

Suppose a refund object calls the **Billing** object by name to check whether the customer paid the late fee on invoice 4831. The first message carries the question and says where to send the reply. The caller waits. The second message brings back the answer, and the caller resumes.

**Programming-by-name defines a single composition act across all three stacks: send a one-way message to a meaningful name, and let the layers underneath resolve and deliver it.**

## 2. Where it sits: Composition only, above objects

An engineer's first reaction to this definition is predictable—and healthy: *Are you telling me to replace every method call and local object in my codebase with asynchronous string-addressed messages?*

No.

In Post 49, I grouped what a programming language gives us into **data**, **control**, and **composition**. I think they're essential in two different ways.

**Data and control are computational essentials.** To check whether the customer paid the late fee, we need the invoice and the payment records. We also need rules that determine which operations run and in what order.

**Composition is an engineering essential.** I could copy the code for that check into every program that needs it. Each copy would work. But the day we change how we handle partial payments, I'd have to find and update every copy. If all those programs ask **Billing**, I can change the rule in one place.

Programming-by-name extends that idea across all three stacks. A support agent can ask **Billing** what the customer paid, **DisputeReviewer** what we promised, and **FinanceManager** how much to refund. Inside **Billing**, the same objects still work with typed data, local transactions, and direct method calls.

**Names sit above objects.** In an ideal setup, a name corresponds to a coarser unit or module bigger than an individual object: a billing module or service built from dozens of ordinary objects, an AI agent together with its harness, memory, and tools, or a person reached through a digital presence. Inside a unit, objects work as they always have. Across units—especially where code, AI, and people meet—programming-by-name carries the composition.

This follows the same layering pattern Post 46 traced across earlier shifts in software engineering. Objects did not retire procedures, and networked services did not retire objects; each higher unit kept earlier techniques working underneath. Programming-by-name adds a composition boundary above objects so that code modules, AI agents, and people can be composed at the same level.

**Programming-by-name is a composition layer. It lets us build one program out of code, AI, and people while each stack keeps its own ways of representing data and controlling the work.**

## 3. Names, bindings, and Lemina addresses

Programming-by-name is an **application** of the **Lemina Addressing Metamodel** [1]. It adds meaningful names at the composition surface and connects them to Lemina's addressing layer through a **name-binding** layer in between.

Why keep names and addresses separate instead of collapsing them into one? Because they serve different purposes.

- **Names serve human and LLM mental models.** People organize work by roles and capabilities (*Billing*, *DisputeReviewer*, *FinanceManager*). LLMs choose collaborators by what names mean (Post 49). Neither a person nor an LLM wants to reason about host-qualified routes, service endpoints, or protocol-specific addresses while deciding who should do the next step.
- **Lemina addresses serve routing and delivery.** Underneath, Lemina specifies a minimal, substrate-neutral model: one-way messages—each consisting of a delivery-facing **envelope** and an optional, opaque **payload**—sent to addressed recipient positions (called **leminas**) via textual addresses through a mediated postal carrier (**LePost**) [1]. Lemina deliberately separates three things that ordinary code fuses: the textual **address**, the addressed **position**, and the concrete **backing entity** registered at that position. Its core postal line begins when the carrier accepts a message and ends at handoff to the registered backing entity [1].

Joined by bindings in the middle, the architecture has three clear layers:

| Layer | Works with | Serves | Refund example |
|---|---|---|---|
| **Programming-by-name** | Meaningful names and one-way messages | People, LLMs, and cross-stack composition | Send a request to **FinanceManager** |
| **Name binding** | Static or dynamic map from name to address | System builders and operators | **FinanceManager** → Carol's Lemina address (or David's) |
| **Lemina addressing** | Textual addresses, mediated carrying, registration, handoff | Runtimes, networks, and backing entities | Carrier routes and hands off to the registered backing entity |

Keeping a destination's name separate from its binding is an established principle in networked systems. In 1982, Jerome Saltzer described how a network service could keep its name even when it moved to another machine [2]. Programming-by-name extends that idea across all three stacks. A name can be bound to a Lemina address **statically** or **dynamically**.

- **Static binding** wires a stable module at configuration or startup time: **Billing** points to the billing service's Lemina address.
- **Dynamic binding** changes what backs a name without rewriting the callers: **DisputeReviewer** can start bound to a rule-based code module and later be rebound to an AI review agent; **FinanceManager** can be rebound from Carol's address to David's while Carol is out on vacation.

In both cases, the person, LLM, or module composing work with programming-by-name uses **only names**. Changing the binding changes who—or what stack—does the work behind that name.

**Lemina handles addressing and mediated delivery; programming-by-name sits above it as a name layer built for human and LLM mental models, linked by static or dynamic bindings.**

## 4. What the definition deliberately leaves out

A composition mechanism stays general only if it refuses to swallow everything around it. Programming-by-name inherits that narrowness directly from Lemina, which itself rests on Saltzer, Reed, and Clark's end-to-end argument: functions such as reliability and security can be implemented completely and correctly only with the help of the endpoints, rather than by the communication substrate alone [1][3].

Three boundaries keep the definition honest:

- **Reaching is unified; internal behavior and trust are not.** A name tells a sender where to post a message, not how the recipient computes its answer or how far to trust it. Code behind **Billing** still runs on specification; an agent behind **DisputeReviewer** still runs on model judgment; a person behind **FinanceManager** still brings human judgment and accountability.
- **Peer concerns live outside the mechanism.** Security, encryption, retries, ordering, persistence, audit logs, AI evaluation, and organizational authority are essential in real enterprise systems—but they are higher-level or peer concerns composed *around* programming-by-name, not built into the name layer itself. Keeping the mechanism narrow lets each enterprise compose its own policies without forcing every stack into one heavyweight framework.
- **The trade-offs are real.** Moving composition to a name layer can give up compile-time checking across that seam: a misspelled name or mismatched payload is caught by validation, tests, or runtime handling rather than by a compiler. One-way delivery means callers must handle delays, timeouts, and non-replies explicitly. And because LLMs choose names by meaning rather than binding alone (Post 49), a vague or misleading name becomes a functional bug, not just bad style.

**Programming-by-name standardizes only the composition mechanism—reaching participants by name and delivering one-way messages. Trust, evaluation, security, persistence, and authority belong to peer layers around it.**

## 5. What comes next: Putting each stack behind a name

Defining programming-by-name settles what the sender sees: a uniform name and a one-way message. What sits *behind* that name is different for every stack, because the three processors do not live in the world the same way.

- **Assigning a name to an object (CPU stack):** Objects are native to computing, yet passive—they sit inert in memory until invoked. Putting an object module behind a name requires activation machinery to receive messages, invoke methods, and post any reply on its behalf.
- **Assigning a name to an LLM, agent, or harness (LLM stack):** Models are native to computing too, yet bare weights cannot listen, hold state, or act on their own. Putting AI behind a name means deciding what actually owns the position—a single call, an LLM program, or an agent harness.
- **Assigning a name to a person (brain stack):** Unlike code and AI, a human being cannot participate directly in computing and networking. Putting a person behind a name requires a digital **avatar**—a persistent representative that lives in the computing environment on the person's behalf.
- **Beyond that:** Once all three stacks can stand behind names, we will examine how they work together across concrete enterprise setups.

**The name layer is uniform so people, LLMs, and code can compose work in the same terms. Next, we go behind the door of each stack—one post at a time.**

---

## References

[1] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, one-way mediated postal operation through LePost, separation of address, lemina position, and backing entity, and narrowness with respect to peer models.

[2] Jerome H. Saltzer, *On the Naming and Binding of Network Destinations*, RFC 1498, August 1993 (originally published 1982). <https://www.rfc-editor.org/rfc/rfc1498.html>. Distinguishes destination names from bindings so bindings can change while names remain stable.

[3] J. H. Saltzer, D. P. Reed, and D. D. Clark, "End-to-End Arguments in System Design," *ACM Transactions on Computer Systems* 2(4): 277–288, November 1984. <https://doi.org/10.1145/357401.357402>. Argues that functions such as reliability and security belong at the endpoints rather than in the communication substrate.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 49: *Why Code and AI Can Be Unified by Name* <https://lnkd.in/p/gZ229GUw>
- Post 48: *Would an LLM Work Better If Its Tools Were Colleagues?* <https://lnkd.in/p/gtbtP6c7>
- Post 47: *Three Prerequisites Before Objects, Agents, and People Can Work Together* <https://lnkd.in/p/gbJCzccY>
- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 45: *Why Brain Is in the Newsletter Title* <https://lnkd.in/p/gDXrzEGj>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
