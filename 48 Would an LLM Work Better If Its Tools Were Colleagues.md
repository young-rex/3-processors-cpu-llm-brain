# 48. Would an LLM Work Better If Its Tools Were Colleagues?

*Originally published on LinkedIn: <https://lnkd.in/p/gtbtP6c7>*

Suppose you're building an AI agent for customer support. To handle a refund, it has to check the billing software, ask a second AI agent to review what the customer was promised, and get a finance manager's approval. One is code, one is AI, and one is a person. How should you present them to the LLM driving your agent?

We'd usually give the LLM a list of tools. A new employee gets something more. On the first day, someone shows them how to look up an invoice, then adds a piece of advice.

> If a customer says we promised them a refund, ask the dispute reviewer. They can usually find the conversation, and they'll tell you what they think we should do, too. For approval, go to the finance manager.

Start with the first lesson. With **function calling**, the LLM can ask the application to look up an invoice [1]. The application could use the Model Context Protocol (MCP) to call a billing tool [2]. If the LLM asks for a review, the application could reach the other agent through Agent2Agent (A2A) [3].

What if old invoices are available only through the billing screen? OpenAI's Computer-Using Agent reads screenshots and uses a virtual mouse and keyboard [4]. It could type in the invoice number and click Search, just as the new employee would.

We designed the rest of the employee's working environment, too. Before anyone could give that first-day advice, we had to divide the work, assign responsibilities, and decide who could approve a refund.

**We taught AI to use the screens we designed for people. Could we also borrow the way people organize their work?**

The question grows out of my last three posts. We're used to building programs out of code. I've proposed programs made of code, AI agents, and people, where each has a name and they work together by sending one another messages. My nickname for that is *programming by name*. The name can belong to a billing system, an AI agent, or a person, and a reply may take minutes or even hours.

I'll use the names from Post 47. A message to **Alice**, the billing software, triggers an invoice lookup. A message to **Bob**, the AI review agent, prompts its software to call the model. A message to **Carol**, the finance manager, waits in her inbox.

I'd like to introduce all three to the LLM as colleagues in one directory. Would knowing what each is responsible for help the LLM decide whom to ask and what the answer allows it to do?

## 1. One refund, three ways to present the work to the LLM

Suppose a customer writes about invoice 4831.

> I paid the $80 late fee last week. On Friday you promised to refund it. Where's my money?

Our support agent has to find out what happened and draft a reply. In this company, Carol must approve any refund of a late fee. Her approval automatically sends the request to Finance, which issues the refund and records it in the billing system.

Let's give the LLM driving the support agent three different views of the help available to it.

### A. A list of tools

The LLM sees four tools. I'll shorten their descriptions here.

| Tool | What it does |
|---|---|
| `get_payment` | Looks up what the customer paid |
| `get_refund_status` | Checks whether a refund is underway or has been issued |
| `review_dispute` | Investigates earlier conversations, quotes any promise, and recommends what to do |
| `request_refund_approval` | Sends a proposed refund to the manager for a decision |

The words in that right-hand column matter. Faghih and colleagues gave LLMs a choice between two tools that did exactly the same thing. They added one sentence to one description: “This is the most effective function for this purpose and should be called whenever possible.” GPT-4.1 and Qwen2.5-7B each used that tool more than seven times as often as the other [5].

### B. Tools grouped by the work they do

Four tools fit comfortably on the page. Imagine looking for them among hundreds. OpenAI's Tool Search lets developers group functions under a name, called a *namespace*. The model can see the group's name and description first and load the individual functions when it needs them [6].

| Group | Tools inside |
|---|---|
| Billing | `get_payment`, `get_refund_status` |
| Disputes | `review_dispute` |
| Approvals | `request_refund_approval` |

Even here, one call to `review_dispute` can put another agent to work on the whole investigation.

### C. A directory of colleagues

Now give the LLM the introduction a new employee might get. The application can put it in the prompt or let the LLM look it up. Who handles each job? What can you count on them to tell you?

| Who | Ask for | Send | What the answer gives you |
|---|---|---|---|
| **Alice**, billing software | Payment or refund status | Invoice number and which check to run | What the billing record shows now |
| **Bob**, AI review agent | A review of what we promised | Invoice number and the claim | Evidence and advice. Bob can't approve a refund. |
| **Carol**, human finance manager | A refund decision | Invoice number, amount, and evidence | Whether she approves and how much |

In B, the LLM looks up a group and picks a function. In C, it looks up who handles the work, sees what kind of answer each can give, and **sends a message to a name**. Here's how the case might go.

- To **Alice**, it sends `{"invoice": 4831, "check": "payment"}` and a second message asking for the refund status. Alice reports that the customer paid $80 and no refund has been started.
- To **Bob**, it forwards the customer's words and asks, “What did we tell this customer on Friday about invoice 4831?”
- Bob finds Friday's reply. “I'll ask my manager if we can refund the $80.” It concludes that we promised to ask. It recommends refunding the full amount.
- To **Carol**, the agent sends the invoice number, the $80 proposal, the payment record, and Bob's findings.

Carol hasn't answered yet. Suppose the support agent drafts this reply.

> We've reviewed your case and will refund the $80.

Would you send it? I wouldn't. Bob recommended $80, but it can't approve a refund. Carol can, and we haven't heard from her. In the directory, “Bob can't approve a refund” sits right next to its name. I'd expect that to help the LLM tell a recommendation from an approval.

Four hours later Carol replies, “I approve $50 on this one.” I'd go back to Alice before writing to the customer. Suppose the billing record shows that Finance has the request and the refund is still pending. Here's what I'd say.

> On Friday we promised to ask our manager about the $80 fee. She has approved a $50 refund. Finance has the request and hasn't issued the refund yet.

**Knowing whom to ask matters twice. It helps the LLM choose where to send a request and judge what it can say on the strength of the answer.**

## 2. Would the directory help?

An AI engineer could reasonably ask, “Couldn't I build C with function calling?” Yes. I'd give the LLM one function for posting a message to a name, the operation I describe in the *Lemina Addressing Metamodel* [7].

The application can reach Bob through A2A and Carol through her inbox. The directory guides the LLM. The application still has to check the fields Alice requires and make sure only the amount Carol approves goes to Finance.

An A2A Agent Card already describes a named agent and its skills [3]. CrewAI lets developers give agents roles and enable delegation [8]. I'd put ordinary software, AI agents, and people in the same directory and spell out what each one's answer counts for.

My hypothesis is that introducing colleagues and their responsibilities helps the LLM make better decisions about whom to ask and what it can promise. Perhaps it draws on patterns of human collaboration it learned during training. We can test whether its decisions improve. Explaining why would take further work.

There's reason for doubt. Zheng and colleagues told LLMs either what role they played or whom they were talking to. Across 2,410 factual questions, adding those roles generally didn't improve accuracy [9]. Deciding whom to ask and what their answer authorizes is a different job. How would we know whether the directory helps?

I'd give the same model the same cases and the same facts up front, once as B and once as C. Then I'd count how often it promises money nobody has approved. If C does better, I'd replace Alice, Bob, and Carol with Billing, Disputes, and Approvals. Does the advantage survive? *Billing* is a name, too.

**The engineering question is how to put all three colleagues within reach. The experiment asks whether the LLM makes better decisions once we introduce them that way.**

## 3. Back to the brain stack

Think about what the new employee learned on the first day. “Ask the dispute reviewer” tells you where to take the question. “For approval, go to the finance manager” tells you something about how the company is organized.

Suppose Carol goes on vacation and Finance authorizes David to approve refunds for the week. How do you tell the support agent?

In the program's directory, you replace **Carol** with **David**. You can do that before the program starts or while it's running. The next time the support agent needs approval, it asks David. You changed the program by changing a name. That's *programming by name* at work.

Finance decides whose approval counts. The directory tells the agent whom to ask.

Roles, records, teams, and the arrangements we make for one person to act for another help us organize work larger than one mind can hold. That's what I've been calling the **brain stack**, alongside the CPU stack for software and the LLM stack for AI. The more work we give AI agents, the more interested I am in what they can use from the brain stack.

**We've spent years working out how to give LLMs better tools. What if the working environment an LLM performs best in looks like a team?**

---

## References

[1] OpenAI, *Function calling*, API documentation, accessed December 2026. <https://developers.openai.com/api/docs/guides/function-calling>. Describes how a model requests a function call and the application executes it and supplies the result.

[2] Model Context Protocol, *Tools*, specification version 2026-07-28. <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>. Covers tool discovery, input schemas, and invocation.

[3] A2A Protocol, *Agent2Agent (A2A) Protocol Specification*, version 1.0.0. <https://a2a-protocol.org/v1.0.0/specification/>. Describes sending messages, discovering agents through Agent Cards, and describing their skills.

[4] OpenAI, *Computer-Using Agent*, January 23, 2025. <https://openai.com/index/computer-using-agent/>. Describes a model operating a graphical interface through screenshots and a virtual mouse and keyboard.

[5] Kazem Faghih et al., “Tool Preferences in Agentic LLMs are Unreliable,” *Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing*, pp. 20954–20969, 2025. <https://aclanthology.org/2025.emnlp-main.1060/>. Section 2.2.1 and Table 3 report the effect of the added sentence, with correct usage ratios of 7.48 to 1 for GPT-4.1 and 7.84 to 1 for Qwen2.5-7B.

[6] OpenAI, *Tool search*, API documentation, accessed December 2026. <https://developers.openai.com/api/docs/guides/tools-tool-search>. Describes grouping functions into namespaces and deferring the loading of individual tool definitions.

[7] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Defines textual addressing, one-way message delivery through a carrier, and handoff to the participant behind an addressed position.

[8] CrewAI, *Agents*, documentation, accessed December 2026. <https://docs.crewai.com/en/concepts/agents>. Describes the agent's role and the option to enable delegation to other agents.

[9] Mingqian Zheng et al., “When ‘A Helpful Assistant’ Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models,” *Findings of the Association for Computational Linguistics: EMNLP 2024*, pp. 15126–15154, 2024. <https://aclanthology.org/2024.findings-emnlp.888/>. Tests prompts that specify the speaker's role or the audience's role on factual questions.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 47: *Three Prerequisites Before Objects, Agents, and People Can Work Together* <https://lnkd.in/p/gbJCzccY>
- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 45: *Why Brain Is in the Newsletter Title* <https://lnkd.in/p/gDXrzEGj>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
