# 45. Why Brain Is in the Newsletter Title

*Originally published on LinkedIn: <https://lnkd.in/p/gDXrzEGj>*

In Post 44, a program flags a change to a fee and asks a person to review it. What can that person decide, and where does their authority come from? That's where I want to start with the third processor in the title.

I called this newsletter *3 Processors: CPU, LLM, Brain*. The subtitle describes a common ground where code, AI, and people have a shared way to reach one another, and each handles requests in its own way. I haven't examined the stack built around the brain the way I've examined the CPU and LLM stacks.

This post covers why the third processor belongs in the title, the vision of putting all three on common ground, the minimal theory behind it, and an informal forecast of where that direction leads. It sets the frame; the posts that follow examine the brain stack itself, starting with the authority question above.

## 1. Why three stacks, when I've mostly examined two

Putting *Brain* next to *CPU* and *LLM* can look odd at first glance. Two are engineered artifacts; the third is biological.

The link is the constraint I wrote about in Post 22. A CPU works through a small set of registers. An LLM works through a bounded context window. A human mind works through a few items of working memory at once [1]. None of the three enters real work raw. Around each bounded processor, we build a stack that organizes work larger than one step or one mind can hold: programs and services around the CPU; agents and workflows around the LLM; and roles, records, teams, and institutions around human thought [2].

I've spent the recent stretch of this series on the CPU and LLM stacks because the LLM stack is the young one. It needed basic vocabulary (calls, harnesses, workflows, LLM programs, and design patterns) just to describe how code and models compose. From here, both stacks head into deep water, so I'm pausing my writing on them while I do more research. The brain, meanwhile, has been in the title from the start but has never been examined as a stack.

**No real system hands work to bare silicon, bare model weights, or an unassisted mind. Each processor participates through a stack built around its limits, and the oldest of those three stacks deserves its own turn.**

## 2. Putting three stacks on common ground

Why talk about all three stacks together instead of studying each in its own lane? Because real work already crosses all three, and it helps to see them on the common ground in the newsletter's subtitle.

In Post 24, Alice asks her Planner agent to arrange dinner. The Planner asks Charlie and Bob whether they can come and asks the restaurant's FrontDesk service to book a table. Charlie checks his plans. The FrontDesk checks the booking records. The Planner works out what "around 7" can mean given everyone's schedules.

Notice the level where they meet. Instructions, LLM calls, and single acts of thought are operations inside their stacks. What enters the shared interaction are the named units those stacks package: an object or service from the CPU stack, an agent from the LLM stack, and a person or group from the brain stack.

Charlie can commit his own time on his own authority. Suppose the restaurant puts a host behind the same booking address. The Planner can send the same request, and the host can confirm a table on the restaurant's behalf, with authority that comes from the role the restaurant has given the host. The address tells the Planner where to ask, not what the one who answers may decide.

What interests me is the sender's side of that interaction. In each step of the dinner booking, the sender identifies who or what can help, reaches it by name, and sends a request it can handle. **Who or what do I need, what name reaches it, and what can I ask of it?** An object, an agent, and a person each bring a different kind of work, at a different speed, under different rules. Putting them on common ground doesn't mean making them act alike. It means giving them a shared way to reach each other while each keeps its own nature.

**The vision is a common ground where code, AI, and people can be reached in the same terms, without forcing any of the three stacks to give up what makes it useful.**

## 3. The theory behind it

That idea is what drove Lemina. The *Lemina Addressing Metamodel* takes up how to build it [3].

The model stays deliberately minimal. A textual address identifies a position where a message can be delivered. A carrier resolves the address and hands off the message to whatever backing entity is registered at that position: an object, an agent, or a human or organizational participant. From the sender's side, there is one operation to learn: post a message to an address.

What happens behind that position is left to the participant's own stack. Uniform addressing unifies *reaching*, not internal behavior or trust. An object behind an address still runs on specification. An agent still runs on model judgment. A person or organization still carries human judgment and accountability.

**Lemina reduces cross-stack interaction to one postal primitive (send a message to a named position) and lets each stack keep its own mechanics behind the door.**

## 4. Looking ahead: common ground, not separate silos

If the first three sections are the frame, this last section is an informal forecast: my read on why this direction matters, given what exists today.

Across industry and research, the three stacks still mostly meet one system at a time. Actor systems connect code to code. Agent protocols such as the Model Context Protocol (MCP) and Agent2Agent (A2A) connect AI applications to tools and data [4] and agents to agents [5], while people take part through the application in front of them rather than at addresses of their own. Email comes closest: it has linked people and programs across domains for fifty years, yet you wouldn't use it to reach an object inside a program. Elsewhere, the three meet inside single platforms. On GitHub, an issue can be assigned to Copilot [6], a pull request can require status checks and code-owner review [7], and, where administrators allow it, a Copilot approval can count toward merge requirements [8]. Each platform joins the three stacks with its own glue, and the boundary between them is already moving.

That landscape is what makes starting from a minimal addressing metamodel an unusual bet. Rather than inventing another agent protocol, enterprise workflow engine, or platform workspace, Lemina asks a smaller question: can the same addressing core reach a plain object inside a program (as in Post 26), an AI agent, and a person or organization?

My prediction is that we'll need that common ground. As Post 2 argued, agents can help decide what a running system does next. That lets software take on more work that depends on people supplying information, making choices, or committing to a plan. So I expect people to take part more often while the work is underway, yet today they mostly do so through the application in front of them.

Traditional software is unmatched in speed and scale, and at enforcing rules once they're stated. AI systems can absorb ambiguity and bridge gaps that rigid code can't. Human societies (people, roles, teams, and organizations) remain where commitments, trade-offs, and accountability live. Today those three worlds meet awkwardly at platform walls and ad hoc handoffs. A common way to reach each other lets them work in the same system without collapsing into one another.

That brings me back to the third processor in the title. We have decades of practice organizing work around the CPU, and the first outline of how the LLM stack organizes its calls. Next, I want to look at the stack built around the brain: what its units are, whom the system reaches when it asks a person, a team, or an organization to decide, and where their authority comes from.

**The three stacks already meet, but only inside one platform or protocol boundary at a time. As agents take on more work that depends on people's decisions and commitments, I expect people to join that work more often while it's underway, and to need a way to be reached beyond the application in front of them.**

---

## References

[1] Nelson Cowan, "The Magical Number 4 in Short-Term Memory: A Reconsideration of Mental Storage Capacity," *Behavioral and Brain Sciences* 24(1), 2001. <https://doi.org/10.1017/S0140525X01003922>. Proposes roughly three to five chunks as the capacity of the focus of attention.

[2] Jay R. Galbraith, "Organization Design: An Information Processing View," *Interfaces* 4(3), 1974. <https://doi.org/10.1287/inte.4.3.28>. Connects individual cognitive limits to organizational structure as a response to information-processing demands under uncertainty.

[3] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, mediated one-way delivery, and handoff to a registered backing entity.

[4] Model Context Protocol, *Specification*, version 2026-07-28, accessed December 2026. <https://modelcontextprotocol.io/specification/2026-07-28>. Describes MCP as connecting LLM applications to external data sources and tools. Its *Elicitation* section lets a server request information from users through the client, which keeps control of the interaction: <https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation>. Open protocol specification.

[5] A2A Protocol, *Agent2Agent (A2A) Protocol Specification*, version 1.0.0, accessed December 2026. <https://a2a-protocol.org/v1.0.0/specification/>. Describes communication and interoperability between independent AI agent systems, with a client application or agent sending requests on behalf of a user. Open protocol specification.

[6] GitHub, *Using Copilot in the cloud on GitHub*, GitHub Docs, accessed November 2026. <https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github#assigning-an-issue-to-copilot>. Describes assigning an issue to Copilot and receiving a pull request for review.

[7] GitHub, *Managing and standardizing pull requests*, GitHub Docs, accessed November 2026. <https://docs.github.com/en/pull-requests/reference/managing-and-standardizing-pull-requests>. Describes required status checks and routing reviews to code owners.

[8] GitHub, *Configuring code review by GitHub Copilot*, GitHub Docs, accessed November 2026. <https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review>. Describes repository settings for counting Copilot approvals toward merge requirements, including optional file-path limits. Per the GitHub Changelog, Copilot approvals were announced on September 1, 2026 (<https://github.blog/changelog/2026-09-01-copilot-code-review-can-now-approve-pull-requests/>), and became generally available on October 28, 2026 (<https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/>).

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/notes-on-agentic-ai>

- Post 44: *Design Patterns for LLM Programming* <https://lnkd.in/p/gyi67iG8>
- Post 26: *Lemina Is an Architectural Fix for Java's Concurrency* <https://lnkd.in/p/gSxvSmfa>
- Post 24: *In the Future, Objects, Agents, and People Will Live in the Same Program* <https://lnkd.in/p/gfgHcrgm>
- Post 22: *LLMs, CPUs, and Brains All Have a Context Window. LLMs Are the Third Time We Face It.* <https://lnkd.in/p/gRTeyzey>
- Post 2: *Agents Break Open Software's Stable Relationship* <https://lnkd.in/p/gVtniMsP>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
