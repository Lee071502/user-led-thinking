# User-Led Thinking · 先听我说

**中文** · [中文 Skill](zh/user-led-thinking/SKILL.md) · [中文测试](zh/TESTS.md)  
**English** · [English skill](en/user-led-thinking/SKILL.md) · [English tests](en/TESTS.md)

## 中文

### 设计背景与目标

#### 1. 语音输入与思路整理

我经常用语音记录想法。对我来说，边说边想时思路最容易发散，也最容易捕捉到一闪而过的灵感。我可以先把几个方向都说出来，哪怕它们彼此矛盾，甚至还没想好自己究竟要解决什么问题。

在这个阶段，我需要大语言模型帮我整理思路。**说出一个想法，并不意味着我已经决定去做。** 哪些想法值得保留、哪些还需要推敲、什么时候可以开始执行，都需要我自己判断。

#### 2. 交互中的额外负担

- **信息筛选成本**。我提出一个具体问题时，模型常常同时给出多种建议。即使最后一条也用不上，我仍然要花时间阅读、判断和筛选。
- **思考中断**。在一次陌生领域的选品研究中，我还在判断现有数据能否说明消费者有这项需求，模型已经开始推荐商品。我的注意力随之转向了比较商品，原本要弄清的问题却搁在了一边。

#### 3. 设计原则与实现

我设计「先听我说」，是想重新强调 **AI 的工具属性**。对话是我使用工具的方式。我希望自己掌握工作的方向和节奏，让模型沿着我的思路提供支持。

尤其在陌生领域，亲自提出问题、寻找证据、修正判断，本身就是我学习的过程。即使模型能直接给出一个可用的结论，我也希望保留自己走到这个结论的机会。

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

#### 1. Using voice input to develop ideas

I often record ideas by speaking them aloud. My thinking tends to branch out as I talk, which helps me capture ideas I might otherwise lose. I can put several possibilities into words before I know exactly what problem I want to solve, even when those possibilities contradict one another.

At that stage, I want the model to help me organize my thoughts. **Mentioning an idea does not mean I have decided to act on it.** I want to decide what to keep, what needs more thought, and when to begin.

#### 2. The cost of unnecessary interaction

- **Time spent filtering information.** A single question often prompts several suggestions. Even when I use none of them, I still have to read and evaluate them.
- **Interrupted reasoning.** While researching an unfamiliar market, I was assessing whether the data showed a real consumer need. The model had already started recommending products. I found myself comparing them while my original question went unanswered.

#### 3. Design principles and implementation

I built User-Led Thinking to emphasize **the role of AI as a tool**. Conversation is how I use that tool. I want to set the direction and pace of the work, with the model supporting my reasoning as it develops.

When I am new to a field, asking questions, finding evidence, and revising my judgment are part of how I learn. Even when the model can offer a useful conclusion immediately, I want the opportunity to work it out for myself.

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
