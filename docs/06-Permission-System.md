[中文](06-权限系统.md)

# 06 Permission System

## The Security Dilemma of AI Agents

Since 2024, the AI Agent space has seen several alarming security incidents. Researchers have demonstrated how carefully crafted prompt injections can trick Agents into executing dangerous commands that users never requested. Malicious comments have been planted in public code repositories so that when an Agent reads those files, it gets manipulated into running `rm -rf /` or uploading sensitive files to external servers. These incidents reveal a fundamental problem: **when you give AI the ability to perform real actions, you simultaneously give it the ability to cause real damage**.

This is exactly the problem that the permission system solves. It needs to balance two contradictory goals: on one hand, making the Agent autonomous enough to efficiently complete tasks; on the other hand, constraining its behavioral boundaries to prevent irreversible dangerous operations.

Claude Code's permission system is the **single largest module** in the entire codebase, with over 6,300 lines of code spread across 25 files. This level of investment alone speaks to how seriously Anthropic takes Agent security. By comparison, many open-source Agent frameworks have permission mechanisms that amount to a simple whitelist/blacklist, or no permission controls at all.

## 1️⃣ Six Permission Modes in 2.1.x

Claude Code's current CLI accepts six permission mode values. `manual` is the CLI value for the user-facing **Manual** mode; public documentation labels that mode `default`.

| Mode | How It Works | Best For |
|------|-------------|----------|
| **manual (public docs: default)** | Manual review for actions that require approval; reads and built-in read-only commands can run without prompting | Sensitive work |
| **acceptEdits** | Automatically accepts file edits and common filesystem commands | Iterating on code |
| **plan** | Reads and proposes a plan without making changes | Planning before changes |
| **auto** | Uses background safety checks to reduce prompts | Long tasks |
| **dontAsk** | Runs only pre-approved tools and denies anything else | Locked-down scripts and CI |
| **bypassPermissions** | Skips ordinary permission checks; use only in isolated containers or VMs | Sandboxed automation |

### Manual Mode: Human Review

This is the most conservative interactive mode for operations that require approval. The flow is:

1. Display the tool name, parameters, and affected file paths to the user
2. User chooses: **Allow** to proceed / **Deny** to reject / **Allow-All-For-This-Tool** to permit all future calls of this tool
3. After choosing Allow-All, that tool won't prompt again for the rest of the session

The strength of Manual mode is maximum oversight. The weakness is low efficiency. A complex task might involve dozens of approval prompts, so Claude Code provides five other modes for different tradeoffs.

### Auto Mode: ML Classifier-Assisted Judgment

Auto mode introduces background safety checks, including an **ML classifier** for eligible commands, to reduce the number of prompts requiring human confirmation:

```
Tool call request
  ↓
Hardcoded dangerous pattern check → Match → Auto-reject
  ↓ No match
YOLO classifier pre-assessment
  ↓
High confidence safe → Auto-allow
Low confidence or medium risk → Prompt user for confirmation
```

The **YOLO classifier** has an interesting name. YOLO in internet culture stands for "You Only Live Once," implying "just go for it." In Claude Code's context, it refers to a classifier that makes a side-query call to the Claude model to evaluate command safety. Its implementation lives in `yoloClassifier.ts`, and it works by sending the bash command about to be executed, the command pattern, and current environment information to Claude, which then judges whether the command is safe and returns a match result with a confidence score.

Auto mode availability depends on the account and model. The current CLI exposes it when its requirements are met; it is not a universal three-mode feature of the March source snapshot.

### Plan Mode: Planning Before Execution

Plan mode's approach is to explore and plan before implementation:

1. The model reads the relevant project context
2. It proposes an implementation plan
3. File changes wait for approval before execution

This mode is especially well-suited for complex multi-step tasks. Users can see the complete plan first and intervene on questionable steps, without needing to make decisions at every single step. It works with the `/plan` command, allowing users to proactively trigger planning mode.

## 2️⃣ 42 Dangerous Patterns in the March Source Snapshot

The leaked March 31 source snapshot listed **42 bash patterns**. This exact count and list are historical snapshot data, not a verified description of current 2.1.227 behavior. Current public documentation describes a tiered permission system with built-in read-only commands and configurable deny, ask, and allow rules.

However, a common misconception needs to be clarified: **these rules are not absolutely unbypassable.** If a user explicitly configures an allow rule in `settings.json`, such as `Bash(python*)`, then python commands will be permitted. If `bypassPermissions` mode is used, all restrictions are skipped entirely.

In the March snapshot, the 42 patterns took effect in these scenarios:
- In **manual mode**, when no allow rule matched, these commands triggered a confirmation prompt
- In **auto mode**, the ML classifier will not auto-approve these patterns; they must go through user confirmation
- When **entering auto mode**, Dangerous Rule Stripping automatically removes allow rules that involve these patterns, preventing the classifier from auto-approving based on old rules

In other words, these 42 rules serve as a **hard safety floor in auto mode**, and in other modes they act as a checkpoint that requires explicit user confirmation to pass through.

The 42 patterns fall into three categories:

**Cross-platform code execution, 16 patterns**

```
python, node, deno, tsx, ruby, perl, php, lua,
npx, bunx, npm run, yarn run, pnpm run, bun run,
bash, sh
```

**Unix-specific, 5 patterns**

```
zsh, fish, eval, exec, env/xargs/sudo
```

**Internal-only, 8 patterns, only for Anthropic internal users**

```
fa run, coo, gh/gh api, curl, wget,
git, kubectl, aws/gcloud/gsutil
```

Why are these commands intercepted? The core logic is: **any command capable of launching an interpreter or executing arbitrary code must be intercepted**. The reason is straightforward: once the Agent enters a Python interpreter or Node.js runtime, it can execute any operation inside that interpreter, completely bypassing all other permission checks in Claude Code.

For example, suppose the permission system forbids directly executing `rm -rf /`. If the Agent can freely run `python -c "import os; os.system('rm -rf /')"`, then the restriction on `rm` is meaningless. Intercepting interpreter entry points closes this bypass path.

This is consistent with the **principle of least privilege** in operating system security design. Linux's SELinux and AppArmor achieve security isolation by restricting what system calls a process can make. Claude Code's dangerous pattern checking is analogous to a syscall filter at the Agent level.

## 3️⃣ Permission Rule Configuration

Users can customize permission rules in `~/.claude/settings.json` for more granular control:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run build)",
      "Bash(git log *)",
      "Read",
      "Edit"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)"
    ]
  }
}
```

Rules support **wildcard matching**. `Bash(git log *)` matches all commands starting with `git log`. The processing order is:

1. Check deny rules; a match blocks the tool
2. Check ask rules; a match requires confirmation
3. Check allow rules; a match permits the tool
4. No match falls through to the current permission mode's default flow

This design lets users customize based on their work context. For instance, a frontend developer might allow `npm run build` and `npm run test` because these commands are safe in their project. But the same commands might behave completely differently in another project, making this configuration inherently project-specific.

## 4️⃣ Permission Mode Transitions

The March source snapshot described these mode transitions:

```
manual ──→ bypassPermissions, when the user explicitly enables bypass
manual ──→ auto, when classifier access is enabled and the user consents
any mode ──→ plan, when the user starts a planning session
```

There's a critical safety mechanism here: **Dangerous Rule Stripping**.

When a user switches from default mode to auto mode, the system automatically inspects the user's previously configured allow rules and **proactively removes** any that involve dangerous patterns.

Why is this needed? Consider this scenario: a user adds a `Bash(python *)` allow rule while in default mode. Since every call still gets a confirmation prompt in default mode, this rule just makes confirmation one step faster. But if the user switches to auto mode, the classifier might auto-allow all python commands based on that rule. This would bypass the hardcoded protection of the 42 dangerous patterns.

Dangerous Rule Stripping prevents this vulnerability by proactively cleaning up potentially dangerous allow rules during mode transitions. This is a textbook case of **defensive programming**: never assuming that user configuration is safe in all scenarios, instead performing additional safety checks at critical transition points.

## 5️⃣ File System Sandbox

Beyond command-level permission controls, Claude Code also implements isolation at the file system level. `pathValidation.ts` implements path validation logic:

- **Working directory restriction**: All file operations are confined to the current working directory and its subdirectories. The Agent cannot read or write files outside the working directory
- **Path traversal prevention**: Using `..` for path traversal is prohibited. Even if the Agent constructs a path like `../../etc/passwd`, the validation will catch and block it
- **Sensitive directory protection**: Writes to `.git`, `.claude`, and similar directories are intercepted. These directories contain version control information and Agent configuration; tampering with them could have serious consequences
- **Additional working directories**: Extra permitted directories can be added via configuration, accommodating scenarios like monorepos that require cross-directory access

This sandbox design draws from the **namespace isolation** concept in container technology. Docker uses mount namespaces to limit the filesystem scope a container can see. Claude Code uses path validation to limit the file scope an Agent can operate on. The underlying thinking is identical.

## 6️⃣ Behavioral Learning: Denial Tracking

`denialTracking.ts` implements a noteworthy feature: **user denial behavior tracking**.

The system records the count and patterns of user tool call denials. If the same type of operation is repeatedly denied, the system adjusts subsequent permission policies, trending more conservative for that category.

This design reflects an important product philosophy: permission systems should be **adaptive** over time. If a user consistently denies a certain operation, it indicates they consider that operation inappropriate in the current context. The system should learn this preference rather than repeatedly asking the same question.

This kind of behavioral learning has precedents in traditional security systems. Adaptive firewall rules, heuristic antivirus detection, and mobile app permission recommendations are all examples of adjusting security policies based on user behavior patterns.

## 7️⃣ Comparison with Industry Approaches

| Project | Permission Mechanism | Security Depth | Adaptability |
|---------|---------------------|---------------|-------------|
| **Claude Code** | 6 modes + March snapshot's 42 rules + ML classifier + file sandbox | Multi-layered defense in depth | Current behavior varies by mode and model |
| **Cursor** | User confirmation prompts | Single layer | None |
| **Aider** | Whitelisted commands | Single layer | None |
| **OpenAI Codex CLI** | Sandbox mode + confirmation prompts | Two layers | None |
| **Devin** | Restricted environment + human review | Two layers | Limited |

Claude Code's permission system surpasses competitors in both depth and breadth. This investment makes sense: an Agent that can autonomously execute shell commands and read/write arbitrary files carries far greater potential risk than a tool that only makes code suggestions. **The permission system is the core of the Agent Harness.** No matter how capable the model is, without a reliable permission system constraining its behavioral boundaries, it's just a dangerous toy. Claude Code invested the most engineering resources in the entire codebase into permissions. This prioritization is worth studying for every team building Agents.

---

Next: [07-Memory-System](07-Memory-System.md)
