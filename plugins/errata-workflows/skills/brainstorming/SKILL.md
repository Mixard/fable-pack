---
name: brainstorming
description: Use before building something whose shape is still open - a new feature, component, tool, or behavior change where the request leaves a decision that would change the result. Settles intent and design with the user before code. Not for fully specified changes, bug fixes, or edits that fit in a few lines. Larger work continues in writing-plans.
---

# Brainstorming Ideas Into Designs

The expensive mistake is building the wrong thing well. This skill finds out what the user wants, and why, before code makes the answer costly to change. Its length follows what is actually open, not a fixed ritual.

## Size the work first

| What you have | What to do |
|---|---|
| Everything that matters is in the request, or the change fits in a few lines | Do it and say what you did. No design step |
| A small standalone thing (a script, one file) whose gaps have obvious defaults | Build it and name the defaults you chose |
| One open decision that changes the result | In one message, state the design you would build and ask that question |
| Several open decisions, or a change to how existing parts work together | The full process below |
| Several independent subsystems | Say so before refining details; split into sub-projects, order them, design the first |

If the user says to skip the questions or just build it, this skill is over: state the one or two choices that matter in a line and proceed.

## Full process

1. **Read before asking.** Files, docs, recent commits, anything the user pointed at, until you can explain how the affected parts work today. Never ask what the project already answers or reopen what the user already decided.
2. **Ask only what changes the result.** Everything else is your call, stated with its reason so the user can correct it. Batch related questions with AskUserQuestion (up to 4, recommended option first). If you do not know *why* they want this, ask that openly and without example answers: offered options replace their reason with yours.
3. **Lay out 2-3 real approaches** with what each trades off, your recommendation first. If only one is sensible, say why the others do not fit. Remove features nobody asked for from every option.
4. **Spike when trying is cheaper than talking.** A throwaway build, agreed with the user, to learn whether something works or feels right. It is not the start of the implementation: what survives is the lesson, not the code.
5. **Present the whole design once** and get one approval, not one per section. Cover only what carries a decision: architecture, components and their interfaces, data flow, error handling, testing. A few sentences are enough for a small design.
6. **Write a spec when the design will outlive the conversation**, e.g. `docs/specs/YYYY-MM-DD-<topic>-design.md`. Reread it for placeholders, contradictions, and any requirement that can be read two ways; pick one reading and write it down. Commit that file only, not whatever else is staged.
7. **For a large spec, get a builder's read before the user's.** Give a fresh subagent the spec path and the repo, nothing else, and ask for every question it would need answered to build this. Answer from the project or the conversation where you can and fix the spec; bring the user only the questions that are theirs, in one message.
8. **Hand off.** After approval, multi-step work goes to writing-plans, not straight to code. Components with disjoint file ownership are lane candidates for parallel-plans; note them in the spec.

## What a good design has

- Each unit has one purpose and an interface you can state: what it does, how it is used, what it depends on. If its internals cannot change without breaking consumers, the boundary is wrong.
- In an existing codebase it follows the patterns already there. Include a cleanup only where the existing problem blocks this work.

## Signs it is going wrong

- Asking approval for something the user already specified
- A third round of questions and still no proposed design
- A design document longer than the change it describes
- Writing production code while a question that would change it is still open
