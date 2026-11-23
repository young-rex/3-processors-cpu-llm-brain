# 43. The Application, the Workflow, and the Harness

*Originally published on LinkedIn: <https://lnkd.in/p/gJ2pH3Qi>*

In a design review, "we're changing the harness" can mean a new way to run tools or a new review rule. Harness, workflow, and application overlap in how vendors and teams use them, and the overlap makes it hard to say what a change touches. The customer notices from Posts 41 and 42 show where each one starts and stops, and what each one can call.

## 1. What each part can call

Code in each part can call any part below it directly, all the way down to the model:

- Harness code calls the model.
- Workflow code can call a harness to run an agent, or call the model.
- Application code can call a workflow, call a harness to run an agent, or call the model.

A business needs four hundred notices shortened to at most 120 words, with certain sentences kept word for word. Post 41's version of the feature calls the model directly. Post 42's gives each notice to an agent on Anthropic's Managed Agents, which "provides the harness and infrastructure for running Claude as an autonomous agent" [1]. The example is illustrative.

| Caller | Calls a workflow | Calls a harness to run an agent | Calls the model |
|---|---|---|---|
| Application code | Starts the shortening workflow for the batch | Hands one notice to an agent, with the steps written as instructions | Tags a notice by topic in one call as it saves the record |
| Workflow code | | Gives each notice to a drafting agent (Post 42) | Asks for each draft in a single call (Post 41) |
| Harness code | | | Makes a call for each turn of a drafting agent |

All six paths are valid designs, but which ones a team can use depends on the interfaces its platform exposes. Every part can call the model directly, so a model call in the code doesn't tell you which part it belongs to. Scope does.

## 2. Three scopes in one batch of notices

**The harness serves the model.** When the drafting agent asks for a word count, the harness runs the counter and puts the result into the next model call. The model decides what to ask for. A request can even start a workflow, as in Post 42 [2]. The harness handles permitted requests until the model finishes or the run hits a limit. It doesn't need to know what a notice is.

**The workflow directs the model for one feature.** Its scope is a specific feature or algorithm, here shortening notices. Requiring a draft to pass the word-count check before review is workflow logic: the check runs on every draft, whether or not the drafting agent asked for a count. So is sending a rejected draft back with the reviewer's reasons. The 120-word limit itself is the application's requirement. The workflow decides when and how to enforce it.

**The application is the whole system people use to prepare and send customer notices.** It sets the requirements for shortening notices and handles the rest of the work, including choosing recipients, approving notices, sending them, and keeping records.

**A higher scope can reduce to a lower one.** If a component only calls the model and handles its tool requests, it's a harness, even if the team calls it a workflow. If it also specifies the steps for shortening notices, in code or in agent instructions, it implements a workflow too. An application that only exposes that workflow reduces to the workflow. An application that only exposes the generic agent run reduces all the way to the harness. This matters in a design review: a change to a "workflow" that is really a harness reaches every feature that runs on it.

## 3. Choosing a path

Workflow or application code can call a ready-built harness, make one model call, or write its own loop.

- **A retry loop.** The workflow asks the model for a draft, counts the words in code, and asks again if the draft is too long. The workflow decides when to retry, so the loop is workflow logic. Post 41's program is a fuller version, with a review and up to three attempts.
- **A tool loop.** The code calls the model, runs the word counter when the model asks for a count, and calls the model again with the result. The model decides when to count and when it's done, so the loop is harness logic, even when the workflow or the application implements it.

Workflow code can block review until a draft passes the word-count and required-sentence checks, whether the draft came from an agent or a direct model call. If the checks are written only as agent instructions, they depend on the model following them. Judging whether the notice keeps its meaning takes a person or a model.

Post 42 named this semantic side as the next milestone, and Post 44 starts there.

## 4. Scope is not composition

Post 41 named the LLM program: code defines the procedure and composes the calls, and a model's output can pick a branch only where the code declares one. That term answers a different question. Scope says what a part covers. *LLM program* says how the work is composed. The shortening workflow is an LLM program, and the whole application can be one too if its top-level procedure is code.

A workflow doesn't have to be an LLM program. When its steps are written as instructions for an agent, the workflow depends on the model to follow them.

## 5. Where the words overlap

Vendors draw these lines differently. Dify's workflow page says, "A model is one node. What makes it a reliable agent is the engineering around it. A workflow is that harness" [3]. Yet an approval step in a Dify workflow runs because the workflow puts it there, not because a model asked for it. That's workflow logic, and calling the whole workflow a harness hides the difference.

Anthropic defines workflows as "systems where LLMs and tools are orchestrated through predefined code paths" [4]. That is what Post 41 calls an LLM program. Used that way, the word says how the work is built, not which work it covers.

Each usage makes sense on its own terms. The trouble starts in a design review, where "it's a workflow" can mean one feature's logic or the whole application.

As Post 7 put it, "The boundary between harness and application remains unsettled; one team often handles both." Scope still draws the boundary: a harness change reaches every feature that runs on it, a workflow change alters one feature, and an application change alters what the system requires.

**The harness serves the model, the workflow defines how one feature runs, and the application is the whole system. In a design review, ask: which part needs to change, and what should it call?**

---

## References

[1] Anthropic, *Claude Managed Agents overview*, Claude Platform documentation, accessed November 2026. <https://platform.claude.com/docs/en/managed-agents/overview>. Vendor documentation for a beta service.

[2] Anthropic, *Workflow runs*, Claude Platform documentation, accessed November 2026. <https://platform.claude.com/docs/en/managed-agents/workflow-runs>. Vendor documentation for a beta feature.

[3] Dify, *Dify Workflow Studio*, product page, accessed November 21, 2026. <https://www.dify.ai/workflows>. A vendor's marketing page.

[4] Erik S. and Barry Zhang, *Building effective agents*, Anthropic, December 19, 2024. <https://www.anthropic.com/engineering/building-effective-agents>. Guidance from a model vendor.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/notes-on-agentic-ai>

- Post 42: *The LLM Stack's First Milestone* <https://lnkd.in/p/gFsPpppz>
- Post 41: *From LLM Calls to LLM Programs* <https://lnkd.in/p/gNyPnB4U>
- Post 7: *We Built the World Around the CPU. We Are Doing It Again Around the LLM.* <https://lnkd.in/p/gZ4QkT-Z>
