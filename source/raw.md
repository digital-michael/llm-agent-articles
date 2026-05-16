Intro
Context and Content
Pure Vibe and Crisis
Experience in Action and Cost management- guide rails- best practices verse pure vibe  - cost benefit analysis

Costs of Operationhow you need, why and for how long
Summarywhat LLMs/AI are and what they are not

System Level Prompts
- Language Rules
- Implementation Guidelines
- Styles
- Lessons Learned- Default Tool restrictions
----
CONS:One shot vibe coding results do not have a viable marketplace lifecycle - no coding standards - no architecture design - no focused, purposeful UI/UX design - no focused automated testing - usually goals are inferred from targeted experience which are not really good alignmentTwo+N shot vibe coding: - unskilled and/or large refactoring code architecture without guidance is expensive and often futile -retro fitting architecture and/or UI/UX design is expensive - automated testing provides a reliable step forward (when applied at the right time)- "Raw" Vibe coding requires the Operator (ie Coder) to learn from the experience
PROS:- defining not only a context and technical details but overall goals creates a direction- experienced implementor/Operator should line up what is necessary to achieve success (lead your experience, plan a head, answer all good questions and LLM Agent's don't ask stupid questions)- by default enable the LLM Agent to ask questions and specifically instruct it not to make up an answer when it doesn't know (work as a team)- always operate from a plan with embedded status (start and resume enabled)- take lessons learned and fold them back into this work and future work (Operations need to take feedback just like LLM Agents)- Per assignment, task and even at the action level with there might be ambiguity, ask if the LLM Agent has questions and then answer them.

----Workflow Process

Assignments
- the work assignment: * introduction
 * Q&A 
 * refinement
 * scope management and deferments * finalization (no open questions) * testing: unit and integration requirements * Lessons Learned: Operator
- planning
  * implementation plan with status tracking and instructions to update status
  * when to start adding testing: unit and integration treated separately- special operations  * use of tools like git and when allowed  * use of system utilizes and when allowed  * encapsulation of work (git branches)   * final preparation rules (git merge) and when/if allowed  * when to run unit and integration tests- execution
  * loca  * take/update lessons learned: LLM Agent, Operator, Tech stack
Validation and Verification- verify the implementation plan has been completed- verify the tests exists, have good coverage, are meaningful and run successfully- validate the assignment goals have been met
- verify final checks
Finalizing
-  update lessons learned: LLM Agent, Operator, Tech stack
Linear/Raw Notes* if you can't communicate effectively with other people, you will be very limited in your use of an LLM Agent for quality solutions.  - if you hold contempt or lack a logical (or philosophical) approach, you will be limited * there is a difference between "using a tool" and "working with a tool". A collaborative approach to working with an LLM Agent yields (or atleast unlocks) better potential solutions.* have: goals, strategies and a plan* Vibe programming is not Magic. LLM Agents are not Magic. Treating them as such will only lead to costly disappointment.
  - if in an existing code base, ask the LLM to create an LLM Agent-focused README to determine and cache the objectives of the code base (warts and all)
* One Shots are not products or services; they are liabilities.
* Untrained, non-software engineers will most likely only create an unserviceable artifact, which may or may not function and will not be extendable to new future features. Think: broken pre-alpha that no one will want to work on
* Trained software engineers will need to bring their full technology experience (not full stack but) as architecture, design, UI/UX, best practices, scope controls, list of pitfalls and lessons learned and a structured process for defining, refining and then planning the work.
* Learn from mistakes: both your and the LLM Agent(s). Take notes on the problem, the workfounds and the solutions. Prevention is the best solution but fixing it once means it will happen again.  Capture what you didn't work well so the LLM Agent can assist you in best decisions.
* Always discuss the assignment with the LLM Agent:
   * Always insist to your LLM Agent: "if you don't know, don't guess. Ask questions."
   * Always ask your LLM Agent:  "Do you have any questions?" or "Are there any critical questions to address?"
   * Always tell your LLM Agent: "Tell me if I am incorrect" or "Tell me if there is a different/better way"
   * Always confirm: "Are there any follow up questions?"
* Always create an implemenation plan for the LLM Agent to follow:   
   * Ask the LLM Agent to create the plan. Answer any questions it asks
   * Track status on work and be prepared to start a new context and pick up the work where you left off with the same integrity.
* Ask for suggestions for improvements
* Define, stick to and guard your development process from LLM Agent deviation.  It listens but sometimes spawns it's own processes within your rules.  If you don't want it, provide clarity.  LLM Agent do forget some details when delivered in a prompt.
* Governance (aka System prompts) is about process control.
* Lessons Learned are about avoiding past/discovered mistakes proactively
* Prompt Engineering is about effective communication with an LLM Agent. As such, don't assume it will always understand you.
  - LLM Agents with a preprocessing review of your prompt has made this vastly improved but practicing effective communication with an LLM Agent improved overall performance.
* LLM Agent is your pair-programming buddy at the keyboard.
  - it will/should know the tools of your trade
  - it will often track requirements and goals better than you
  - in the correct situation, it is a valuable architectural design consultant.
* Refactoring: unit and integration tests for existing/legacy code are your savory. LLM Agents struggle with refactoring so having these tests verify feature functionality is key to preventing unseen regressions.  That said:
   * if integration tests do not exist, create them (with priority!)
   * If integration test cover for "golden path"/"must always work is less than 95%+, improve them.
   * if the unit test do not exist, create them (secondary priority)
   * If the unit test coverage is less than 80%+, improve them
* Learn from errors in process, coding standards and build mechanisms. Create a list of concerns for the LLM Agent to check anything it thinks is is done. Things like:
  - do we have well formatted code
  - do we have correctly versioned and downloaded libraries  (ie check the framework)
  - are any other dependencies missing or unavailable (ie check the framework)
  - does it build without errors or warnings
  - does it create expected artifacts
  - do all tests pass without errors or warnings
  - do we have the required test coverage: unit and integration
  - do the expected artifacts launch as:
    - log testing:  log file has expected content
    - smoke test: basic cli operations function
    - automated test: repeat of integration testing workflows via REST, gRPT, IPC, etc
  - did we commit the new work and confirm acceptance?
  - clean up the branches after merge
  - check all TODOs, list them for the operator/user and decide which must be done; usually those associated with the implementation plan
* instruct the LLM Agentto do testing over and above the unit and integration testing
* Operator/user to do manual testing
* Operator/user to do regular architectural and design reviews and make corrections
  - especially early on; it's more costly to refactor later
  
Keys:
- System Prompts AKA Guidance: keep a high-level focus
- Cached Information: lessons learned, project-specific do's and don'ts, current status READMEs
- Assignment specifications AKA implementation plan

Suggestions:- utilize Goals, Strategies, Use Cases, Implementation Plans and Workflows to insure quality work- utilize workflows (ie Test Case-type actions) to drive new features or update existing features- use workflows as use cases and then as integration tests- add debugging only feature for your LLM Agent to use
  - start, sleep and shutdown after N seconds
  - logging
  - etc- Use the LLM Agent to access the source code as a database:  * workflows  * data layers: abstractions,responsibilities, security and validation, services, client apis  * source code analysis:      - what does it do and how does it do that
    - architectural questions: is there a better way

## Add to may AGENT's intermediate checks and final checks
* Examine code for type safety for clarity, security and easy of use
* do a git commit after each step and/or phase of work is completed and approved
  - LLM Agent should ask when it notices this opportunity  
* Check for Domain-driven design, Type-Safe Constants, Type-Safe Enum Pattern, Generic Data Access Pattern, Adapter Patterns, 
* check for YAGNI patterns
* check for consolidation of behaviors around:  - workflow management   - API management  - business logic
  - data isolation and abstraction  - user interface orchestration
  - user interface views, panels, dialogs and/or windows
  - specific support
  - general utility* Add a SOLID, GRASP, DRY review at each unit of work
Check for limited use of generics with enums to narrow the code service for very similar work
  
* Human beings proceed with most work based on a series of personal-bias and assumptions. LLM Agents in a new context do not have these biased assumptions.  enabling questions enables the LLM Agent to determine those assumptions from the user via question and answer but this can be very slow. Defining guidelines enables the LLM Agent to determine a framework, apply assumptions within that structure automatically. Mixed with lessons learn feedback loop, those assumptions become a fuller context-awareness;


##
- PERSONALITIES: each LLM Agent model type should be treated like a personality. Some are better for some tasks than others. Some can remember more things at once than others.
  * SOLUTION: find a "personality" which is functional for you and use it for important, mission critical tasks. If you are under a money restriction, delegate smaller and less important tasks to other models.
- SKILLS: the LLM Agent may or may not be away from standards to consider. Additionally, you also may not be aware of standards to apply.
  * SOLUTION: before or in advance of units of work, research (even with the LLM Agent) standards which should be applied, when they are applied and to raise a discussion for any exceptions.
- SKILLS: each LLM Agent has a context. A new context is an untrained assistance. So each time you create a new context, you are starting over, often experiencing the same issues over and over again
  * SOLUTION: keep your context clear of mis interpretations and persisting hallucinations (Ie make corrects in context)
  * SOLUTION: document all "ways of working" as reusable, durable training materials
    - IE this is how I want you to do work always
  * SOLUTION: document designs, goals, features, workflows and implementation plans. Do this in a durable way so it can be leveraged for future work as an enhanced history as needed
    - IE this is how we going to solve this unit of work
- ASSISTANCE: for LLM Agent issues of simple formatting and cycles: 
  * SOLUTION: operator assistance saves time and money
- PROACTIVE QUALITY: namespaces of a similar nature (manager versus mangerS) can confuse the LLM who may be spell checking the operator
  * SOLUTION: use distinct namespaces, especially during refactoring
- INSTRUMENTING: LLM may present Q&A (and thus copy and paste) to solve problems which would be best directly investigated (time and money)
  * SOLUTION: Enable the LLM to answer it's own questions via a well optioned logging system
- REGRESSIONS; LLM Agents will interpret code in various ways which are not always to intentions, leading to poor code choices and misaligned goals (time, money, effort, messy cleanup)
  * SOLUTION: use unit and integration tests to define the purpose, goals and tests for units of work and to break builds when something has been broken
- STABILITY: LLM Agents can generate unit and integration tests (and should) for work. However, they can misinterpreted a defect as "this is how it should work", protecting defects while reporting success:
   * SOLUTION: manually verify the core codes and document the goals of packages and executions units of work
   * SOLUTION: use a "specification" to document new units of work with a description and goals if not Features, Requirements, Constraints, Scope(s) (including not in scope) and examines to go along with an implementation plan.
- PROGRAMMATIC REGRESSIONS: LLM Agents can run with a bad idea and refactor code, implementing defects (time, money, truly messy)
  * SOLUTION: as part of your ways of working, always do incremental units of work which have been tested (both code base and testing must succeed) and then do a repo check in with a meaningful note to identify what that work is about. This provides a meaningful way to roll back if a programmable regressions occurs. Its a good idea to put this as a rule into your "ways of working" and make it required reading and adherence on new LLM Agent Context creation.
- ARCHITECTURE: LLM Agent doesn't come with a sense of architecture, only a sense of solution. This can lead (or not lead) to a design which can not be maintained with time and money.
  * SOLUTION: set specific rules for data boundaries, process boundaries, API boundaries and access boundaries.
   IE use of (low level) docs.go and package_info.jave are useful as safety nets but a (high level) unified view is more useful during solution design operations.  
   
LLM Agent Workflow Artifacts./docs/standards (Guidance, Best Practices and Governance)industrytoolsresourcesteam/group policies and guidanceindividual standardssecuritytesting./docs/architecture ( Architecture / Goals )technologies (ie tech stack)high-level regulator policy by name if not definition (IE SOLID, GRASP, DRY)mid-level standards by name if not definition (IOC, decoupling and isolation, )communications standards (API guidelines, SDK scope, etcUI/UX standards and/or goalsdata and compute layers, scope and contract requirements./docs/wip ( Work In Progress / Plans and Status )todo as backlog - pending work, can be aspirationalfeature-ID as spec for larger units of work - detailed work, moving towards executionplan as ordered work - ordered execution of work./docs/librarydocuments store - usually RAG content, arranged for repeated, rapid and effective use, usuauly hieratically organizedMCP (tools) - additional local tools necessary for this local workSkills - local orchestration of tool use for a larger goalWorkflows - defined process of using LLM Agent, Skills, Tools and other workflows to execute standardize practices such as how to start, execute, verify and complete worklessons-learned: issues, challenges and discoveries for this unit of work specifically, including tools, libraries, models, environments, etc./docs/meta (LLM Agent and Human Operator/User profiles)team - specific to the LLM Agent (model?) and the Human operator/userstrengths, weakness, compensational actions, interaction levelslocal - specific to this projects or work initiative
./docs/productdecisions - what changed from the planned work to deliverychangelogs - specific logs of work completed and where/when (ie git commits and hashes)features - what's been do/added to the product or services (1/3rdmarket facing)getting started - live document of how to get started with key/MVP featuresplaybook - full, live documentation of all goals, configurations, features, API, SDKs, troubleshooting./READMEmd - entry point for LLM Agent; should include rule to review agent-context.md in all directories access as well as the entry points in ./docs/; usually a tree structure with file location and purpose text P.../agent-context.md - purpose and rules for the LLM Agent for this directory
