# 曖昧關係｜該不該告白？

<img src="assets/icon.svg" alt="Heart icon" width="40" align="right">

**A game-theory-inspired AI skill for navigating situationships and deciding whether to confess, wait, or walk away.**

以賽局理論為框架，將曖昧關係中的不確定性、被拒絕的代價及等待的價值，轉化為清晰、尊重雙方意願的決策建議。

## 這是甚麼？ | Introduction

兩個人即使都有好感，也可能因為害怕被拒絕而一直等待對方先開口。這個技能將這類協調困境（coordination failure）拆解成可理解的問題，協助你比較三個選項：**開口、繼續觀察、退一步**。

Rather than claiming to read someone else's mind, this skill helps you reason about your own choices under uncertainty. It separates observed behaviour from assumptions, weighs the costs of waiting and rejection, and suggests a practical, low-pressure next step.

## 核心功能 | Features

| 功能 | What it helps you decide |
| --- | --- |
| 誰先開口？ | Understand why mutual interest can still lead to a stalemate. |
| 需要多少把握？ | Compare the potential benefit of commitment with the cost of rejection. |
| 忽冷忽熱 | Distinguish concrete actions from ambiguous signals. |
| 何時問清楚？ | Decide whether waiting is likely to reveal useful information. |
| 雙向揭示 | Understand the idea of voluntary mutual matching and its limitations. |
| 自然開場白 | Draft respectful messages that allow the other person to decline freely. |

## 理論框架 | Decision framework

The skill adapts theoretical models described in Ethan Bilderbeek's situationships manuscript, including coordination games, Bayesian persuasion, optimal stopping and mutual disclosure.

One illustrative model compares the expected gain from expressing interest against maintaining the status quo:

$$
\Delta U = p\theta - (1-p)\rho
$$

The break-even confidence threshold is:

$$
p^* = \frac{\rho}{\theta+\rho}
$$

- $p$: your subjective belief that the other person would also choose commitment.
- $\theta$: the additional benefit of mutual commitment.
- $\rho$: the cost of expressing interest without reciprocation.

For illustration only, if the benefit is held at 6 units:

| Rejection cost | Break-even confidence |
| ---: | ---: |
| 3 | 33.3% |
| 6 | 50% |
| 9 | 60% |

**These are decision thresholds, not predicted probabilities of a successful confession.** The skill does not convert reply speeds, emojis or message counts into romantic-interest scores.

```mermaid
flowchart TD
    A["What do you want?"] --> B["Separate observations from assumptions"]
    B --> C{"Has the other person declined or requested space?"}
    C -->|Yes| D["Respect the boundary"]
    C -->|No| E["Compare speaking up, waiting and stepping back"]
    E --> F["Choose a respectful next step"]
```

## 安裝 | Installation

Clone the repository:

```bash
git clone https://github.com/throwingogo-hub/confession-decision.git
```

For an agent that supports the Agent Skills format, place the entire `confession-decision` directory in its skill discovery location. For example, a local Codex installation that discovers personal skills from `~/.agents/skills/` can use:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/throwingogo-hub/confession-decision.git ~/.agents/skills/confession-decision
```

Use one of the clone commands, not both, unless you deliberately want two copies. For ChatGPT, download the repository as a ZIP and import the skill if your interface supports skill uploads. Availability and import steps depend on the host and account.

The skill itself is Markdown-based and does not require a separate server, API key or package installation.

## 使用示例 | Example prompts

```text
$confession-decision 我和對方曖昧了一個月，應該主動告白嗎？

對方有時很主動，有時又很冷淡。我應該繼續等嗎？

我想確認關係，但不想給對方壓力。幫我想一句自然的開場白。

Explain the game theory behind situationships and the confession threshold.
```

The default response is a compact Traditional Chinese decision card with a concrete recommendation, key known and unknown facts, a next step, and suggested wording. Where appropriate, it includes a small table of observed statistics or illustrative model calculations.

## 私隱與界線 | Privacy and boundaries

The skill instructs the assistant to start each new analysis from scratch and use only information voluntarily supplied for that analysis, rather than searching previous chats or personal memories. This is a behavioural instruction, not a technical guarantee about the host's storage or privacy settings.

It does not contact other people, collect secret matching responses, manufacture evidence of romantic interest, or encourage pressure after rejection. Silence is not consent, and explicit boundaries take precedence over every model.

## 檔案結構 | Repository structure

```text
confession-decision/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    └── icon.svg
```

## 理論來源 | References

- Ethan Bilderbeek, [*On Coordination Failure in Undefined Bilateral Relationships: Global Games, Bayesian Persuasion, Free-Boundary Problems, and a Mechanism for the Resolution of Situationships*](https://www.instagram.com/p/De7wnuvEduh/?img_index=2) — seven-page manuscript cited by the skill.
- [Chinese-language discussion](https://www.instagram.com/p/Dg3SadkkzTC/) — supplementary background.

The manuscript is treated as a theoretical exploration; its peer-review status and empirical predictive accuracy have not been established by this project. This skill is an independent practical adaptation, not an official implementation or endorsement.

---

**You cannot calculate another person's feelings. You can make a more considered decision about your own next step.**
