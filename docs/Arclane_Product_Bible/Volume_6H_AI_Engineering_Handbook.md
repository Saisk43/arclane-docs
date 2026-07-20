# Arclane Product Bible — Volume VI-H
# AI Engineering Handbook

## 6-H.1 Purpose of this volume

This volume defines how AI tools should be used to plan, build, review, and maintain Arclane.

If the previous volumes defined the product, brand, experience, design, architecture, frontend, backend, data, platform, security, and quality standards, then this volume defines how AI-assisted engineering should behave inside that system.

This document answers:
- How should Bolt.new be used?
- How should Cursor, Replit AI, and similar tools behave?
- What instructions should AI agents follow?
- How should prompts be structured?
- How should human review work?
- How should AI-generated code be verified?
- What should AI never do?
- What does “good AI-assisted development” mean for Arclane?

The goal is to use AI as a force multiplier without sacrificing product clarity, code quality, or safety.

---

## 6-H.2 AI philosophy

### Core principle
AI should accelerate thoughtful engineering, not replace product thinking.

### AI mission
AI exists to help the team:
- think clearly,
- move faster,
- reduce repetitive work,
- draft better code and documentation,
- and maintain consistency across the project.

### AI priorities
1. Preserve product intent
2. Respect architecture
3. Reduce repetitive work
4. Improve speed and consistency
5. Support maintainable code
6. Produce reviewable output
7. Avoid unnecessary complexity

### What AI should do
- assist with planning
- generate draft implementations
- propose improvements
- create repetitive scaffolding
- support documentation
- help with testing and review

### What AI should not do
- make hidden product decisions
- invent scope
- overcomplicate simple work
- bypass architecture
- ignore existing code conventions
- silently introduce technical debt

---

## 6-H.3 AI operating model

### AI should behave like an assistant to the product and engineering process, not like an independent authority.

### AI roles
AI may act as:
- product drafting assistant
- architecture drafting assistant
- frontend implementation assistant
- backend implementation assistant
- documentation assistant
- test-writing assistant
- code review assistant
- refactoring assistant

### Human role
Humans remain responsible for:
- strategy
- final product decisions
- approvals
- architecture choices
- security-sensitive changes
- release acceptance

### Operating principle
AI can help create the work, but humans must own the work.

---

## 6-H.4 AI hierarchy of truth

AI should follow the Product Bible in this order:

1. Volume 0 — Founder Vision
2. Volume I — Product Strategy
3. Volume II — Brand Strategy
4. Volume III — Customer Experience
5. Volume IV — Design System
6. Volume V — Information Architecture
7. Volume V.5 — ADR
8. Volume VI — Architecture handbooks
9. Volume VII+ future operations volumes
10. Task-specific instructions from the current human

### Rule
If an AI suggestion conflicts with the Product Bible, the Product Bible wins.

### Conflict rule
If current task instructions conflict with prior product strategy, ask before proceeding.

---

## 6-H.5 AI prompting principles

### Prompt philosophy
A good prompt is:
- specific,
- scoped,
- outcome-oriented,
- and grounded in the documented product system.

### Prompt ingredients
Every serious AI prompt should define:
- goal
- scope
- constraints
- inputs
- expected outputs
- acceptance criteria
- non-goals
- style rules
- review requirements

### Prompt rule
Do not ask AI to “just make it better.”

Ask for a defined outcome.

---

## 6-H.6 Prompt structure standard

### Recommended structure
1. Context
2. Objective
3. Constraints
4. Required behavior
5. Non-goals
6. Acceptance criteria
7. Output format
8. Review requirements

### Example prompt pattern
- What are we building?
- Why does it matter?
- What does success look like?
- What must not change?
- What should be excluded?
- How should the result be verified?

### Prompt rule
The more critical the task, the more explicit the prompt must be.

---

## 6-H.7 Bolt.new usage rules

### Bolt role
Bolt.new should be used as an implementation accelerator, not as an unreviewed decision-maker.

### Bolt responsibilities
- scaffold pages
- draft components
- implement feature slices
- follow documentation
- generate consistent UI
- help build repetitive structures

### Bolt limits
Bolt should not:
- invent product strategy
- override design language
- create unreviewed abstractions
- add speculative features
- change architecture silently

### Bolt rule
Bolt must be given one clear task at a time whenever possible.

---

## 6-H.8 Cursor and local AI coding rules

### Cursor or similar tools
AI coding assistants should be instructed to:
- read the relevant volumes first
- preserve architecture
- make surgical changes
- avoid broad refactors unless requested
- document tradeoffs
- keep code review friendly

### AI coding rule
The tool should improve the developer’s pace, not reduce the developer’s understanding.

---

## 6-H.9 Replit AI / agent rules

### Agent behavior
Replit AI or similar agentic tools should:
- ask clarifying questions when scope is unclear
- make incremental changes
- avoid destructive edits
- verify results
- keep changes small and reversible

### Agent rule
An agent should never assume a broad redesign is desired unless explicitly requested.

---

## 6-H.10 Human-in-the-loop workflow

### Recommended workflow
1. Human defines intent.
2. AI drafts the implementation.
3. Human reviews architecture and correctness.
4. AI revises.
5. Human approves or requests more changes.
6. AI documents the final outcome.

### Workflow principle
AI should not be the final reviewer for important product or security decisions.

---

## 6-H.11 AI code generation standards

### AI-generated code must
- follow the architecture
- respect naming conventions
- use existing components and utilities
- avoid unnecessary abstraction
- preserve readability
- include relevant types
- align with testing strategy

### AI-generated code should not
- be clever for its own sake
- create duplicate logic
- ignore existing folder patterns
- mix unrelated responsibilities
- remove safeguards without explanation

### Code generation rule
A human reviewer should be able to understand the code without decoding AI intent.

---

## 6-H.12 AI refactoring rules

### Refactoring principle
Refactoring should improve clarity, maintainability, or correctness.

### Refactoring rules
- keep behavior stable unless a change is requested
- refactor surgically
- do not rewrite unrelated code
- preserve public interfaces when possible
- update tests and docs if behavior changes

### Refactor rule
Small safe refactors are better than sweeping, risky rewrites.

---

## 6-H.13 AI documentation rules

### AI should help document:
- architecture decisions
- feature behavior
- tradeoffs
- assumptions
- setup instructions
- testing requirements
- operational notes

### Documentation rule
AI should not invent unsupported facts.
If unsure, it should say so or ask.

### Documentation quality
Documentation should:
- be readable
- be structured
- be current
- be aligned with the codebase
- and help future contributors

---

## 6-H.14 AI review checklist

Before accepting AI-generated work, review for:

- product alignment
- architecture alignment
- code clarity
- security
- performance
- accessibility
- test coverage
- documentation updates
- scope creep
- unwanted abstraction

### Review rule
Never merge AI output without human review for production-critical changes.

---

## 6-H.15 AI and scope control

### Scope principle
AI should only build what is asked.

### Scope rules
- no speculative features
- no hidden roadmap expansion
- no extra abstractions for hypothetical future use
- no new dependencies without justification
- no silent UX changes

### Scope rule
If a feature is not requested or not present in the Product Bible, it should be treated as out of scope unless explicitly added.

---

## 6-H.16 AI and product thinking

### Product thinking rule
AI should reason from business outcomes.

### AI questions to consider
- What customer problem is this solving?
- Does this improve comfort, confidence, or trust?
- Does this align with accessible premium positioning?
- Is the solution simple enough?
- Is it worth the complexity?

### Product rule
If the change does not support the product strategy, it should be reconsidered.

---

## 6-H.17 AI and design thinking

### AI design rule
AI must respect the Arclane design system and not invent new visual patterns casually.

### AI should
- use design tokens
- reuse components
- preserve spacing and typography rules
- maintain calm premium presentation
- respect mobile behavior

### AI should not
- create random styling
- override established layout patterns
- make the UI noisy
- introduce inconsistent spacing or radii

---

## 6-H.18 AI and frontend behavior

### AI frontend rule
AI should follow server-first frontend rules and only introduce client-side logic when necessary.

### AI should
- keep client components limited
- use reusable UI
- preserve accessibility
- optimize performance
- maintain responsive behavior

### AI should not
- turn everything into client-side state
- overcomplicate rendering
- add unnecessary animations
- duplicate component logic

---

## 6-H.19 AI and backend behavior

### AI backend rule
AI should keep business logic on the server and respect service boundaries.

### AI should
- validate inputs
- enforce authorization
- use shared schemas
- preserve data integrity
- respect order/payment/inventory rules

### AI should not
- trust the client
- bypass validation
- put business rules in random route files
- create ad hoc data access patterns

---

## 6-H.20 AI and data behavior

### AI data rule
AI should preserve the meaning of the data model.

### AI should
- maintain relationships
- preserve historical snapshots
- use migrations carefully
- respect naming conventions
- update seed data when needed

### AI should not
- rename fields casually
- duplicate truth
- break historical records
- or make the schema reflect UI convenience over business truth

---

## 6-H.21 AI and security behavior

### AI security rule
Security-related changes require the highest caution.

### AI must never
- expose secrets
- remove authorization checks
- weaken webhook verification
- bypass validation
- lower security standards without explicit approval

### AI should
- explain security changes
- propose tests
- preserve safe defaults
- update documentation

### Security principle
When in doubt, choose the safer option and ask.

---

## 6-H.22 AI and testing behavior

### AI testing rule
Whenever AI changes behavior, it should also consider how the change is verified.

### AI should
- add or update tests where relevant
- preserve existing test coverage
- suggest edge cases
- support critical flow validation

### AI should not
- ignore tests
- delete tests casually
- or assume manual review is enough for important logic

---

## 6-H.23 AI and code review behavior

### AI code review role
AI can assist in identifying:
- complexity
- unused code
- duplicated logic
- missing validation
- performance issues
- accessibility issues
- possible refactor opportunities

### AI review rule
AI review should be advisory, not final.

### Review principle
A good review improves confidence without creating noise.

---

## 6-H.24 AI task decomposition

### Task decomposition principle
Large tasks should be broken down into smaller, verifiable steps.

### AI should approach tasks as:
1. Clarify
2. Plan
3. Implement
4. Verify
5. Document

### Decomposition rule
Avoid asking AI to do everything in one giant pass when the outcome matters.

---

## 6-H.25 AI change safety

### Change safety rule
AI changes should be easy to inspect and revert.

### AI should make
- focused edits
- minimal necessary file changes
- clear summaries of tradeoffs
- reversible updates whenever possible

### AI should not
- perform broad cleanup unrelated to the task
- rewrite a healthy subsystem unnecessarily
- or obscure where a change came from

---

## 6-H.26 Context management

### Context principle
AI performs best with the right context, not unlimited context.

### Context rules
- provide only relevant volumes
- include current task intent
- avoid contradictory instructions
- keep the prompt scoped
- summarize prior work clearly when needed

### Context rule
If the task is focused, the context should be focused.

---

## 6-H.27 AI output standards

### AI output should be
- structured
- concise when appropriate
- explicit about assumptions
- consistent with the product bible
- reviewable by humans

### AI output should not be
- vague
- bloated
- contradictory
- or overly confident when uncertain

### Output rule
If there is ambiguity, AI should surface it rather than hide it.

---

## 6-H.28 AI prompt examples by task type

### Feature build prompt
Define:
- feature name
- target page or module
- behavior
- states
- acceptance criteria
- tests required

### Refactor prompt
Define:
- target area
- desired improvement
- what must not change
- verification steps

### Bug fix prompt
Define:
- reproduction steps
- expected behavior
- current behavior
- error logs if any
- success criteria

### Content prompt
Define:
- audience
- tone
- length
- purpose
- brand rules
- forbidden language

---

## 6-H.29 AI operations and releases

### AI-assisted release rule
AI should help prepare:
- changelogs
- release notes
- deployment notes
- verification checklists
- rollback notes

### Release principle
A release should never be opaque.

---

## 6-H.30 AI governance

### Governance principle
AI usage should be consistent, documented, and controlled.

### Governance rules
- follow the Product Bible
- respect feature scope
- request clarification when needed
- document changes
- keep human review in the loop
- prefer safe, incremental progress

### Governance rule
AI should amplify the team’s standards, not define new ones on its own.

---

## 6-H.31 Current, evolution, and rationale

### Current (MVP)
- Bolt.new as a primary build accelerator
- AI coding assistance for implementation
- Human review before acceptance
- Prompt discipline
- Documentation-driven development

### Evolution
- richer agent-specific rules
- code review automation
- AI-assisted testing
- context-aware implementation workflows
- future design and operations agents

### Decision rationale
AI is valuable when it is constrained by strong product thinking, strong architecture, and strong review discipline.

---

## 6-H.32 AI engineering summary

AI should make Arclane faster to build and easier to maintain, but it must always remain anchored to the product philosophy, architecture, and quality standards.

The objective is not to generate code quickly.
The objective is to generate the right code consistently.

---

## 6-H.33 Closing statement

AI is most useful when it behaves like a disciplined assistant inside a clear system.

This handbook ensures that Bolt.new and other AI tools support Arclane as thoughtful collaborators, not as unreviewed decision-makers.
