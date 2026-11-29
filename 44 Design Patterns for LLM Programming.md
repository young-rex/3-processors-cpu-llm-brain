# 44. Design Patterns for LLM Programming

*Originally published on LinkedIn: <https://lnkd.in/p/gyi67iG8>*

Post 41's notice program shortens a customer notice and asks a model to review the draft. Here are excerpts from the original notice and the shortened draft:

> **Original:** A fee of up to $25 applies to late payments. You may cancel within 14 days of receiving this notice.
>
> **Draft:** A small fee applies to late payments, and you may cancel within 14 days.

Suppose the program sends every draft to the reviewer, even one that fails its code checks, and the review call returns prose instead of a typed verdict:

> "The draft reads well and comes in at 117 words. Two problems, though. The required sentence 'You may cancel within 14 days of receiving this notice.' has been merged into the sentence before it, so it no longer appears word for word. And 'a fee of up to $25' became 'a small fee,' which drops the amount customers need to see. Fix those and it's fine to send."

This review raises two questions. What needs fixing? Can the draft be sent as it stands? A person sees both answers at once. Restore the required sentence word for word and put back "a fee of up to $25"; until then, the draft can't be sent. A program that looks only for "fine to send" could accept the draft too soon.

When code gets prose back from an LLM call, an agent call, or a program call, what can it do with the reply? That question takes the series from defining the stack's operations to exploring design patterns.

## 1. What is a design pattern for LLM programming?

The techniques exist. Vendor guides, libraries, evaluation code, and research papers each document ways to handle what a model returns, usually for one tool or one kind of program. The Claude Agent SDK documentation shows how to request structured output from an agent [1]. Some techniques already carry pattern names. Anthropic's *Building effective agents* describes "common patterns for agentic systems" [2], and an MLflow article presents enforcing, validating, and observing structured output as three patterns [3]. The sources I reviewed leave room for a broader account that starts from the caller's side and includes prose replies.

A *design pattern for LLM programming* is a named, reusable solution to a recurring problem in code that makes LLM, agent, or program calls. This post starts with result handling, the family of patterns for what code does with a call's output. Each pattern below gives the problem, the solution, what code can rely on afterward, and where it fails.

Two ground rules come before any pattern:

- **Read the envelope.** Check how the call ended before reading what it said: on an LLM call, the stop reason, which can signal a refusal or truncation [4]; on an agent or workflow run, its status [1][5]. Post 41's program maps an early stop to **failed**. A call can finish even when the work fails. Of a workflow run that ends **completed**, Anthropic's documentation says: "The result doesn't say whether the work passed" [5].
- **Fail closed.** When the result is missing, unusable, or inconclusive, take a declared path that blocks acceptance, such as **failed** or **escalate**.

**Design patterns for LLM programming name reusable solutions for code that makes LLM, agent, or program calls. The first family handles what comes back: read the envelope first, and when the result is missing, unusable, or inconclusive, fail closed.**

## 2. Patterns for passing along and checking prose

The rest of this post keeps the opening's setup: the program runs Post 41's **check()** on each draft and also sends that draft to the reviewer. It uses both results to decide whether to accept, revise, or escalate to a person. A possible change to a regulated term, such as the fee, takes priority over routine revision when the model flags it.

### Pattern 1: Pass-Through

When the next reader understands prose, hand it on unchanged: to a person, into the next call's context, or back to the caller. Post 41's **feedback** does this, and so does a harness returning an agent's final response. Code can rely only on the envelope, and it gets no branch: it can't stop a loop or route anything. Errors and injected instructions travel with the prose.

### Pattern 2: Rule Check

When a requirement can be specified, test it in code: length, required wording, banned terms, formats. Anthropic calls such a step a gate [2]. The walk-through has two pieces of prose: the draft and the review. On the draft, Post 41's **check()** tests length and required wording directly, so the program never relies on the reviewer's "117." Where a rule specifies the requirement, the rule outranks the model. On the review, a rule can test surface facts, such as whether a passage quoted from it really appears there, and Section 4 relies on that. The opening example shows the limit of a phrase match: **"fine to send" in review** returns **True**, although the reviewer made sending conditional.

A related technique sits between an exact rule and an LLM judge. A similarity screen scores replies against reference text and sends doubtful ones for a closer look. DoorDash compares its support answers with the relevant knowledge-base passages and sends flagged answers to an LLM evaluator [6]. Scoring a review against example reviews would be the adaptation here. A score shows closeness, not meaning: a conditional approval can score close to a plain one.

**Code can carry prose and check what a rule specifies. It can't read the meaning.**

## 3. Patterns for shaping replies up front

When the program controls the call, the simplest way to handle prose is not to parse it afterward but to ask for the form up front. If code needs a verdict, ask for the verdict and its conditions.

### Pattern 3: Shaped Result

Ask for the reply in a form code can read. A prompt can request a marker. For example, ask the model to end with **VERDICT: REVISE**, and have code read the last line. Evaluation code has used such markers for years: MT-Bench's pairwise judge is told to give its final verdict as **[[A]]**, **[[B]]**, or **[[C]]** for a tie [7]. Constrained decoding goes further and enforces a JSON schema during generation, within the features the API supports [8]. Post 41's review call used this pattern before it had a name, and Post 11's **{"route": "refund"}** is another instance.

A shape routes only what it has a field for. Post 41's **Verdict** can withhold **accept** but can't say **escalate**. Give the reviewer a **route** field with **accept**, **revise**, and **escalate**, plus **reasons**, and one call can flag the fee change for human review. Code can rely on the shape once the result passes validation. The choice inside it is still judgment. A refusal or truncation can leave output that doesn't match the schema. Anthropic also notes that an enum value can come back with different capitalization even when the call ends normally [8]. An enum with no way to express uncertainty can force a guess. A first-match regex can catch a marker the reviewer quoted rather than used.

### Pattern 4: Validate and Re-ask

A shaped result can still break a rule the schema doesn't enforce, such as a **revise** route with no reasons, and a prompted marker can simply be missing. Validate in code. On failure, call again with the error, up to a limit. When retries run out, end in a declared state. If the reviewer's reply has no **VERDICT** line, the program asks again with the parse error; a second miss ends in **failed**, not **accept**. Instructor and Pydantic AI build in this loop [9][10]. The same loop can wrap a rule check or a review of prose: Post 41's revision loop sends a draft that fails **check()** or the review back with the reasons, up to three attempts, then **unresolved**. Code can rely on what the validator covers. Retries cost time and money, answers can oscillate, and a model can satisfy a validator the wrong way, such as cutting a required fact to meet the word limit.

**When code needs a value and the program controls the call, ask for it up front and validate what comes back.**

## 4. Patterns for deriving structure from prose

Now let the same review come back in prose from an agent call, as in Post 42's workflow. The same patterns apply to any prose reply the program doesn't shape, such as one from another team's LLM program. Keep the prose and extract only the fields a later branch needs.

### Pattern 5: Interpreter Call

A second LLM call reads the prose and returns the same **route** and **reasons** fields as a Shaped Result, so code can rely on their shape once they pass validation. Kojima et al. used a second prompt to pull the final answer out of a model's reasoning [11]. The pattern fits when the prose makes one simple point. When the prose makes several, one call extracts the issues, classifies them, and picks the route, and code can't check any of those steps. The interpreter could mistake "Fix those and it's fine to send" for permission to send the draft. Its reading is a new judgment: it can drop a value, invent one, or harden a hedge into a verdict.

### Pattern 6: Narrowing Chain

When the prose carries several claims, narrow it in steps and let code check each step it can. Research has used this shape. FActScore breaks a generation into atomic facts and checks each one against a knowledge source [12]. Wu et al.'s *AI Chains* splits feedback into individual problems in one step and brainstorms suggestions for each in the next, so people can see and steer each intermediate result [13]. Applied to the review:

```python
from typing import Literal
from pydantic import BaseModel

class Issue(BaseModel):
  quote: str  # copied word for word from the review
  claim: str  # the problem, in one sentence

class Reading(BaseModel):
  position: Literal["approve", "approve_if_fixed", "reject", "unclear"]
  issues: list[Issue]

class Label(BaseModel):
  kind: Literal["required_sentence", "word_limit", "regulated_term", "style", "other"]
  blocking: bool

def found(quote, text):
  q = " ".join(quote.split())
  return bool(q) and q in " ".join(text.split())

def read_review(review, draft, required, limit):
  reading = ask(Reading, EXTRACT, review)        # call 1: prose to quoted issues
  for issue in reading.issues:
    if not found(issue.quote, review):           # fail closed: empty or missing quote
      return "escalate", f"No supporting quote in the review: {issue.claim}"
  if reading.position == "unclear":
    return "escalate", "The review's position is unclear"

  problems = check(draft, required, limit)       # code: Post 41's checks
  regulated, deferred = [], []
  for issue in reading.issues:                   # one call per issue: a closed label
    label = ask(Label, CLASSIFY, f"QUOTE: {issue.quote}\nCLAIM: {issue.claim}")
    reason = f'{issue.claim} (review: "{issue.quote}")'
    if label.kind in ("required_sentence", "word_limit"):
      if label.blocking:
        deferred.append(reason)                  # check() decides; kept as evidence
    elif label.kind == "regulated_term":
      regulated.append(reason)
    elif label.blocking:
      problems.append(reason)

  if regulated:
    return "escalate", "\n".join(regulated + problems)
  if problems:
    return "revise", "\n".join(problems)
  # fail closed: withheld approval never becomes accept, even though check() passed
  if reading.position != "approve":
    if deferred:
      return "escalate", "Review disagreed with check():\n" + "\n".join(deferred)
    return "escalate", "Approval withheld, but no blocking issue found"
  return "accept", ""
```

**ask()** is Post 41's **review()** generalized to any schema. It raises **CallFailed** when the stop reason isn't **end_turn**, no parsed output comes back, or the output fails schema validation, as an enum value with the wrong capitalization would. The program maps that to **failed**, as in Post 41. **EXTRACT** and **CLASSIFY** are system prompts, like Post 41's **SHORTEN** and **REVIEW**. Each label call sees the quoted passage as well as the claim, and each reason keeps its quote, so a person can see the evidence. If the review withholds approval and its blocking rule claims are all that's left, the escalation lists them, so a person sees where the review and **check()** disagree.

On the opening review, the first call returns **approve_if_fixed** and two quoted issues, both found in the review. **check()** finds the missing sentence independently. The sentence issue is labeled **required_sentence** and left to **check()**; the fee issue is labeled **regulated_term**. The chain returns **escalate** with both reasons for human review. Three paths fail closed and escalate: a missing or empty quote, an unclear position, and approval withheld when nothing remains to revise.

Code checks three things here: that each quote appears in the review, that the draft passes **check()**, and that each label comes from the allowed set. It doesn't check that the first call got the position right or found every issue, that a claim matches its quote, or that a label is right. That gap matters. If the first call drops the fee issue, or the label call doesn't mark it **regulated_term**, the chain returns **revise** on the strength of the missing sentence, and the fee never reaches a person. A Rule Check can flag the missing **$25** in this example, and the program can escalate that result. If the fee wording must stay word for word, check for the full clause.

The chain is an LLM program in Post 41's sense. Code defines the procedure, each call's output selects only paths the code declares, and the routing rule lives in code. Each extra call adds another envelope to check, and cost grows with the number of issues. If the program controls the review call, ask for **route** and **reasons** in one shaped call instead, and for the prose too if an editor needs it.

**When you can't or won't shape the result, derive what code needs afterward. A Narrowing Chain lets code check that quotes appear in the review and apply the routing rule. Whether the quotes support the extracted claims still takes judgment.**

## 5. How do you choose?

The table shows what each pattern produces on the review.

| Pattern | What code gets | Outcome on the review |
|---|---|---|
| Pass-Through | The whole review | Useful feedback for a person; nothing for code to branch on |
| Rule Check | **check()** results on the draft | Finds the missing sentence; the fee amount needs another rule |
| Shaped Result | **route** and **reasons**, requested from the reviewer | Can return **escalate** with reasons in one call |
| Validate and Re-ask | A valid result, or a declared state such as **failed** | Guards the form; never falls through to **accept** |
| Interpreter Call | **route** and **reasons**, derived from the review | Can reach **escalate**, but one unchecked call extracts, classifies, and routes |
| Narrowing Chain | Checked quotes, closed labels, then code's decision | **escalate** when the fee is labeled **regulated_term**; quotes, draft rules, and label set checked |

Two questions pick the pattern:

1. **What does the next step need?** An editor needs the full review. A rule check needs something code can test, such as an exact phrase or a count. A branch needs a label and its conditions.
2. **Should the program ask for it up front or derive it from the reply?** If the program controls the reply format, it can request the value up front and ask for the prose too if a person needs it. If the program gets prose and still needs the value, derive it from the reply.

When deriving, use an Interpreter Call if one judgment suffices, and a Narrowing Chain if the prose mixes several claims and code needs to inspect the intermediate results or stop between steps before deciding.

The choice determines where judgment sits and what code can verify. Pass-Through leaves interpretation to the next reader. Rule Check verifies a specific requirement in code. Shaped Result and Interpreter Call return a model judgment in a form code can validate. Narrowing Chain gives code intermediate results it can check before applying the routing rule. Each LLM step still depends on model judgment under a partial contract, in Post 10's sense.

The patterns also combine. An editor can read the full review while code checks the draft: Pass-Through and Rule Check side by side. Validate and Re-ask can wrap a Shaped Result, an Interpreter Call, or a rule check on prose.

In the stack's terms, an Interpreter Call is one LLM call, and a Narrowing Chain is an LLM program that a caller can invoke through a program call.

**Code can act on a reply's meaning only after something narrows it. Start from what the next step needs. Ask for it up front when the program controls the call. If the reply comes back in prose, derive what code needs in one call or in steps. Let code check every step it can.**

---

## References

[1] Anthropic, *Get structured output from agents*, Claude Agent SDK documentation, accessed November 2026. <https://code.claude.com/docs/en/agent-sdk/structured-outputs>. Vendor documentation.

[2] Erik S. and Barry Zhang, *Building effective agents*, Anthropic, December 19, 2024. <https://www.anthropic.com/engineering/building-effective-agents>. Guidance from a model vendor.

[3] MLflow, *Enforce, Validate, Observe: 3 LLM Structured Output Patterns with MLflow*, September 16, 2026. <https://mlflow.org/articles/structured-outputs-llm>. An article on an open-source project's site, without a byline.

[4] Anthropic, *Stop reasons and fallback*, Claude Platform documentation, accessed November 2026. <https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons>. Vendor documentation.

[5] Anthropic, *Workflow runs*, Claude Platform documentation, accessed November 2026. <https://platform.claude.com/docs/en/managed-agents/workflow-runs>. Vendor documentation for a beta feature.

[6] Zhe Jia, Shuai Wang, Aditi Bamba, and Martin Wang, *Path to high-quality LLM-based Dasher support automation*, DoorDash, September 17, 2024. <https://careersatdoordash.com/blog/large-language-modules-based-dasher-support-automation/>. The operator's own article.

[7] Lianmin Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, NeurIPS 2023 Datasets and Benchmarks Track, arXiv:2306.05685. <https://arxiv.org/abs/2306.05685>. Research paper. The verdict format is in the **pair-v2** judge prompt of FastChat's **judge_prompts.jsonl**: <https://github.com/lm-sys/FastChat/blob/main/fastchat/llm_judge/data/judge_prompts.jsonl>.

[8] Anthropic, *Structured outputs*, Claude Platform documentation, accessed November 2026. <https://platform.claude.com/docs/en/build-with-claude/structured-outputs>. Vendor documentation.

[9] Instructor, *Validation and Reasking*, documentation, accessed November 2026. <https://python.useinstructor.com/concepts/reask_validation/>. Open-source library documentation.

[10] Pydantic AI, *Output*, documentation, accessed November 2026. <https://pydantic.dev/docs/ai/core-concepts/output/>. Open-source library documentation.

[11] Takeshi Kojima, Shixiang Shane Gu, Machel Reid, Yutaka Matsuo, and Yusuke Iwasawa, *Large Language Models are Zero-Shot Reasoners*, NeurIPS 2022, arXiv:2205.11916. <https://arxiv.org/abs/2205.11916>. Research paper; two-stage prompting is in Section 3.1.

[12] Sewon Min et al., *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation*, EMNLP 2023, arXiv:2305.14251. <https://arxiv.org/abs/2305.14251>. Research paper.

[13] Tongshuang Wu, Michael Terry, and Carrie J. Cai, *AI Chains: Transparent and Controllable Human-AI Interaction by Chaining Large Language Model Prompts*, CHI 2022, arXiv:2110.01691. <https://arxiv.org/abs/2110.01691>. Research paper describing a prototype.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/notes-on-agentic-ai>

- Post 43: *The Application, the Workflow, and the Harness* <https://lnkd.in/p/gJ2pH3Qi>
- Post 42: *The LLM Stack's First Milestone* <https://lnkd.in/p/gFsPpppz>
- Post 41: *From LLM Calls to LLM Programs* <https://lnkd.in/p/gNyPnB4U>
- Post 34: *Defining the LLM Stack: One Operation and Messages* <https://lnkd.in/p/gBRCT5R6>
- Post 11: *The Models Are Getting Better. Code Still Cannot Fully Check Their Judgment.* <https://lnkd.in/p/gQqVvCsF>
- Post 10: *The CPU Stack Runs on Specification. The LLM Stack Runs on Judgment.* <https://lnkd.in/p/ga3apNfd>
