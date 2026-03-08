# Cursor Practical Guide

## An introduction to agentic coding for designers

By Alex Vong

Create. Share. Inspire.

---

## Agenda

- **Vibe Coding vs Spec-Driven AI Development:** When working with AI coding agents, there are two common approaches.
- **Mental Model Shift:** What is a coding agent?
- **AGENTS.md & Agent Skills:** The difference between these files.
- **Cursor Environment Setup:** First steps to setting up your environment.
- **Context Management:** The importance of context engineering.
- **MCP Servers:** What MCP servers and connectors are.
- **Common Mistakes:** Avoid these common mistakes with agentic coding.

---

## Goal of This Session

This session sets the foundation for working effectively in Cursor.

You’ll configure your environment, install Agent Skills, and build a clear mental model for how LLM context works so you can control the agent instead of reacting to it.

These fundamentals apply to all AI coding agents.

---

## Vibe Coding vs Spec-Driven AI Development

### Vibe Coding

- Fast for prototypes
- Prompt-driven and experimental
- Can become messy at scale

### Spec-Driven AI Development

- Apply design thinking to the system
- Establish architecture first
- AI implements the specification

---

## Spec-Driven AI Workflow

Instead of asking the AI how to build something, you define what the system should do first.

1. Define requirements: Goals, constraints, and behaviour.
2. Review the design: AI proposes the architecture.
3. Generate implementation: AI builds from the specification.

**Specifications -> Intent**

---

## Benefits for Designers

Spec-Driven Development aligns closely with how designers already work.

- Define product requirements
- Clarify what a product should do and why
- Think in systems
- Document constraints
- Define accessibility rules and content guidelines
- Review before implementation

---

## Mental Model Shift

ChatGPT and Claude think broadly. Cursor builds precisely, operating inside your repo and guided by architecture and real file context.

- Use ChatGPT/Claude to create broader documents and do deep research
- Use Cursor to develop applications shaped by your project files

---

## AGENTS.md & Agent Skills

**AGENTS.md**

Defines how Cursor operates in your project, aligning it to your standards instead of assumptions.

**Agent Skills**

Reusable capabilities that define your agent’s persona, shaping how it thinks, acts, and contributes within your development workflow.

`AGENTS.md -> Rules`  
`Agent Skills -> Capabilities`

---

## An Environment for Success

Initialize Git, define scope, and prepare your agent’s environment so outputs reflect your architecture, not just your prompt.

- Install the Agent Skills you plan to use
- Create a `docs/` folder to house your PRD and supporting context
- Add an AGENTS.md file to guide agent behavior

---

## Context Management

Context is the LLM’s working memory: the accumulated conversation, instructions, and rules that shape its persona and behaviour. Because memory isn’t unlimited, it must be managed intentionally.

**As sessions grow, performance degrades and your agent will:**

- Forget earlier information
- Dilute important information (context dilution)
- Repeat mistakes or hallucinate (context poisoning)

---

## Context Dilution

This happens when a conversation gets long and noisy. Important instructions are still technically “in” the context window, but they’re buried among irrelevant tokens.

Result: the model pays less attention to what matters.

**This is a signal-to-noise problem.**

---

## Context Poisoning

This happens when incorrect, conflicting, or misleading information enters the context and starts influencing outputs.

**This is corrupted memory, not just noisy memory anymore.**

---

## Start a New Conversation When:

- You're moving to a different task or feature
- You've completed a complex logical workflow
- The agent seems confused
- It keeps repeating the same mistake

**Important: New conversations are blank states.**

Context management matters because you occasionally need to re-onboard the agent, giving it the most relevant information so it can continue the work effectively.

---

## Continue the Conversation When:

- You're iterating on the same feature
- The agent needs earlier conversational context
- You're debugging something it just built
- You are refining or improving existing conversational outputs

---

## MCP Servers & Connectors

**MCP Servers**

Expose external tools and APIs the AI can interact with, allowing it to perform structured actions beyond the editor.

**Connectors**

Provide access to external knowledge sources — giving the AI additional information and context from other platforms.

`MCP Servers -> Tools AI can use`  
`Connectors -> Information AI can read`

---

## Common Mistakes

- **Treating coding agents like ChatGPT:** Over-prompting instead of managing context and project structure.
- **Prioritizing prompt engineering over context engineering:** Bigger context windows mean the real skill is shaping memory, constraints, and architecture.
- **Not defining architecture upfront:** AI influences how you build, but you should be shaping how AI builds.
- **Accepting output without review:** Always use your own judgement. AI will make mistakes.

---

## Live Demo

1. Prompting your first PRD and building out your development plans
2. Setting up your project and Cursor environment from scratch
3. Installing your Agent Skills and creating an AGENTS.md
4. Generating your foundation and development style guide
5. Running npm commands
6. Using Cursor's visual editor
7. Connecting to a local Figma MCP server
8. Managing version history and branching with Git

---

## Resources

- [Context Engineering explained](https://www.tiktok.com/@kodekloud/video/7608942736569322763)
- [Spec Driven AI Development](https://www.youtube.com/watch?v=mViFYTwWvcM)
- [Agent Skills Explained](https://agentskills.io/home)
- [Agent Skills Repository](https://skills.sh/)
- [Accessibility Skill](https://skills.sh/addyosmani/web-quality-skills/accessibility)
- [Frontend Design Skill](https://skills.sh/anthropics/skills/frontend-design)
- [UX-Writing Skill](https://skills.sh/content-designer/ux-writing-skill/ux-writing)
- [Responsive Design Skill](https://skills.sh/wshobson/agents/responsive-design)
- [Design System Patterns Skill](https://skills.sh/wshobson/agents/design-system-patterns)
- [Agents.md Explained](https://agents.md/)
- [Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/)
- [MCP Explained](https://modelcontextprotocol.io/docs/getting-started/intro)
