# User-Led Thinking · 先听我说

**中文** · [中文 Skill](zh/user-led-thinking/SKILL.md) · [中文测试](zh/TESTS.md)  
**English** · [English skill](en/user-led-thinking/SKILL.md) · [English tests](en/TESTS.md)

## 中文

### 设计背景与目标

#### 1. 使用中遇到的问题

在使用大语言模型辅助研究和写作时，我经常通过语音整理思路。这个过程中，我会反复修正自己的表述，也会提到一些尚未确定的想法。实际使用中，我观察到三个问题。

- **意图识别偏差**。模型有时会将思考过程中提到的可能性理解为已经确定的任务。
- **额外的认知负担**。一个具体问题常常引出多套建议。阅读、筛选和核实这些信息需要额外的时间。
- **思考过程被打断**。例如，在一次选品研究中，我还在判断现有数据能否证明消费需求，模型已经开始推荐商品。处理完这些建议后，我需要重新梳理原来的问题。

#### 2. 设计思路

对话让工具更容易使用，也容易让人把精力花在反复解释意图、纠正回答方向上。我希望保留模型理解上下文和独立判断的能力，同时由使用者决定讨论范围、探索顺序和开始执行的时机。

#### 3. 具体做法

- **整理需求**。对较长的语音输入，先概括当前意图，区分明确要求与暂时设想。
- **控制回答范围**。围绕当前问题给出结论和必要依据，指出影响判断的事实或推理漏洞。
- **支持逐步探索**。由使用者决定何时拓展话题。收到明确的执行要求后，直接完成授权范围内的工作。

#### 4. 效果评估

我关注两个指标。一是回答是否准确保留了原意，二是使用者需要多少次纠正方向才能完成当前任务。可以用同一段输入进行[对照测试](zh/TESTS.md)，比较启用前后的表现。

### 使用示例

> $user-led-thinking 我可能要做个网站，先不决定。你只帮我整理一下我刚刚说的用户需求。

它会整理你已表达的需求，把网站保留为一个可能的方向，不开始设计或写代码。

### 安装

1. 在 GitHub 点击 **Code → Download ZIP**，解压。
2. 选择 zh 或 en 目录里的 user-led-thinking 文件夹，复制到本机 Codex 的 skills 目录。默认安装后应能找到 `~/.codex/skills/user-led-thinking/SKILL.md`。
3. 新开对话，在消息开头输入 `$user-led-thinking`。本 Skill 默认手动启用。

两个版本功能相同，都跟随你的对话语言。只需安装其中一个，替换前请备份已有版本。

## English

### Design rationale and objectives

#### 1. Observed problems

I often use voice input to organize my thoughts while researching and writing. I revise statements as I speak and mention possibilities I have yet to decide on. In practice, I have encountered three recurring problems.

- **Misinterpreted intent.** The model sometimes treats a tentative idea as a task I have authorized.
- **Additional cognitive load.** A focused question can prompt several proposals. Reading, filtering, and checking them takes time.
- **Interrupted reasoning.** During a product selection project, I was assessing whether the available data supported a claim about consumer demand. The model had already started recommending products. After reviewing those suggestions, I had to reconstruct my original question.

#### 2. Design approach

A conversational interface makes a tool easier to use, but repeated clarification can draw attention away from the task. I wanted to preserve the model’s ability to interpret context and exercise independent judgment while leaving the scope, sequence, and timing of the work to the user.

#### 3. Implementation

- **Clarify intent.** Summarize long voice inputs and distinguish explicit requests from tentative ideas.
- **Limit the scope of each response.** Answer the current question with relevant evidence and flag factual or logical issues that affect the conclusion.
- **Support incremental exploration.** Let the user decide when to broaden the discussion. Once the user requests action, complete the work within the authorized scope.

#### 4. Evaluation

I use two criteria to assess the skill. Does the response preserve the intended meaning? How often does the user have to redirect the conversation to complete the task? The [comparison prompts](en/TESTS.md) provide a way to test the same inputs with and without the skill.

### Example

> $user-led-thinking I might build a website. For now, just summarize the user needs I described.

The skill summarizes the needs and keeps the website tentative. It waits for your request before designing or coding.

### Installation

1. Choose **Code → Download ZIP** on GitHub and extract the archive.
2. Copy the user-led-thinking folder from either en or zh into your Codex skills directory. The default path should end in `~/.codex/skills/user-led-thinking/SKILL.md`.
3. Start a new session and prefix your message with `$user-led-thinking`. Invocation is manual by default.

Choose one edition. Both respond in your language and use the same skill name. Back up an existing installation before replacing it.

## License · 许可

[MIT](LICENSE)
