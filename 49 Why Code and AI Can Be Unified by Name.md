# 49. Why Code and AI Can Be Unified by Name

*Originally published on LinkedIn: <https://lnkd.in/p/gZ229GUw>*

In Post 48, an AI agent handling a refund had a tool called **review_dispute**. It investigates earlier conversations with the customer and recommends what to do. Is there code behind that name, or AI?

In that post, it was another AI agent. A team could also have started with a few hundred lines of rules that search the conversations for words like *refund* and *promise*. You can't tell from the name, and the agent that uses it doesn't have to know.

I nicknamed this way of building programs *programming by name*: you send a message to a name, whatever is behind it. But a nickname isn't an argument. Code and AI work in very different ways. Why should a name be the thing that joins them?

To answer that, I went back to what programming languages give us and asked how close code and AI come in each part. By AI, I mean LLMs and the agents built on them.

## 1. Three things a programming language gives us

Here is a small Python function that averages a list of readings.

```python
def average(readings):
    if len(readings) == 0:
        return None
    return sum(readings) / len(readings)
```

It needs three kinds of capability from the language.

- **Data** is what we can represent and work on. Here it's a list of numbers, and **None** for "there were no readings."
- **Control** decides which operations run, and in what order. The **if** keeps us from dividing by zero.
- **Composition** builds larger units from smaller ones. **average** uses **sum** and **len** without knowing how they work. Other code can now use **average** the same way.

The grouping is mine, but the lines are familiar. Niklaus Wirth titled a book *Algorithms + Data Structures = Programs* [1]. A standard textbook on programming languages gives its core chapters to control flow, data types, subroutines, and data abstraction [2].

**Data, control, and composition are what we build programs from. Code and AI aren't equally far apart in all three.**

## 2. Data: where they are furthest apart

To Python, **80** is a number and **"80"** is text. Try to add them and you get an error. Code depends on that strictness. A billing system has to know that a late fee is exactly 80 dollars, today and a year from now.

Now read the customer's message from Post 48.

> I paid the $80 late fee last week. On Friday you promised to refund it. Where's my money?

No field here is labeled *promise* or *complaint*, yet an LLM can find both. It can also connect "it" to the late fee.

Underneath, both are processing data. The model turns the message into numbers, too. The difference is what each one works with. Code works on exact values, and it finds a promise only if someone has written a rule for finding one. AI works on what the words mean. It will probably repeat the 80 correctly, but nothing guarantees that it will.

**In data, code has exactness and AI has meaning. Neither can fully stand in for the other.**

## 3. Control: the same pattern, a different mechanism

Suppose the company offers the customer a $50 refund and waits for a reply. If the customer accepts, the refund goes ahead. If not, the case goes back for review.

```
Code:  if the reply equals "Yes"         → refund, otherwise → review
AI:    if the reply accepts the offer    → refund, otherwise → review
```

The customer writes, "Sounds great." The first version sends the case to review. The second issues the refund.

Both follow if-then-else. We used that pattern long before computers: if it rains, take the bus; otherwise, walk. At that level, code and AI share it.

Look underneath and they separate again. In code, a condition is either true or false, and its opposite is always the other one. Researchers put questions to 14 LLM judges in a positive form and a negated form. Even the most consistent judge contradicted itself 5.69 percent of the time, on average across four tasks [3].

Length matters, too. In another study, models were given arithmetic procedures to follow step by step. The average accuracy of their first answers fell from 63 percent on 5-step procedures to 20 percent on 95-step ones [4]. Code runs the 95th step exactly as it runs the first.

**In control, code and AI share the pattern but not the guarantee.**

## 4. Composition: where they meet

A classic textbook, *Structure and Interpretation of Computer Programs*, says every powerful language has a way for compound elements to be "named and manipulated as units" [5]. That's how **average** works. Once it has a name, we can use it without thinking about what's inside.

Who is the name for? The computer would be just as happy with **f17**. We call it **average** for the people who will read the code and need to choose the right function. Names and descriptions are the part of a program written in human language for human readers.

Now they have another reader. With function calling, a developer gives an LLM the name and description of each function. The model can choose one or more, and the application runs the code behind them. OpenAI's guide advises developers to "write clear and detailed function names" [6]. We've been giving programmers that advice for decades.

### Why this comes naturally to an LLM

People have always organized work by naming who does what and asking for it. Ask the dispute reviewer. Send it to Finance. LLMs learned from the text we wrote along the way. In the published training mix of one early model, LLaMA, 82 percent was web pages. The rest came from code, Wikipedia, books, scientific papers, and question-and-answer sites [7].

I think that history is part of why names work so well here, and there's some evidence for it. Small models sometimes call a tool that doesn't exist. They invent a plausible name instead of using the one they were given, and the researchers who studied this trace it to naming habits picked up in training. They renamed the tools to match what each model already found familiar. In the model whose errors they analyzed, made-up tool names fell by 80 percent on one benchmark [8]. The benefit generally shrinks as models get larger.

You might object that LLMs have read plenty of loops, too, and still lose their way in long procedures. But the two jobs are different. Control asks for every step to be *carried out* exactly. Composition asks for the right unit to be *chosen*, and choosing by meaning is what an LLM is good at.

### Why AI has to join as a unit

So far, the LLM has been the one choosing a name. It can also be what's behind the name, and that's the second reason they meet here. If I didn't want to call **average**, I could paste its three lines wherever I needed them. I can't do that with a judgment. If we could write out how to judge every dispute, we'd write the rules and wouldn't need AI.

An engineer might answer that a model is code, too, so you could copy the whole thing into your program. You could. You'd still have put in one large unit, and you'd still have no steps that spell out how it judges a dispute.

**Composition is where code and AI meet. It works through names and descriptions, which an LLM can read, and it's the only way a judgment can join a program.**

## 5. So we join them by name

What's inside the units could hardly be more different. What they can share is a name and a message. Our support agent sends the invoice number and the customer's claim to **review_dispute**, and the answer comes back as a message of its own. A team that started with rules might later put an AI agent behind that name, one that can read what was actually said. The support agent still sends its request to the same place.

Code and AI don't use the name in the same way, though. This line of Python swaps two built-in functions.

```python
len, print = print, len
```

From here on, **len** prints and **print** measures length. Python follows the swap without hesitation. When researchers showed LLMs code that began with a swap like this, every model they tested preferred the version that ignored it and used the names in their usual sense [9]. Those were the models of 2023. A 2026 preprint on how LLMs read code reports that their outputs are still "often directed toward the meanings suggested by misleading names" [10].

**Code follows what a name is bound to. AI tends to follow what a name means.** The two can work together when those agree, so **review_dispute** had better lead to something that reviews disputes. A good name used to be a courtesy to the next programmer. Once an LLM is choosing, whether the program does the right thing can depend on it.

### What a name doesn't unify

A name tells you where to send a request. It doesn't tell you how far to trust the answer. Replace the rules behind **review_dispute** with AI and the name stays the same, but what you have to check does not. Rules give the same answer to the same case every time. An AI reviewer may not.

That's why I'd leave the exact work with code: the invoice number, the approved amount, the rule that no refund goes out before it's approved, and the point where it all stops. Inside that frame, AI can choose which name to send to, or be the unit behind one.

I've also left someone out. In Post 48, Carol, the finance manager, approved the refund, and Carol has a name, too. People can join a program the same way, but they bring something neither code nor AI has, the authority to decide. That deserves its own post.

**Code and AI are far apart in data. In control, they share only the pattern. In composition, they meet, and a name is what both of them can use. That's the reasoning behind programming by name.**

---

## References

[1] Niklaus Wirth, *Algorithms + Data Structures = Programs*, Prentice-Hall, 1976. <https://openlibrary.org/works/OL2589587W>.

[2] Michael L. Scott and Jonathan Aldrich, *Programming Language Pragmatics*, fifth edition, 2025. <https://shop.elsevier.com/books/catalog/isbn/9780323999663>. Part II, "Core Issues in Language Design," covers control flow, data types, composite types, subroutines and control abstraction, and data abstraction and object orientation.

[3] Yerin Hwang, Dongryeol Lee, Taegwan Kang, Minwoo Lee, and Kyomin Jung, *When Wording Steers the Evaluation: Framing Bias in LLM Judges*, arXiv:2601.13537, January 2026. <https://arxiv.org/abs/2601.13537>. Preprint. The most consistent judge, GPT-5-mini, gave inconsistent answers to positive and negated versions of a question 5.69% of the time, averaged across four tasks, against 0.8% when the same prompt was simply repeated.

[4] Sailesh Panda, Pritam Kadasi, Abhishek Upperwal, and Mayank Singh, *When LLMs Stop Following Steps: A Diagnostic Study of Procedural Execution in Language Models*, arXiv:2605.00817v5, May 2026, revised November 2026. <https://arxiv.org/abs/2605.00817v5>. Preprint. Reports average first-answer accuracy on step-by-step arithmetic procedures.

[5] Harold Abelson and Gerald Jay Sussman with Julie Sussman, *Structure and Interpretation of Computer Programs*, second edition, 1996, Section 1.1. <https://sicp.sourceacademy.org/chapters/1.1.html>. Names three mechanisms of every powerful language: primitive expressions, means of combination, and means of abstraction.

[6] OpenAI, *Function calling*, API documentation, accessed December 2026. <https://developers.openai.com/api/docs/guides/function-calling>. Describes how functions are defined for a model by name, description, and parameters, with best practices for writing them.

[7] Hugo Touvron et al., *LLaMA: Open and Efficient Foundation Language Models*, arXiv:2302.13971, February 2023. <https://arxiv.org/abs/2302.13971>. Table 1 lists the training mix: CommonCrawl 67%, C4 15%, GitHub 4.5%, Wikipedia 4.5%, books 4.5%, arXiv 2.5%, and Stack Exchange 2%. The first two are collections of web pages.

[8] Jonggeun Lee, Woojung Song, Jongwook Han, Haesung Pyun, and Yohan Jo, *Don't Adapt Small Language Models for Tools; Adapt Tool Schemas to the Models*, ACL 2026, pp. 20695–20719. <https://aclanthology.org/2026.acl-long.948/>. The 80% figure is for calls to plausible but nonexistent tools, in an error analysis of Llama3.1-8B on the MetaTool benchmark. The authors note that gains diminish as model capacity increases.

[9] Antonio Valerio Miceli-Barone, Fazl Barez, Ioannis Konstas, and Shay B. Cohen, *The Larger They Are, the Harder They Fail: Language Models do not Recognize Identifier Swaps in Python*, Findings of ACL 2023, arXiv:2305.15507. <https://arxiv.org/abs/2305.15507>. Tests whether models follow a statement that swaps two built-in Python functions.

[10] Xin Shen, San-Zhuo Xi, Yali Du, and Ming Li, *On the Lexical Superstition of Large Language Models for Code Comprehension: Re-evaluation on Code of Low Lexical Quality*, arXiv:2609.26388, September 2026. <https://arxiv.org/abs/2609.26388>. Preprint, under review. Renames identifiers while keeping a program's structure unchanged. The effect was smaller when the answer could be found in the nearby code without the name. The authors add that their results "do not imply that identifiers are unhelpful."

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 48: *Would an LLM Work Better If Its Tools Were Colleagues?* <https://lnkd.in/p/gtbtP6c7>
- Post 47: *Three Prerequisites Before Objects, Agents, and People Can Work Together* <https://lnkd.in/p/gbJCzccY>
- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 45: *Why Brain Is in the Newsletter Title* <https://lnkd.in/p/gDXrzEGj>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
