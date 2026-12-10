# engineering-critical-thinking

An agent skill that keeps the human engineer thinking during consequential
technical decisions.

As AI agents get better, their output gets more polished and harder to
question. It becomes easy to slide from delegating the work to quietly
adopting the AI's conclusions as your own. This skill does not make the AI
think harder for you. It changes how the AI works with you, so that after a
decision you can still explain the problem, defend or reject the choice, and
know when to revisit it.

Inspired by Addy Osmani's essay
[Critical thinking when agents do the work](https://x.com/addyosmani/status/2117512471930167377).

## How it works

```
Step 0  Gate by risk
        Low risk (reading code settles it, users can't see the difference,
        easy to undo): the AI just does the work. No questions.
        High risk (consequences land on other people, hard to reverse,
        you will have to defend it): go through the four checkpoints.

Checkpoint 1  When a problem or proposal arrives
        One or two short premise questions, including "what problem is
        this meant to solve?", each with a line of examples to react to.
        You make a guess first. No idea? The AI lists what you would need
        to know, not the answers.

Checkpoint 2  Before the AI recommends anything
        Decisions it made on your behalf, constraints labeled HARD or
        PREFERENCE, numbers labeled counted or estimated, the strongest case
        for YOUR side when you disagree, counterarguments, and what would
        prove the recommendation wrong.

Checkpoint 3  Before you are asked to decide
        A concrete scenario question checks your understanding
        ("after Alice logs into store B, what happens in store A?").
        Wrong answer? Fill in the mechanism first. Then you decide, in your
        own words.

Checkpoint 4  After the decision
        Record the decision, the reason, rejected alternatives, and when to
        revisit it.
```

Say "just give me the answer" to skip the checkpoints for a given request:
you get the recommendation, its reasons, and the key assumptions in one line.

### Compared to grill-style skills

Grill-style skills interview you until a design is complete. This skill is
narrower: it gates by risk and ties a few specific moves to specific moments,
so that the AI exposes its own assumptions and you form a hypothesis before
reading its conclusion.

## Install

With the [skills CLI](https://skills.sh/):

```bash
npx skills add larrylai1993/engineering-critical-thinking
```

The skills CLI needs Node.js 22.20 or later.

As a Claude Code plugin:

```
/plugin marketplace add larrylai1993/engineering-critical-thinking
/plugin install engineering-critical-thinking@engineering-critical-thinking
```

Manually: copy `skills/engineering-critical-thinking/` into
`~/.claude/skills/`.

## Use

The skill triggers on architecture and design discussions, technical
investigations, and decisions whose consequences other people must live with.
It also triggers mid-conversation: when the next step would touch money, data,
schema, permissions, a public contract, or behavior users can see (even if you
just tell the AI to go ahead), when you ask for a recommendation or make a
decision, and when you push back on the current direction. Low-risk requests
stay low-risk: the skill answers them directly. You can also call it directly:

```
/engineering-critical-thinking
```

It replies in your language.

## License

MIT

---

## 中文說明

這是一個 agent skill，用在會影響別人的技術決策上，讓工程師在 AI 協作時保持自己的判斷。

AI 越來越強，產出越來越完整，人就越容易不知不覺把 AI 的結論當成自己的結論。這個 skill 不是要 AI 替你想得更深，而是改變 AI 跟你合作的方式：決定之後，你仍然能自己講清楚問題、為決定辯護或推翻它，也知道什麼情況要重新討論。

做法是先判斷風險。低風險的事 AI 直接做，不問問題；高風險的決策才在四個時間點停下來：問題進來時先問前提、請你先猜；給建議前講清楚它替你做了哪些決定、哪些限制只是偏好、哪些數字是估的；請你決定前用情境題確認你懂；決定後記下理由和重新評估的條件。

靈感來自 Addy Osmani 的文章〈[Critical thinking when agents do the work](https://x.com/addyosmani/status/2117512471930167377)〉。
