# design-principles

`design-principles` helps your coding agent turn recurring trade-offs into rules you can reuse.

## Install

Run the [Skills CLI](https://skills.sh/docs/cli) in your project:

```sh
npx skills add edxeth/design-principles-skill
```

## Use it

Ask your agent:

> We keep debating partial imports. Draft a rule we can use next time.

One possible rule: "Stop the import if a missing row affects a balance. For a preview, show the valid rows and list the errors."

The agent checks the rule against past decisions and asks for your approval before it records the rule.

## Related skills

You can use [`project-goals`](https://github.com/edxeth/project-goals-skill) and [`empirical-research`](https://github.com/edxeth/empirical-research-skill) separately.

[Lauren Tan's proposal](https://x.com/poteto/status/2137630422595231887) and [frankchu91's community implementation](https://github.com/frankchu91/elemental-agent-skills/blob/0f5c49a581be891b50426ff5b3d81a0001ae62b2/skills/design-principles/SKILL.md) inspired this skill.

[Skill instructions](skills/design-principles/SKILL.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)
