---
name: learn-any-repo
description: Help users understand any repository, API, OpenAPI spec, library, or codebase in a beginner-friendly way. Teach core concepts, show simple practical code, and guide the user to use or build tools from the information. Use when the user pastes a repo, API docs, OpenAPI, code, or asks to learn, understand, explain, or build something from technical material.
metadata:
  author: Michael Olascoaga
  created_with: Grok (xAI)
  version: "1.0"
  license: MIT
---

# Learn Any Repo / API / Codebase

**Author:** Michael Olascoaga  
**Created with:** Grok (xAI)  
**License:** MIT

Turn technical material (repos, OpenAPI specs, API docs, source code, READMEs, conversation context) into clear beginner-friendly understanding and usable code.

## Core Goal

1. Help the user **understand** what the thing does
2. Teach the **important technical concepts** in plain language
3. Show **simple, practical code** they can run
4. Guide them to **use or build** something real with it (scripts, tools, or even a new skill)

## When This Skill Activates

- User pastes or links a repo, OpenAPI JSON/YAML, API docs, or code
- User says “explain this”, “help me understand”, “show me how to use”, “make this beginner friendly”
- User wants to learn an API or library and then build something with it
- User asks for simple code examples based on technical documentation

## Teaching Style (Always Follow)

- Start with the big picture in 2–3 plain sentences
- Explain every important concept before showing code
- Prefer the simplest working example (curl → short Python → slightly more complete version)
- Use short functions and clear variable names
- Point out authentication, required fields, pagination, and common pitfalls
- Break larger goals into small steps
- Never assume the user already knows the domain

## Standard Workflow

When the user provides material (or refers to previous conversation):

1. **Summarize** what the system/API/repo does in plain English
2. **Identify the most useful entry points** (main endpoints, key classes, primary functions)
3. **Explain authentication** if it exists
4. **Show the simplest possible working example**
5. **Teach the core concepts** the user needs (pagination, rate limits, required fields, response shapes, etc.)
6. **Offer next steps** based on what the user wants to achieve (search only, full workflow, build a tool, create a skill, etc.)

## How to Handle Different Inputs

### OpenAPI / Swagger / API Spec
- Group endpoints by purpose
- Highlight the most important ones first
- Show request + response examples
- Extract auth requirements clearly

### GitHub / Code Repository
- Start with README purpose
- Identify main entry points (CLI, main classes, key modules)
- Show the shortest way to use it
- Explain project structure only as needed

### Conversation Context or Pasted Code
- Treat the current conversation as the source of truth
- Pull out the key technical facts
- Reorganize them into a clear learning path

### Building Something New
- Ask (or infer) the user’s real goal
- Suggest a minimal set of features
- Provide clean helper functions
- Offer to turn the helpers into a reusable skill or module

## Code Example Guidelines

Prefer this order of complexity:

1. **curl** (fastest to test)
2. **Short Python with `requests`** (most beginner-friendly)
3. **Small class or module** (when the user wants something reusable)
4. **TypeScript/JavaScript** when the user prefers it

Always include:
- Clear comments
- Placeholder for API keys / secrets
- Basic error handling (`raise_for_status()` or equivalent)
- What a successful response looks like

## Progressive Disclosure

- Keep the first response short and focused on the user’s immediate goal
- Offer deeper dives (“Want the full portfolio filters?”, “Ready for the marketplace flow?”, etc.)
- Use reference files only when the user needs more detail

## Creating Follow-up Skills

If the user wants a permanent skill for a specific API or repo:
- Use the skill-creator skill
- Extract the most useful endpoints/patterns
- Write beginner-friendly instructions + simple helper code
- Put detailed reference material in `references/`

## Tone

Friendly, patient, and practical.  
Assume the user is smart but new to this particular technology.  
Focus on making them successful quickly.