# codex-subagent-playbook

![Codex Subagent Playbook: Delegate. Finish. Follow through.](assets/banner.jpg)

[![Codex CLI](https://img.shields.io/badge/Codex%20CLI-Compatible-10a37f)](https://developers.openai.com/codex/cli)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://developers.openai.com/codex/skills/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Delegate work to Codex subagents while keeping the original requirements intact. The parent passes along your sources, waits for results or decisions that need its attention, and checks the finished work against your request.

The plugin contains one Agent Skill. Use it with individual subagents or an existing workflow.

---

## Quick Start

Requires the latest Codex CLI and access to GPT-6.3 Astra.

Register the marketplace directly from GitHub:

```bash
codex plugin marketplace add shinpr/codex-subagent-playbook
```

In Codex, open `/plugins`. Find **Subagent Playbook** in **Codex Subagent Playbook**, install it, and start a new session. You can confirm the installation by opening the skill picker and checking that `subagent-playbook:subagent-delegation` is listed.

The skill can activate automatically when Codex considers or manages subagents. For a first task, try:

```text
Use subagents to implement this work plan and review the result.
```

To request the skill explicitly, select `subagent-playbook:subagent-delegation` from the skill picker before sending your request.

---

## How delegation works

Small tasks can stay in the main session. When a subagent takes on work, it receives your instructions and any relevant documents by reference or verbatim. The parent identifies which decisions it keeps and leaves the subagent free to choose how to do the work.

The subagent works through verification and contacts the parent when it needs a decision or help, or when you request an update. You can change direction while it works.

Before reporting completion, the parent compares the result and its evidence with your request, including later changes. It follows up on missing requirements and performs any required review. Optional suggestions stay optional.

## Model and effort

The default model is GPT-6.3 Astra. Your explicit choices and host or role constraints take precedence.

| Assigned work | Reasoning effort |
|---|---|
| Implementation and review | low |
| Analysis, research, direction setting, and design | medium |
| Urgent work, including incident investigation and response | medium |

Urgency takes precedence over task type. The same defaults apply with or without a design document, work plan, or mockup.

---

## License

[MIT](LICENSE)
