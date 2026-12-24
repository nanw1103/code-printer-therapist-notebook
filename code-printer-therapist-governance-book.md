# Code Printer Therapist: Governance Book

*Software Engineering in the AI Era. [Nanw1103](https://github.com/nanw1103/software-printer-therapist-notebook), Dec. 23, 2026*

![From Human Executor to Agent Governance](diagrams/from-human-executor-to-agent-governance.png)

## The Shift

- Old software is built around a human executor: screens to read, buttons to click, forms to fill. The human does the work.
- New software is built around an agent executor: interfaces to call, results to parse, actions to verify. The agent does the work.
- The human moves up and becomes the policy engine.

## The Human's Job

- Goals: what outcome is wanted.
- Boundaries: what may be touched, and what never.
- Authority: what the agent decides alone, and what it must escalate.
- Accountability: the outcome still has a human owner.

## The Software's Job

- Agent-first interfaces: every capability is callable, with structured results and clear errors.
- Least privilege: the agent gets what the task needs, nothing more.
- Enforcement: policy is checked by the system, not remembered by the model.
- Safety nets: dry-run, undo, and an audit log.

A human writes the policy. Software enforces it. A human who judges every action is still the executor, just with fewer buttons.

## What Not To Do

- Do not rubber-stamp. Approving everything is not governance.
- Do not mistake a prompt for a policy. A request can be ignored; a permission cannot.
- Do not let the agent edit its own policy.
- Do not bolt a chatbot onto a human-centric UI and call it agent-centric.

---

> **Agents execute. Humans govern. Software enforces.**
