# human-language

让AGENT在session交互中也说人话！！

A Claude Code skill: replies in plain, short, human language, using only words that already exist in your repo or in everyday speech. No coined terms, metaphors or nicknames.

**Measured effect** (A/B test, 2 real tasks, fresh agents with and without the skill): with the skill, replies were about 35% shorter and had no invented wording. Without it, agents coined terms such as "IR as the spine". Details: [evals/](evals/).

## Install

```sh
git clone https://github.com/fengye2023work-tech/human-language-skill ~/.claude/skills/human-language
```

Claude Code loads it in new sessions.
