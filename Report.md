# Mini Project 1 

## github reposotiry link  https://github.com/odmirajkar/Claude-minipriject-1.git
---


## Q1. Understanding vs. Pattern Matching: How Did the Distinction Show Up?

When I asked Claude to find all bugs in the codebase, it relied on pattern matching to identify issues. One of the patterns it searched for was the comment tag `#issue`. It successfully located a code block containing that comment — however, the issue had already been closed, and the identified code block was actually the *fix* for that issue, not the bug itself. This illustrated that Claude was matching surface-level patterns rather than truly comprehending the state or intent of the code.

---

## Q2. What Happened When the Context Window Filled Up? How Did Claude's Responses Change, and What Strategies Did You Use?

When the context window filled up, Claude automatically initiated `/compact` to reduce context usage. To manage this proactively, I periodically ran the `/context` command to monitor available context and would pre-emptively run `/compact` or `/clear` before hitting the limit — avoiding any degradation in response quality.

---

## Q3. Describe a Specific Hallucination You Detected. What Caused It, and How Could a Better Prompt Have Prevented It?

During a performance analysis of the repository, Claude initially claimed that version 2 was a **17× improvement** over version 1. When I pushed back, Claude acknowledged it had cherry-picked a specific scenario rather than providing a comprehensive comparison — meaning the initial claim was factually misleading.

**Better prompt:** *"Use published benchmark results and provide the performance improvement of v2 per scenario."*
This would have grounded the answer in verifiable data and prevented overgeneralization.

---

## Q4. Compare Vague vs. Structured Prompts Side-by-Side. What Specific Elements Made the Structured Version More Reliable?

### Example 1 — Bug Finding

| | Prompt |
|---|---|
| **Vague** | "Identify the bugs in the project." |
| **Structured** | "There is an issue related to `__pydantic_extra__` being ignored when `extra = 'forbid'` is set at the model level but overridden at runtime. Identify why it is happening and suggest a possible fix." |

The vague prompt surfaced a bug that was already closed. The structured prompt, seeded with an actual GitHub issue, identified the correct fix in fewer tokens and less time.

### Example 2 — Performance Analysis

| | Prompt |
|---|---|
| **Vague** | "Identify performance issues in the project." |
| **Structured** | "Do a performance analysis of `datetime.rs` and suggest how to improve it." |

The vague prompt consumed ~55K tokens with broad, unfocused results. The structured prompt scoped the analysis to a single file, producing a deeper and more actionable output.

---

## Q5. How Accurate Were Claude's Bug Findings? What Does This Tell You About Using AI for Code Review?

Claude used pattern matching to identify bugs, achieving approximately **80% accuracy** on straightforward issues. However, it struggled with edge cases, race conditions, and other non-obvious logic errors.

For code review, Claude outperforms static analysis tools — it can detect a broader range of issues and understands best practices contextually. A recommended workflow is:

1. Use **plan mode** first to generate a detailed plan.
2. Review and refine the plan before proceeding.
3. Define test scenarios.
4. Only then ask Claude to implement the fix.

This approach leads to faster, more reliable code changes.

---

## Q6. What Did Your CLAUDE.md Contain, and How Did It Change Claude's Behaviour? Would You Use `/init` Again?

The `CLAUDE.md` file contained basic details about the repository's folder structure, key files, and formatting conventions. It consumed **1.4K tokens** from the context window but significantly improved response time, performance, and accuracy — making the overhead worthwhile.

I would reload or update it with custom instructions I want Claude to follow consistently across sessions.

---

## Q7. If You Had to Onboard a New Team Member, Which 3 Claude Code Prompts Would You Give Them First?

**Prompt 1 — High-Level Overview**
> *"Walk me through this codebase from the top. What does it do, how is it structured, what are the key files and folders, and how do the main components connect to each other?"*

This gives the new joiner a bird's-eye view of the repository before diving into specifics.

**Prompt 2 — End-to-End Feature Trace**
> *"Pick the most important user-facing feature in this codebase and trace exactly how it works end-to-end — from the entry point through every layer to the response. Show me the actual files and functions involved."*

This helps the new joiner understand how real users interact with the system and visualize the full execution path.

**Prompt 3 — Important and critical files**
> *"What are the parts of this codebase I should be most careful about changing? Look for things like: shared utilities used everywhere, undocumented logic, complex state management, tricky async flows, or anything that looks like it could break silently."*

This establishes clear guardrails — helping the new joiner know which files Claude should be cautious about editing and where human review is especially important.

---

## Q8. List the 5 Tools Claude Code Used Most. Which Was Most Valuable and Why?

| Tool | Usage |
|---|---|
| **Bash** | Ran commands in the terminal |
| **Glob** | Found Python and Rust files by pattern |
| **Read** | Read individual files |
| **Grep** | Located relevant files by searching content |
| **Write** | Created and updated files |

**Most valuable: Bash** — it was used most frequently to execute terminal commands, making it the backbone of most workflows.

---

## Q9. Write the Exact Prompt That Produced Your Best Architecture Diagram. Why Did It Work Well?

**Prompt used:**
> *"Generate an interactive D3.js HTML file which will show workflows in this repository. Use animations and smart highlight on hovering over a module or file for better understanding."*

**Why it worked well:** The prompt specified the exact library (`D3.js`), the interaction model (hover highlighting), and the visual behaviour (animations). Additionally, I had pre-established my role as a new team member — so Claude framed the diagram to serve that context, producing a highly useful onboarding visualization.

---

## Q10. Show a Before/After Prompt Pair Where the "After" Was Significantly More Reliable. Explain What You Changed and Why.

|Vague Prompt | Specific Prompt | why Specific prompt worked |
|-----------|-------------------|-------------------------|
|i am new to this team explain this repo to me|  I'm a Python developer joining the Pydantic v2 team. I'm comfortable with Python basic from automaion testing  but have no Rust                 experience. Give me a repo orientation that: (1) explains the Python/Rust split and why it exists, (2) tells me which 3 files I should  read first to start contributing, (3) tells me what to avoid touching until I understand the codebase. Cite file paths. | first prommpt also created valid answer but it was not good enough for me in Specific prompt i cleared my role, my skills and then answer was really good|
|do performance analysis of repository |  do performance analysis of  datetime.rs and suggest how to improve it | in vague prompt it simple ignored all rust and show me improved in python script, but when i ask for specific file, token usage reduce and it was more actionable output|
|generate html visuliazation of repository|Generate an interactive D3.js html file which will show workflows in this repository use animiation and smart highlight on overing module or file for better understanding|initial vague prompt generated basic html visulization but spefic prompt better visualaztion for me|

---

## Q11. What Was the Deepest Call Chain You Traced? How Many Files Did Claude Need to Read?

The deepest call chain was triggered by the vague prompt *"find all bugs in the project."* This caused a full repository scan across both Python and Rust files. Claude used **Grep** to search for patterns, then **Read** to open each matching file, reason about whether the finding was a genuine bug, and report accordingly. More than **10 files** were read in the process.

---

## Q12. Describe One Case Where Claude Was Correct But Not Useful, and One Where It Was Wrong But the Error Was Instructive.

**Correct but not useful:** After clearing the context and asking Claude to fix a known bug, it made excessive tool calls, consumed a large number of tokens, and spent significant time attempting to apply fixes using libraries that were not installed in the environment. The answer was technically correct in intent, but practically useless since it operated without awareness of the available toolchain. I had to interrupt and stop the session.

**Wrong but instructive:** When asked to explain the repository, Claude blindly stated that the new version was 17× faster than the old version — with no baseline or qualifying context. While factually incorrect, this was instructive: it indicated that a meaningful performance improvement existed between versions, and prompted me to ask more precise follow-up questions to get accurate, scenario-specific data.
