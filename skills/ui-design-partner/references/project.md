# Project setup

## When to offer

After finishing the first UI task in an actual project, deliver the result first. Check project instructions and available conversation history. If the project has no equivalent rule and the person has neither been asked nor declined, add one short invitation.

> Use UI Design Partner for future web UI work here, including follow-ups like “a bit softer”? If you agree, I'll add one rule to this project's `AGENTS.md`.

Skip standalone lookups, isolated previews, read-only requests and conversations outside a project. A refusal or no reply leaves files alone. Keep no separate record of the offer. A direct request to enable the skill or a yes to this invitation is sufficient. Approval of a design decision only answers that decision.

## How to enable

1. Locate the target project root. Read its existing `AGENTS.md` and applicable overrides. If the project is ambiguous, a rule conflicts, or an override would hide the change, explain the effect and resolve the target with the person. Keep the change in the authorized project. Leave global settings alone.
2. Keep an equivalent rule if present. Otherwise append the text inside the fence as a separate paragraph in the root `AGENTS.md`. Create the file only if missing. Preserve existing instructions, other edits and line endings. Use the project's language.

```markdown
<!-- ui-design-partner:start -->
For every turn about this project's web UI, including interaction names, design, visual review and edits, first use $ui-design-partner and open its SKILL.md. Include short UI follow-ups like “a bit softer” or “do that on the other pages.” If already read on a prior turn, reopen at least section 1 this turn before responding. Preserve settled behavior and constraints. Keep previews separate from project edits. Scope new pages to the current request. Skip unrelated work and backend-only tasks. If the skill is unavailable, say so briefly and continue helping.
<!-- ui-design-partner:end -->
```

3. Read the diff. Verify that previous instructions remain intact and only one rule exists. Report the location. The host may need a new session in the project to pick up the rule. A rule guides selection and cannot guarantee a visible invocation on every turn.

When asked to disable, remove only the intact marked block added by this skill. Preserve other instructions. Resolve incomplete markers or user additions inside the block before removal. Explicit invocation remains available.
