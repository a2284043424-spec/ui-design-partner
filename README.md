# UI Design Partner

**Know what you want a website to do, but don't know what to call it?** Describe what moves, when it starts, or what stays put. This [Agent Skill](https://agentskills.io/) helps you find the term and check that it matches the effect you had in mind.

> **You** · “When I move the mouse over a card, it sort of tips up.”
>
> **Agent** · “If the whole card rises evenly, that's **hover lift**. If the raised edge changes as you move, that's **tilt**. When you move left to right, does the raised edge switch sides?”
>
> **You** · “Actually the card stays still. It's the bright spot that follows me.”
>
> **Agent** · “That's **spotlight hover**. The card stays in place while a patch of light tracks your pointer and fades on exit.”
>
> **You** · “A little smaller. Make it pale amber.”
>
> **Agent** · “A smaller amber glow follows the pointer. The card stays still and the light fades when you leave.”

![The same pointer position produces three different effects on the same illustration. The cards lift, tilt, or light up.](docs/pointer-demo.png)

[Download the skill and demos](https://github.com/a2284043424-spec/ui-design-partner/releases/latest/download/ui-design-partner.zip) · [Browse 68 effects](skills/ui-design-partner/references/effects.md) · [Read the skill](skills/ui-design-partner/SKILL.md)

## Install in Codex

Paste this into Codex with the skill installer available.

```text
$skill-installer install https://github.com/a2284043424-spec/ui-design-partner/tree/main/skills/ui-design-partner
```

For manual installation, unzip the [release](https://github.com/a2284043424-spec/ui-design-partner/releases/latest) and copy the **ui-design-partner** folder to one of the [Codex skill locations](https://developers.openai.com/codex/skills/).

| Use it in | Destination |
| --- | --- |
| A single project | `.agents/skills/ui-design-partner/` in that repository |
| Your personal projects | `~/.agents/skills/ui-design-partner/` under your home directory |

Check that `SKILL.md` sits directly inside the folder. If Codex doesn't pick it up, restart Codex. The skill includes plain text instructions and two self-contained HTML demos. No build or API key is required to try the demos.

## Keep using it in a project

After your first project UI task, the agent offers to add a short rule. You can also ask directly in the target project.

```text
$ui-design-partner Enable this skill for future web UI work in this project.
```

With your consent, the agent adds the [project rule](skills/ui-design-partner/references/project.md) to the project's `AGENTS.md`, preserving existing instructions. Start a new session in that project to load the rule. Each contributor needs the skill available. To opt out, ask the agent to remove the UI Design Partner rule.

Try describing a motion, then send “a little smaller” and “use the same effect on the other pages” as separate turns. The rule tells the agent to consult the skill for each UI turn and skip backend-only tasks. A preview stays a preview until you authorize a project edit. Automatic selection depends on the host.

## What gets a visual review

The [built-in design guide](skills/ui-design-partner/references/art-direction.md) adapts composition, density and motion to the task. A store might lead with product imagery while an operations dashboard keeps comparable values in aligned columns. If a consequential style choice is unresolved, the agent can show two alternatives using the same content. No additional design skill is required.

For UI changes, the agent inspects the rendered page at desktop and phone widths, checks the interaction, fixes issues within scope and looks again. Major redesigns include matching before and after views. If a page cannot be rendered, the agent reports which visuals are still unverified.

## Try it

Start with a description. A project or screenshot is optional when you're looking for a name.

```text
$ui-design-partner I scroll down and a row of filters moves with
the page until it reaches the top. Then it stays there while the
photos keep scrolling. What do I call that?
```

The clue is **when the bar stops moving**. That's a sticky header. If the description fits several effects, the skill asks about one visible difference at a time. It can also combine terms. A row that appears on entering the viewport, one rising card after another, combines a scroll reveal, a stagger, and a fade up.

| What you need | Example prompt |
| --- | --- |
| Find the right words | “I let go halfway between two cards and one slides neatly into place. What is that called?” |
| Compare behavior | “Can you show me the difference between a press and a selection? Keep my project untouched.” |
| Apply an effect | “Add that tilt to the portfolio cards only. Keep the links and mobile layout as they are. Go ahead.” |
| Choose a design | “I'm making a family recipe site. I have no idea what the first screen should show. Help me decide.” |

Confirming the name settles what the effect is. Editing a project depends on what you asked the agent to do. See [how the conversation works](docs/DESIGN.md) and the [glossary](docs/GLOSSARY.md).

## Try the demos offline

Open either file in a browser after extracting the ZIP. The GitHub file links below show the source.

- [Identify a pointer effect](skills/ui-design-partner/assets/identify.html) · Move across any card, drag, or use the position buttons to compare lift, tilt, and spotlight.
- [Compare disclosure behavior](skills/ui-design-partner/assets/compare.html) · Find the two classes that include firing. Switch between one open panel and several to see how the choice affects that task.

## Contributing

Have a better everyday description? Open an issue with the words you used, what triggered the effect, and what happened afterward. For a pull request, add a distinguishing clue to the [index](skills/ui-design-partner/references/effects.md). If you edit a demo, try it at phone and desktop widths with the keyboard and pointer.

## Credits and license

The interaction vocabulary was inspired by [Caiju Zhineng's introductory front-end effects handbook](https://www.xiaohongshu.com/discovery/item/6a66daf30000000001032f1f). The examples, recognition questions, and demos in this project were written for the skill. The interview format draws on [Matt Pocock's skills](https://github.com/mattpocock/skills).

The original visual guidance draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) for browser-based review and [Taste Skill Classics](https://github.com/Leonxlnx/taste-skill-classics) for the relationship between layout, motion and visual density.

This project's original materials are available under the [MIT License](LICENSE). Linked works remain with their respective authors.
