# Handy Claude Skills

A small collection of Claude skills for everyday dev and writing workflows — clarifying questions before ambiguous work, token-saving manual test runs, LeetCode mentoring, LinkedIn recap posts, and Slack message formatting.

## Install

```
/plugin marketplace add tnikhil-24/handy-claude-skills
/plugin install my-skills@handy-claude-skills
```

That's it — Claude Code will pick up all five skills automatically and invoke them whenever your request matches what they're for.

## What's included

| Skill | Use it for |
|---|---|
| `clarify-first` | Getting Claude to ask focused questions before starting an ambiguous task, instead of guessing. |
| `manual-test-runner` | Keeping test execution in your hands — Claude gives you the exact command to run and waits for your output, instead of running tests itself. |
| `leetcode-mentor` | Working through a coding problem yourself, with Claude guiding via prerequisite concepts rather than handing you the solution. |
| `linkedin-recap-post` | Turning messy notes from a conference/event into a polished LinkedIn post. |
| `message-to-slack` | Cleaning up rough notes into a properly formatted Slack message. |

See [`plugins/my-skills/README.md`](plugins/my-skills/README.md) for exact trigger phrases per skill.

## Updating

```
/plugin marketplace update
```

## License

MIT — see [LICENSE](LICENSE).
