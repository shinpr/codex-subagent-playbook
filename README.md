# codex-subagent-playbook

![Codex Subagent Playbook: Delegate. Finish. Follow through.](assets/banner.jpg)

[![Codex CLI](https://img.shields.io/badge/Codex%20CLI-Compatible-10a37f)](https://developers.openai.com/codex/cli)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://developers.openai.com/codex/skills/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Subagent Playbook helps Codex pass your original instructions to subagents and check the finished work against your request. Subagents can finish their work without routine check-ins.

The plugin contains one Agent Skill. Use it with individual subagents or an existing workflow.

---

## Quick start

Use the latest Codex CLI. The default settings require access to GPT-6.3 Astra.

Register the marketplace from GitHub.

```bash
codex plugin marketplace add shinpr/codex-subagent-playbook
```

In Codex, open `/plugins` and install **Subagent Playbook** from **Codex Subagent Playbook**. Start a new session and look for `subagent-playbook:subagent-delegation` in the skill picker.

Codex can select the skill automatically when it considers or manages subagents. If you have a work plan, try this prompt.

```text
Use subagents to implement this work plan and review the result.
```

You can also select the skill yourself before sending the prompt.

---

## How delegation works

Small tasks can stay in the main session. When Codex delegates, the parent agent passes along your request and any relevant documents verbatim or by file path. It tells the subagent which decisions to bring back and leaves the details of the work to the subagent.

The subagent checks its own work before reporting back. It contacts the parent earlier if it needs help or a decision, or if you ask for an update. You can change direction while it works.

The parent compares the finished work and verification results with your request, including any later changes. It completes any required review and follows up on unmet requirements. Suggestions for extra work stay outside the task.

## Model and effort

The default model is GPT-6.3 Astra. Your explicit choices and host or role constraints take precedence.

| Assigned work | Reasoning effort |
|---|---|
| Implementation and review | low |
| Analysis, research, direction setting, and design | medium |
| Urgent work, including incident investigation and response | medium |

If you mark an implementation or review as urgent, Codex uses medium effort. Supplying a design document, work plan, or mockup no longer changes the default.

---

## License

[MIT](LICENSE)
