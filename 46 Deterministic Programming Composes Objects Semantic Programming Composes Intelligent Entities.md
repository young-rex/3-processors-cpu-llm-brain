# 46. Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.

*Originally published on LinkedIn: <https://lnkd.in/p/gxju-Ni3>*

Mainstream programming has been deterministic: someone specifies the procedure ahead of time, and the machine carries it out. Its latest unit of composition is the object, whether in memory or across a network as a service. AI opens a second kind, **semantic programming**, where a running program interprets meaning in context and decides what to do next. I propose **intelligent entities** as its units: objects, agents, and people, composed in one program. Like every paradigm shift before it, semantic programming widens where programming can be applied and who can program.

Big claims about programming deserve a clear standard of judgment. Earlier shifts supply one: each gave programmers a higher-level unit, kept earlier techniques working underneath, and widened where programming applied and who could program. Section 1 draws that test from history, and Section 4 holds my proposal to it.

## 1. What earlier shifts in programming gave us

Three shifts in mainstream software development show how new programming abstractions earn their keep.

- **High-level languages.** When you write **total = price * quantity**, you describe the calculation in the terms of the problem, and a compiler takes care of the machine instructions. Fortran, which IBM shipped in 1957, made that division of work practical: engineers and scientists could write calculations in familiar algebraic notation instead of arranging machine instructions by hand. The instructions still ran underneath.
- **Object-oriented programming.** In the 1960s, Kristen Nygaard and Ole-Johan Dahl needed to model systems made of interacting parts whose state and behavior changed over time. Simula grew out of that simulation work, and Simula 67 carried classes and objects into general-purpose programming. Its designers had noticed that a collection of variables and procedures could work as a natural unit of programming. An object gave such a unit its own identity, state, and behavior, while procedures and data structures kept working inside. In the 1970s, Alan Kay and Adele Goldberg's group at Xerox PARC built Smalltalk around objects and reported children and other non-specialists writing programs with it.
- **Distributed computing.** Client–server systems and the World Wide Web (invented at CERN in 1989) brought networked software into everyday engineering in the 1990s, and the cloud carried it further. Programmers could compose services across machines, and simple web APIs let developers outside the company that ran a service combine it with others in "mashups." Inside, a service was still built from objects and procedures; outside, it kept the shape of an object, with state and behavior behind one boundary, now at network scale. What changed was how it was reached: crossing a network made latency and partial failure explicit design concerns.

Look at the pattern. Each shift gave programmers a higher-level unit to work with directly: a mathematical statement, then a stateful object, then a service, which is an object at network scale. Earlier techniques kept doing the work underneath: machine instructions under the statement, procedures and data structures inside the object, objects inside the service. And each shift widened where programming applied and who could program. Paradigms branch and coexist, too: objects never retired procedures, and services never retired objects. One more thing the three share: all of them stayed deterministic. Someone still specified the procedure ahead of time; each shift raised the unit used to compose it.

By *paradigm*, I mean a way of thinking about and structuring programs. This history gives us a plain test for any proposed paradigm. What higher-level unit lets programmers compose the work directly? How do existing techniques keep working underneath? Does it widen where programming applies and who can program?

To apply that test today, we first need to ask: what did AI actually change about the work a program can do?

**Each major shift in programming gave developers a higher-level unit to compose directly, kept earlier techniques working underneath, and widened where programming applied and who could program, all within deterministic programming. That pattern gives us a fair standard for judging what comes next.**

## 2. What AI changed: semantic programming

My premise is that **AI, most visibly through LLMs, opens the door to semantic programming**, either as the main way a task is carried out or in combination with deterministic programming. By semantic programming, I mean that a running program can interpret meaning in context and use that interpretation to decide what to do next. A workflow can be specified in advance and still leave a decision to interpretation at runtime.

LLMs make it practical to use that kind of interpretation across a wide range of tasks. Take a ticket that says, "Search has been slow for customers in Europe since this morning's release." We already know how to write code that retrieves deployment records, reads metrics, and rolls back a release. A semantic step can read the ticket alongside the deployment records, work out which release the reporter meant, and choose which latency metrics to check first. Bringing that interpretation into the running program changes software practice in three ways.

- **New applications and markets.** A semantic step lets software take on more work whose goal is clear and whose inputs vary widely, such as reading open-ended requests, extracting facts from prose, and drafting replies that fit the context. In one field study, an AI assistant that suggested replies to customer-support agents raised issues resolved per hour by 15 percent on average [1]. That kind of work creates room for new applications and markets.
- **New engineering problems.** A bare language model performs one bounded inference over a limited context window (a constraint Post 22 compared across CPUs, LLMs, and brains). An agent uses a stack of tools, memory, and a loop to carry the work across calls. Both a single semantic step and an agent need ways to evaluate model judgment. In the slow-search example, deterministic code can verify that the chosen deployment exists and enforce rollback permissions. An evaluation can check whether the ticket and deployment history support the model's choice.
- **New ways for people to participate.** Because a model can turn system state into ordinary language, and a person's reply back into input that code can validate, people can take part while the work is underway. Suppose the on-call engineer reads an agent's summary of the slow-search ticket and replies, "Check whether it's just logged-in users. Ask me again before rolling anything back." The first sentence adds a diagnostic step. The second requires the agent to come back to the engineer for a decision before any rollback. People already take part in software through forms and ticket queues. The opportunity is to reach them directly across a wider range of running work.

Notice where all three consequences point. Interpretation moves into the middle of the work, judgment that needs its own evaluation sits beside rules that code enforces, and people step in while the program runs. Yet each kind of participant is usually reached in its own way: code through a call or an API, an agent through its framework or endpoint, a person through a screen, a task queue, or a chat. **How do we compose a running program when the next piece of work might belong to code, an agent, or a person?**

**Semantic programming lets a running program interpret meaning in context and decide what to do next, bringing new applications and markets, new engineering problems, and new ways for people to participate. Together, these raise a composition question across code, agents, and people.**

## 3. My proposal: intelligent entities as the units of semantic programming

Here is my proposal for answering that question. First, though, the word "programming" has two layers of meaning. At the familiar layer, it means writing code in a particular language and paradigm, as in Section 1. At the general layer, it is an intelligent activity: arranging intelligent work so that something gets done, with code as one way to do it. My proposal works at the general layer, and that is where semantic programming widens who can program: a person or an agent that composes work by sending messages to named entities is programming too. The proposal, in one line:

> A program can be composed of intelligent entities that work together by sending one another messages by name.

Both halves of that statement carry equal weight.

First, **the intelligent entity is the unit of composition, and it has no required form.** Anything that produces some kind of intelligence counts: an object, a service, an agent, a workflow, a person, a team, or a company that mixes all of these behind one name. What differs is the kind of intelligence it produces, and the three kinds line up with the three processors in this newsletter's title:

- **Deterministic intelligence** comes from code. An **object**, whether a local instance in memory or a networked service, executes rules someone has already worked out and expressed in code.
- **Artificial intelligence** comes from models. An **agent**, such as an LLM with its surrounding software (its loop, context, memory, and tools), receives requests, interprets meaning in context, and acts.
- **Natural intelligence** comes from people. A **person**, acting alone or inside an organization, brings judgment under ambiguity.

Calling all of them "intelligent entities" does not erase the differences among specification, model judgment, and human judgment. It names what they share as units of composition: each can receive a request, apply its own kind of intelligence behind its boundary, and contribute to the work of the program.

Second, **names and one-way messages are the glue that joins these entities.** The glue asks only two things of an entity: (1) it is identified by a name, and (2) it takes part by sending and receiving one-way, asynchronous messages; any reply is a message of its own. Anything that meets those two can join, whatever its form. In most systems today, interaction is asymmetric: code calls objects and model APIs, while people stand outside the program interacting through screens. With this glue, any intelligent entity can reach any other by name. An object can invoke an agent when a record falls outside hard-coded rules. An agent can invoke a person when a decision requires human judgment. A person can invoke an object or an agent to kick off work or redirect a task in flight. *Invoke* here has its everyday sense of calling on someone, not a blocking function call: the sender posts a message to a name and moves on, and the recipient uses its own stack to act.

This builds on naming that software engineers already rely on every day. We reach an object through an in-memory reference or a service URL, an agent through its software interface, and a person through an inbox, a chat handle, or a phone number. Postal addressing is older than all of them: an envelope reaches a household or a company without the sender knowing who will open it. Networking has long kept a destination's name separate from its binding, the means of reaching it, so the binding can change while the name stays the same [2]. In my proposal, which I've worked out at the addressing layer in the *Lemina Addressing Metamodel* and its proof-of-concept suite [3], a name inside the program is bound to the means of reaching the entity behind it, whatever its form.

Post 24 sketched what a dinner booking looks like in such a world. Before going into mechanics, though, does this proposal pass the test from Section 1?

**The proposal has two equal parts: intelligent entities, which have no required form and are defined by the intelligence they produce, whether deterministic, artificial, or natural; and the glue that joins them, a name for each entity and one-way, asynchronous messages between them.**

## 4. Putting the proposal to the historical test

Object-oriented programming is the closest comparison: the object gave state and behavior one identity and kept procedures working inside. Make the parallel move across all three kinds of intelligence, and **the software object becomes the simplest intelligent entity.** Nothing about it breaks or goes to waste, and it stays exactly the participant you want whenever a rule, calculation, or state transition must run the same way every time.

Here are the main messages when the slow-search ticket from Section 2 runs as a program of intelligent entities. Each row is the same act, a one-way message sent to a name, whoever sends it and whoever receives it:

```
Tickets        → IncidentAgent   object → agent   Search slow in Europe since today's release
IncidentAgent  → ReleaseService  agent  → object  Today's deployments
ReleaseService → IncidentAgent   object → agent   4181 and 4182
IncidentAgent  → Metrics         agent  → object  Search latency by region, per deploy
Metrics        → IncidentAgent   object → agent   Europe latency 2.5x after 4182; others flat
IncidentAgent  → OnCall          agent  → person  Europe slowed after 4182. Roll back?
OnCall         → IncidentAgent   person → agent   Check whether it's just logged-in users
IncidentAgent  → Metrics         agent  → object  Europe after 4182: logged-in vs. anonymous
Metrics        → IncidentAgent   object → agent   Logged-in slow; anonymous normal
IncidentAgent  → OnCall          agent  → person  Only logged-in users. Roll back 4182?
OnCall         → ReleaseService  person → object  Roll back deploy 4182
ReleaseService → OnCall          object → person  4182 rolled back
```

Before AI, the reading and routing would have happened around the program: an engineer reads the ticket, digs through dashboards, and runs the rollback by hand. Here every handoff is a step of one running program, and each starts from whichever entity holds the work at that moment. An object starts the work, the agent drives it, the person redirects it and orders the rollback, and another object carries the rollback out.

Now put the proposal to the three questions:

1. **What higher-level unit lets programmers compose the work directly?** The intelligent entity: anything you can name and send messages to, whatever kind of intelligence it produces.
2. **How do existing techniques keep working underneath?** Everything that works today keeps working. **Tickets**, **ReleaseService**, and **Metrics** are ordinary software built from objects and services. The agent still needs its own stack of tools, memory, and a loop. The engineer still thinks the way people do.
3. **Does it widen where programming applies and who can program?** Where: interpretation and human judgment become steps inside a running program rather than work done around it. Who: anyone, or anything, that composes work by sending messages to named entities can program at the general layer. The on-call engineer's reply from Section 2 does exactly that.

Distribution made latency and partial failure explicit design concerns, and this proposal adds two more. A reply may arrive in microseconds or minutes, or never, so no sender can count on a prompt answer. And an agent's judgment has to be evaluated, not just checked for format.

On that reading, the proposal passes the way objects did: it carries the older unit forward unchanged and widens what a unit can be. **AI expands the work we can program. Intelligent entities, joined by names and one-way messages, are my proposal for how to compose that work.**

**Judged by the same test as earlier shifts, intelligent entities keep objects, procedures, and services intact for deterministic work, while widening both what a program can be composed of and who can program.**

---

## References

[1] Erik Brynjolfsson, Danielle Li, and Lindsey R. Raymond, "Generative AI at Work," *The Quarterly Journal of Economics* 140(2): 889–942, 2025. <https://academic.oup.com/qje/article/140/2/889/7990658>. Field study of more than 5,000 customer-support workers finding roughly 15 percent higher issue resolution per hour on average with AI assistance, and larger gains for newer workers.

[2] Jerome H. Saltzer, *On the Naming and Binding of Network Destinations*, RFC 1498, August 1993 (originally published 1982). <https://www.rfc-editor.org/rfc/rfc1498.html>. Distinguishes names for services, nodes, network attachment points, and paths, and describes the changeable bindings between them.

[3] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, mediated one-way delivery, and handoff to a registered backing entity.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/notes-on-agentic-ai>

- Post 45: *Why Brain Is in the Newsletter Title* <https://lnkd.in/p/gDXrzEGj>
- Post 24: *In the Future, Objects, Agents, and People Will Live in the Same Program* <https://lnkd.in/p/gfgHcrgm>
- Post 22: *LLMs, CPUs, and Brains All Have a Context Window. LLMs Are the Third Time We Face It.* <https://lnkd.in/p/gRTeyzey>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
