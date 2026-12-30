# design-principles

`design-principles` helps your coding agent turn recurring trade-offs into rules you can reuse.

## Install

Run the [Skills CLI](https://skills.sh/docs/cli) in your project:

```sh
npx skills add edxeth/design-principles-skill
```

## Use it

Try one of these prompts:

- "Every new feature in our notes app seems to add another button. Help me decide what deserves a spot on the writing screen. Show me one feature you'd leave out."
- "We keep debating when to ask shoppers to create an account. Draft a rule that puts checkout first. When would you make an exception?"
- "I keep telling you to go ahead on small changes and check with me on bigger ones. Look at my past decisions and draft a rule for when to ask."

The agent checks the proposed rule against past decisions and asks for your approval before recording it.

## Related skills

You can use [`project-goals`](https://github.com/edxeth/project-goals-skill) and [`empirical-research`](https://github.com/edxeth/empirical-research-skill) separately.

[Lauren Tan's proposal](https://x.com/poteto/status/2137630422595231887) and [frankchu91's community implementation](https://github.com/frankchu91/elemental-agent-skills/blob/0f5c49a581be891b50426ff5b3d81a0001ae62b2/skills/design-principles/SKILL.md) inspired this skill.

[Skill instructions](skills/design-principles/SKILL.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)
