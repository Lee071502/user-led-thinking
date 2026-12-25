# User-Led Thinking · 先听我说

**中文** · [中文 Skill](zh/user-led-thinking/SKILL.md) · [中文测试](zh/TESTS.md)  
**English** · [English skill](en/user-led-thinking/SKILL.md) · [English tests](en/TESTS.md)

## 中文

### 设计报告

#### 1. 使用背景

语音输入便于在思考过程中捕捉灵感。一段口述可能同时包含背景信息、尚未成形的假设和明确的请求，甚至涉及彼此矛盾的方案。此时，用户可能仍在界定问题。模型若将口述中提及的方案直接转化为执行任务，就容易误判用户意图。

#### 2. 主要问题

**信息筛选成本。** 当模型在回答具体问题时附加多项建议，用户需要逐一阅读并判断其相关性。即使最终没有采纳任何建议，筛选过程仍会占用时间。

**思考过程受到干扰。** 在一次商品采购研究中，用户正在评估现有数据能否证明某项消费需求，模型随即推荐了多款商品。讨论由需求验证转向商品比较，最初的问题仍未得到解答。

在陌生领域，提出问题、查找证据和修正判断也是学习的重要环节。模型过早给出方案，可能影响用户独立形成判断的过程。

#### 3. 设计目标与响应规则

本 Skill 强调 **AI 的工具属性**。用户决定研究方向、工作节奏和执行时机，模型根据当前请求提供支持。

- **意图识别**。对较长的口述内容，先梳理已明确的需求，将暂时设想单独列出。
- **回答范围**。围绕当前问题提供结论和必要依据，指出可能影响判断的事实错误或推理漏洞。
- **执行时机**。由用户决定何时拓展讨论。收到明确指令后，模型在授权范围内完成任务。

#### 4. 评估方法

可使用[同一组输入](zh/TESTS.md)对比启用前后的表现，重点考察两项指标：回答对原意的保留程度，以及完成当前任务前用户需要纠正讨论方向的次数。

### 使用示例

> $user-led-thinking 建网站只是一个备选方案。请先整理刚才提到的用户需求。

预期输出为用户需求摘要。网站方案保留为备选项，暂不开展设计或开发。

### 安装

1. 在 GitHub 点击 **Code → Download ZIP**，解压。
2. 选择 zh 或 en 目录里的 user-led-thinking 文件夹，复制到本机 Codex 的 skills 目录。默认安装后应能找到 `~/.codex/skills/user-led-thinking/SKILL.md`。
3. 新开对话，在消息开头输入 `$user-led-thinking`。本 Skill 默认手动启用。

两个版本功能相同，都跟随你的对话语言。只需安装其中一个，替换前请备份已有版本。

## English

### Design report

#### 1. Context

Voice input helps people capture ideas as they emerge. A single spoken entry can mix background information, tentative hypotheses, and explicit requests. It may even include conflicting proposals. When the user is still defining the problem, treating a proposal as an instruction can misrepresent their intent.

#### 2. Problems observed

**Time spent filtering information.** When a model adds several suggestions to a focused answer, the user has to read and assess each one. This takes time even if the user adopts none of them.

**Interrupted reasoning.** In a procurement study, the user was assessing whether the available data supported a claim about consumer demand. The model recommended several products. The discussion shifted to comparing products before the original question had been resolved.

In unfamiliar fields, formulating questions, finding evidence, and revising judgments are part of learning. Premature recommendations can interfere with that process.

#### 3. Design objectives and response rules

The skill emphasizes **the role of AI as a tool**. The user sets the direction and pace of the work and decides when to act. The model supports the current request.

- **Identify intent.** Summarize explicit requests in long spoken entries and list tentative ideas separately.
- **Keep answers focused.** Address the current question, provide relevant evidence, and flag factual or logical errors that could affect the conclusion.
- **Act on explicit instructions.** Let the user decide when to broaden the discussion. Once the user requests action, complete the task within the authorized scope.

#### 4. Evaluation method

Run the [same prompts](en/TESTS.md) with and without the skill. Compare how closely each response preserves the intended meaning and count how often the user has to redirect the discussion before completing the task.

### Example

> $user-led-thinking A website is one possibility. Please summarize the user needs described earlier.

The expected output is a summary of user needs. The website remains an option. No design or development work begins.

### Installation

1. Choose **Code → Download ZIP** on GitHub and extract the archive.
2. Copy the user-led-thinking folder from either en or zh into your Codex skills directory. The default path should end in `~/.codex/skills/user-led-thinking/SKILL.md`.
3. Start a new session and prefix your message with `$user-led-thinking`. Invocation is manual by default.

Choose one edition. Both respond in your language and use the same skill name. Back up an existing installation before replacing it.

## License · 许可

[MIT](LICENSE)
