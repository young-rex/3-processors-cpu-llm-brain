# 50. Anthropic's Rattle Eats Our Lunch. We Still Own the Kitchen.

*Originally published on LinkedIn: <https://lnkd.in/p/g4QUu-5S>*

On December 17, 2026, Anthropic open-sourced **Rattle**, an experimental, Rust-like systems programming language built for a world where AI agents write most of the code [1]. Rattle pairs a low-level compiler with a custom proof assistant (**AnTT**) and an executable model of x86-64 Linux. It also ships instructions for coding agents, so they can write both systems code and the mathematical proofs that verify it down to machine bytes. In preliminary whole-file decompression benchmarks, its verified **zlib** implementation runs roughly 1.5 times as fast as hand-tuned **libdeflate** [1].

If you write software for a living, that news is enough to make you pause. First AI came for boilerplate and unit tests. Now an agent can write optimized low-level code and prove it mathematically correct. It looks as if AI just ate our lunch.

Look closer at where Rattle's proof actually begins, though, and a sharper boundary appears. Formal verification doesn't make programming obsolete; it makes its edge easier to see. AI is absorbing a large job developers have done by hand for decades: turning a closed specification into verified CPU code. It has not taken over the kitchen. What sits outside that job marks the line between the programming work that will fade and the programming work people will still own as AI takes over the rest. By people, I mean developers and the domain colleagues who increasingly build beside us.

## 1. A closed specification is already a program

The shorthand summary of Rattle is easy to misread: *Rattle proves that AI-written code matches a spec.*

In everyday enterprise work, "spec" usually means an open-ended product document full of business goals, exceptions, and unwritten context. No proof checker can verify code against open-ended prose. It can only check one formal mathematical object against another.

In Rattle, specifications take closed mathematical forms, either partial or full. A partial contract uses **requires** and **ensures** clauses on a function. One such contract forces every caller to prove at compile time that an array index is in bounds, so the runtime check can be dropped [1]. A full behavioral specification can take the form of a reference program. In the **zlib** showcase, a clean reference decoder of roughly 500 lines, written in Rattle, defines the expected behavior. The proofs establish that faster implementations, including inline AVX-512 assembly, match it [1].

Rattle itself is an unmaintained research preview, and parts of its toolchain remain trusted rather than proved. Those parts include the frontend pass that lowers source code to an intermediate representation, the AnTT proof checker, and the formal model of x86-64 Linux that stands in for physical silicon [1].

Look at how Anthropic had to write that 500-line reference decoder, however, and the real boundary jumps off the page. Compression formats are about as settled as software gets; RFC 1950 and RFC 1951 have been public for thirty years. Yet Rattle's **zlib** documentation notes that real-world **zlib** diverges from those RFCs, and the RFCs stay silent on several edge cases [1]. Anthropic tested its reference decoder against real **zlib** and deliberately followed it where it differs from the RFCs. For example, the decoder refuses more than 30 distance codes where the RFC allows 32. It also added documented exceptions of its own, such as rejecting preset dictionaries and trailing bytes [1]. Someone had to decide what "correct" meant before a single theorem could be proved. Rattle's own documentation says where the proof stops: "That the reference matches the format used in practice cannot be proven, so we test it against zlib" [1].

In my reading, once a specification is closed, whether as contracts or as a 500-line reference program, it *is already a program of its own kind*. Turning it into fast, verified machine bytes acts like a higher layer of compilation. Most enterprise work starts upstream of that line, where conflicting regulations, legacy quirks, and business trade-offs have not yet been wrestled into rules exact enough to formalize.

**Formal tools can verify that code satisfies a closed specification. Deciding what deserves to be specified, and whether that specification captures what we actually mean, remains programming.**

## 2. Optimizing inside a frame versus inventing a new one

If AI can write code and prove theorems, can it also generate new programming knowledge on its own?

Inside a supplied frame, it already does. In 2025, Google DeepMind's **AlphaEvolve** paired Gemini models with automated programmatic evaluators in an evolutionary loop. It discovered a way to multiply two four-by-four complex matrices using 48 scalar multiplications, the first improvement on Volker Strassen's 1969 bound in that setting in 56 years [2]. The same setup found data-center scheduling heuristics that recovered 0.7 percent of Google's fleet-wide compute. It also sped up a model-training kernel by 23 percent and rewrote Verilog for a TPU arithmetic circuit to remove unnecessary bits [2].

What made each of those discoveries work was what existed before the loop started: a fixed formal space and an objective evaluator able to score every candidate automatically. The paper itself calls that evaluator both a strength and a limit: "While the use of an automated evaluation metric offers AlphaEvolve a key advantage, it is also a limitation" [2]. What it shows clearly is what current synthesis-and-verifier loops rely on: someone supplies the frame and the score, and the machine searches inside them. That describes today's systems, not a permanent law about AI.

Inventing a *new frame* starts where no automatic scorer exists yet. Edgar Codd proposed the relational model in 1970, separating logical tables from physical pointer navigation [3]. No fitness function could prove in advance that data independence was the right foundation for enterprise data. Carl Hewitt and his colleagues introduced the actor model in 1973, making message passing the primitive of concurrent computation [4]. They were choosing what to make fundamental and what to leave out.

I faced the same kind of choice in my own work on the *Lemina Addressing Metamodel* [5] and on what earlier posts in this series call *programming-by-name*. That work joins deterministic software objects, AI agents, and people behind uniform textual names and one-way asynchronous messages. Choosing primitives so that CPUs, LLMs, and human brains can cooperate in one system without erasing their differences is an act of conceptual framing. It is driven by lived organizational friction and judgment, before any benchmark exists to grade it.

**Where a formal frame and an objective evaluator exist, AI can discover optimizations and algorithms beyond human baselines. Outside a supplied scorer, inventing a new frame still depends on human problem framing and judgment.**

## 3. Future software is bigger than the CPU stack

Rattle puts AI to work *building* a pure CPU-stack program: deterministic code compiled to run on silicon. What happens when AI is still there when the program *runs*?

Pure CPU-stack programs will always carry the work that demands microsecond speed, exact arithmetic, and strict auditability, such as ledgers, tax rules, permissions, and control loops. Yet across enterprises, future software is taking three coexisting shapes:

- **Pure CPU-stack programs**, where deterministic code runs the entire function at runtime, even if AI wrote and proved every line at build time.
- **Pure LLM-stack programs**, where instructions, domain knowledge, skills, and curated context carry open-ended language work such as drafting, research, classification, and query authoring. Code serves only as supporting plumbing.
- **Mixed programs of code, AI, and people**, where deterministic rules, model judgment, and human authority each carry part of one running business task.

Consider a billing dispute like the one in Posts 48 and 49. A customer writes in plain English: *I paid the 80-dollar late fee last week. On Friday you promised to refund it. Where is my money?* One running workflow crosses all three stacks. Deterministic billing software checks the payment record in microseconds. An AI dispute-review agent reads Friday's chat transcript, sees that support promised to *ask a manager* rather than to *pay*, and recommends a course of action. **Carol**, the human finance manager, weighs the case, exercises her authority to approve a 50-dollar partial refund, and answers for that decision if finance is audited.

Now watch where formal verification helps, and where it stops. Suppose the formal contract on the refund code states two invariants: *the refund never exceeds the original 80-dollar charge*, and *an approval record exists*. If the program issues an 80-dollar refund after Carol approved 50 dollars, both invariants hold. The implementation can pass formal verification and still give away 30 dollars nobody authorized, because the contract failed to bind the payout to the specific amount Carol approved.

Even after you tighten that contract, no proof assistant can verify whether the review agent weighed an ambiguous customer transcript fairly. Neither code nor AI can confer Carol's authority, because AI takes on duties, not accountability. Programming a mixed system means engineering those boundaries. It means deciding which invariants belong in exact code, which interpretations go to evaluated AI judgment, and where the program must fail closed and route to an accountable person.

Code follows what a name is bound to. An LLM leans on what a name *means*. That makes two more things part of the design: naming participants and spelling out what their answers authorize. An agent is then less likely to mistake an AI reviewer's recommendation for Carol's approval. Deterministic code still enforces, on its own, that only Carol's authorization releases the payout. And because instructions, domain evaluations, and live approvals now shape how the software runs, domain experts and managers increasingly share that programming work with engineers.

**Future enterprise software spans pure CPU-stack programs, pure LLM-stack programs, and mixed programs of code, AI, and people. In mixed programs, formal proofs can guard the deterministic boundary around judgment, not the judgment or authority behind it.**

## 4. What fades, what endures, and the two-decade balance

That boundary gives us a practical line between the programming duties heading toward obsolescence and the ones that endure.

**What fades** is hand work inside frames a machine can check. That means turning tickets with checkable acceptance criteria into routine syntax and boilerplate, and relying on line-by-line human code review as the primary bug filter. Where a closed specification already exists, it also means writing low-level optimizations and proofs by hand. On the LLM stack, hand-crafted generic prompt scaffolding fades too, as model labs steadily absorb it into weights and standard harnesses.

**What endures**, as AI absorbs that closed-frame work, is choosing, inventing, crossing, and owning the frames:

- **Shaping open-ended intent into specifications and acceptance criteria**, including catching cases where specifications, code, and checks all agree on the wrong business behavior.
- **Inventing new frames where no scorer exists yet**, by choosing what to make fundamental and what to leave out.
- **Designing cross-stack boundaries and fail-closed limits** across deterministic code, AI judgment, and human authority.
- **Curating domain knowledge and calibrating evaluations** from real failures, rather than trusting unit tests or uncalibrated model judges alone.
- **Structuring systems and owning production outcomes**, redesigning surrounding business processes as duties shift between people and machines.

In the near term, empirical data shows transition friction rather than sudden disappearance. Writing and testing code has historically accounted for only about 25 to 35 percent of the time from idea to launch [6]. At one mid-sized enterprise pushing to double merged pull requests per engineer with AI, authored pull requests roughly doubled, and review load per reviewer doubled right behind them [7]. In their August 2026 study of ADP payroll records, Stanford researchers describe no widespread job displacement across the overall U.S. economy. They do document an early warning sign. Employment for workers aged 22 to 25 in highly AI-exposed occupations such as software development ran roughly 19 percent below the path of less-exposed peers. The gap came primarily from slower entry-level hiring rather than mass layoffs [8]. Meanwhile, I expect cheaper code to unlock backlogs that used to cost too much to build.

Over a one- to two-decade horizon, once verification toolchains, agent harnesses, and organizations reach a stable balance, I expect AI to replace the vast majority of *today's narrow spec-to-syntax coding work*. That will strain the junior-developer apprenticeship pipeline unless teams deliberately rebuild how newcomers learn system judgment. Even so, programming does not end. Every major leap in computing retired a layer of manual coding while widening what a program could be. Rattle and tools like it are eating yesterday's closed-spec coding lunch. The kitchen is where we decide what to specify, where judgment belongs, and who answers for the result. It is still ours to run.

**Over the next decade or two, AI may absorb the vast majority of routine coding inside closed specifications. Programming moves up to shaping intent, inventing frames, and governing how code, AI, and people work together.**

---

## References

[1] Anthropic, *Rattle* (anthropics/rattle GitHub repository), Apache 2.0 license, released December 17, 2026, <https://github.com/anthropics/rattle>; *Rattle zlib example documentation*, <https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md>; and *deflate.rt reference decoder source*, <https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/format/src/deflate.rt>. Open-source research preview containing the Rattle systems language, the AnTT cubical proof assistant, an executable x86-64 Linux model, and verified **zlib** implementations (~1.5x **libdeflate** on preliminary whole-file decompression benchmarks) whose ~500-line reference decoder follows real **zlib** where it diverges from RFC 1950 and RFC 1951, with documented exceptions. Anthropic marks the repository unmaintained and not security-audited for production, notes known gaps, and documents that surface-to-MIR lowering, the proof checker, and the processor/OS model sit inside the trusted base.

[2] Alexander Novikov et al., *AlphaEvolve: A coding agent for scientific and algorithmic discovery*, Google DeepMind, arXiv:2506.13131, June 16, 2025. <https://arxiv.org/abs/2506.13131>. Preprint describing an evolutionary coding agent pairing Gemini models with automated programmatic evaluators; reports a 48-scalar-multiplication procedure for four-by-four complex matrices, Borg data-center scheduling heuristics recovering 0.7% of fleet-wide compute, a 23% training-kernel speedup, and a Verilog rewrite removing unnecessary bits in a TPU arithmetic circuit (§3.3.3).

[3] E. F. Codd, "A Relational Model of Data for Large Shared Data Banks," *Communications of the ACM* 13, no. 6 (June 1970): 377–387. <https://doi.org/10.1145/362384.362685>. Introduces data independence and relational tables in contrast to pointer- and access-path-dependent database representations.

[4] Carl Hewitt, Peter Boehler Bishop, and Richard Steiger, "A Universal Modular ACTOR Formalism for Artificial Intelligence," *Proceedings of the Third International Joint Conference on Artificial Intelligence*, pp. 235–245, 1973. <https://www.ijcai.org/proceedings/1973/0031.pdf>. Introduces actors as units of computation that interact through message passing.

[5] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, mediated one-way message delivery, and handoff to a registered backing entity across deterministic objects, AI agents, and human or organizational participants.

[6] Purna Doddapaneni, Bill Radzevych, Steven Breeden, Bharat Bansal, and Tanvee Rao, *From Pilots to Payoff: Generative AI in Software Development*, Bain Technology Report 2025, September 23, 2025. <https://www.bain.com/insights/from-pilots-to-payoff-generative-ai-in-software-development-technology-report-2025/>. Industry report estimating that writing and testing code accounts for roughly 25% to 35% of end-to-end time from initial idea to product launch.

[7] Hao He, Shyam Agarwal, Yegor Denisov-Blanch, Pavel Azaletskiy, Sanmi Koyejo, and Bogdan Vasilescu, *AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise 2x Mandate*, arXiv:2607.01904, July 2, 2026. <https://arxiv.org/abs/2607.01904>. Preprint studying 802 developers and 196,212 pull requests at one mid-sized enterprise from January 2024 to April 2026; observational rather than randomized.

[8] Erik Brynjolfsson, Bharat Chandar, and Ruyu Chen, *Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence*, Stanford Digital Economy Lab working paper, August 2025; revised August 12, 2026. <https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/>. Descriptive analysis of ADP U.S. administrative payroll microdata; finds no widespread job displacement across the overall U.S. economy while documenting an ~19% employment divergence for ages 22–25 in highly AI-exposed occupations, driven primarily by reduced entry-level hiring rather than mass layoffs.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 49: *Why Code and AI Can Be Unified by Name* <https://lnkd.in/p/gZ229GUw>
- Post 48: *Would an LLM Work Better If Its Tools Were Colleagues?* <https://lnkd.in/p/gtbtP6c7>
- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 30: *AI Coding Has Two Sides. First, Theirs.* <https://lnkd.in/p/gyg_buW9>
- Post 10: *The CPU Stack Runs on Specification. The LLM Stack Runs on Judgment.* <https://lnkd.in/p/ga3apNfd>
- Post 04: *AI Took Programming, Not Engineering. Will It Do the Same to Other Roles?* <https://lnkd.in/p/gz73NR4J>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
