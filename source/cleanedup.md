# LLM Agent Collaboration — Working Notes

> Source: `raw.md` — reorganized and cleaned up. All content preserved.
> Terminology note: "Operator" appears throughout and is marked `<!-- REVIEW -->` for cleanup.
> Likely maps to → "User" (overview context) or "Developer / Engineer / Technologist" (technical context).

---

## Table of Contents

1. [Introduction & Context](#1-introduction--context)
2. [Summary: What LLMs/AI Are and Are Not](#2-summary-what-llmsai-are-and-are-not)
3. [System Level Prompts](#3-system-level-prompts)
4. [Vibe Coding: Pros and Cons](#4-vibe-coding-pros-and-cons)
5. [Workflow Process](#5-workflow-process)
6. [Validation and Verification](#6-validation-and-verification)
7. [Finalizing](#7-finalizing)
8. [Principles and Raw Notes](#8-principles-and-raw-notes)
9. [Keys](#9-keys)
10. [Suggestions](#10-suggestions)
11. [Agent Intermediate and Final Checks](#11-agent-intermediate-and-final-checks)

---

## 1. Introduction & Context

Topics to be developed:

- Context and Content
- Pure Vibe and Crisis
- Experience in Action and Cost Management
- Guide rails and best practices versus pure vibe coding
- Cost-benefit analysis

---

## 2. Summary: What LLMs/AI Are and Are Not

*(Section marked for expansion — source note indicates this needs development)*

---

## 3. System Level Prompts

System level prompts establish the governance layer for LLM Agent interactions. Components:

- **Language Rules** — define the communication and coding language standards the agent must follow
- **Implementation Guidelines** — process rules and constraints governing how work is done
- **Styles** — formatting, output, and interaction style preferences
- **Lessons Learned** — accumulated knowledge folded back into guidance to prevent repeated mistakes
- **Default Tool Restrictions** — controls on what tools the agent may or may not use by default

---

## 4. Vibe Coding: Pros and Cons

### CONS

One-shot vibe coding results do not have a viable marketplace lifecycle:

- No coding standards
- No architecture design
- No focused, purposeful UI/UX design
- No focused automated testing
- Goals are usually inferred from targeted experience, which are not reliable alignment

Two+N shot vibe coding:

- Unskilled and/or large refactoring of code architecture without guidance is expensive and often futile
- Retrofitting architecture and/or UI/UX design is expensive
- Automated testing provides a reliable step forward (when applied at the right time)
- "Raw" vibe coding requires the <!-- REVIEW: Operator → User/Developer --> Operator to learn from the experience

### PROS

- Defining not only a context and technical details but overall goals creates a direction
- An experienced implementor/<!-- REVIEW: Operator → Developer/Engineer --> Operator should line up what is necessary to achieve success: lead your experience, plan ahead, answer all good questions — LLM Agents do not ask stupid questions
- By default, enable the LLM Agent to ask questions; specifically instruct it not to make up an answer when it doesn't know (work as a team)
- Always operate from a plan with embedded status (start and resume enabled)
- Take lessons learned and fold them back into this work and future work — operations need to take feedback just like LLM Agents
- Per assignment, task, and even at the action level where there might be ambiguity, ask if the LLM Agent has questions and then answer them

---

## 5. Workflow Process

### Assignments

The work assignment process:

**Introduction**
- Q&A
- Refinement
- Scope management and deferments
- Finalization (no open questions)
- Testing: unit and integration requirements
- Lessons Learned: <!-- REVIEW: Operator → Developer/Engineer --> Operator

**Planning**
- Implementation plan with status tracking and instructions to update status
- When to start adding testing: unit and integration treated separately

**Special Operations**
- Use of tools like git and when allowed
- Use of system utilities and when allowed
- Encapsulation of work (git branches)
- Final preparation rules (git merge) and when/if allowed
- When to run unit and integration tests

**Execution**
- Local <!-- REVIEW: "loca" in source — assumed "local" --> execution
- Take/update lessons learned: LLM Agent, <!-- REVIEW: Operator → Developer/Engineer --> Operator, Tech stack

---

## 6. Validation and Verification

- Verify the implementation plan has been completed
- Verify the tests exist, have good coverage, are meaningful, and run successfully
- Validate the assignment goals have been met
- Verify final checks

---

## 7. Finalizing

- Update lessons learned: LLM Agent, <!-- REVIEW: Operator → Developer/Engineer --> Operator, Tech stack

---

## 8. Principles and Raw Notes

- If you cannot communicate effectively with other people, you will be very limited in your use of an LLM Agent for quality solutions.
  - If you hold contempt or lack a logical (or philosophical) approach, you will be limited.
- There is a difference between "using a tool" and "working with a tool." A collaborative approach to working with an LLM Agent yields (or at least unlocks) better potential solutions.
- Have: goals, strategies, and a plan.
- Vibe programming is not magic. LLM Agents are not magic. Treating them as such will only lead to costly disappointment.
  - If in an existing code base, ask the LLM to create an LLM Agent-focused README to determine and cache the objectives of the code base (warts and all).
- One shots are not products or services; they are liabilities.
- Untrained, non-software engineers will most likely only create an unserviceable artifact, which may or may not function and will not be extendable to new future features. Think: broken pre-alpha that no one will want to work on.
- Trained software engineers will need to bring their full technology experience — not "full stack" but: architecture, design, UI/UX, best practices, scope controls, list of pitfalls and lessons learned, and a structured process for defining, refining, and then planning the work.
- Learn from mistakes: both yours and the LLM Agent's. Take notes on the problem, the workarounds, and the solutions. Prevention is the best solution, but fixing it once means it will happen again. Capture what didn't work well so the LLM Agent can assist you in making better decisions.

### Engagement Practices

- **Always discuss the assignment with the LLM Agent:**
  - Always insist: "If you don't know, don't guess. Ask questions."
  - Always ask: "Do you have any questions?" or "Are there any critical questions to address?"
  - Always tell: "Tell me if I am incorrect" or "Tell me if there is a different/better way."
  - Always confirm: "Are there any follow-up questions?"

- **Always create an implementation plan for the LLM Agent to follow:**
  - Ask the LLM Agent to create the plan. Answer any questions it asks.
  - Track status on work and be prepared to start a new context and pick up the work where you left off with the same integrity.

- **Ask for suggestions for improvements.**

- **Define, stick to, and guard your development process from LLM Agent deviation.** It listens but sometimes spawns its own processes within your rules. If you don't want it, provide clarity. LLM Agents can forget some details when delivered in a prompt.

### Key Distinctions

- **Governance (aka System Prompts)** is about process control.
- **Lessons Learned** are about avoiding past/discovered mistakes proactively.
- **Prompt Engineering** is about effective communication with an LLM Agent.
  - LLM Agents with a preprocessing review of your prompt have made this vastly improved, but practicing effective communication with an LLM Agent improves overall performance.

### LLM Agent as Pair Programmer

- The LLM Agent is your pair-programming buddy at the keyboard.
  - It will/should know the tools of your trade.
  - It will often track requirements and goals better than you.
  - In the correct situation, it is a valuable architectural design consultant.

### Refactoring

- Unit and integration tests for existing/legacy code are your saviors. LLM Agents struggle with refactoring, so having these tests verify feature functionality is key to preventing unseen regressions.
  - If integration tests do not exist, create them (priority 1).
  - If integration tests cover "golden path" / "must always work" at less than 95%+, improve them.
  - If unit tests do not exist, create them (priority 2).
  - If unit test coverage is less than 80%+, improve them.

---

## 9. Keys

- **System Prompts / Guidance:** Keep a high-level focus.
- **Cached Information:** Lessons learned, project-specific do's and don'ts, current status READMEs.
- **Assignment Specifications / Implementation Plan:** The primary unit of directed work.

---

## 10. Suggestions

- Utilize Goals, Strategies, Use Cases, Implementation Plans, and Workflows to ensure quality work.
- Utilize workflows (test case-type actions) to drive new features or update existing features.
- Use workflows as use cases and then as integration tests.
- Add a debugging-only feature for your LLM Agent to use:
  - Start, sleep, and shutdown after N seconds
  - Logging
  - etc.
- Use the LLM Agent to access the source code as a database:
  - Workflows
  - Data layers: abstractions, responsibilities, security and validation, services, client APIs
  - Source code analysis:
    - What does it do and how does it do that?
    - Architectural questions: is there a better way?

---

## 11. Agent Intermediate and Final Checks

Add to the agent's intermediate checks and final checks:

- Examine code for type safety — for clarity, security, and ease of use.
- Do a git commit after each step and/or phase of work is completed and approved.
  - The LLM Agent should ask when it notices this opportunity.
- Check for design patterns:
  - Domain-Driven Design
  - Type-Safe Constants
  - Type-Safe Enum Pattern
  - Generic Data Access Pattern
  - Adapter Patterns
- Check for YAGNI patterns.
- Check for consolidation of behaviors around:
  - Workflow management
  - API management
  - Business logic
  - Data isolation and abstraction
  - User interface orchestration

### Build and Quality Checklist

- Do we have well-formatted code?
- Do we have correctly versioned and downloaded libraries? (check the framework)
- Are any other dependencies missing or unavailable? (check the framework)
- Does it build without errors or warnings?
- Does it create expected artifacts?
- Do all tests pass without errors or warnings?
- Do we have the required test coverage: unit and integration?
- Do the expected artifacts launch as:
  - **Log testing:** Log file has expected content
  - **Smoke test:** Basic CLI operations function
  - **Automated test:** Repeat of integration testing workflows via REST, gRPC, IPC, etc.
- Did we commit the new work and confirm acceptance?
- Clean up the branches after merge.
- Check all TODOs — list them for the <!-- REVIEW: Operator → User/Developer --> operator and decide which must be done; usually those associated with the implementation plan.

### Testing Above and Beyond

- Instruct the LLM Agent to do testing over and above unit and integration testing.
- <!-- REVIEW: Operator → User/Developer --> Operator/user to do manual testing.
- <!-- REVIEW: Operator → User/Developer --> Operator/user to do regular architectural and design reviews and make corrections.
  - Especially early on — it is more costly to refactor later.
