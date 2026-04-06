<!--BEGIN_BANNER_IMAGE-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/.github/banner_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="/.github/banner_light.png">
  <img style="width:100%;" alt="LiveKit 图标、仓库名称与背景示例代码" src="https://raw.githubusercontent.com/livekit/agents/main/.github/banner_light.png">
</picture>

<!--END_BANNER_IMAGE-->
<br />

![PyPI - Version](https://img.shields.io/pypi/v/livekit-agents)
[![PyPI Downloads](https://static.pepy.tech/badge/livekit-agents/month)](https://pepy.tech/projects/livekit-agents)
[![Slack community](https://img.shields.io/endpoint?url=https%3A%2F%2Flivekit.io%2Fbadges%2Fslack)](https://livekit.io/join-slack)
[![Twitter Follow](https://img.shields.io/twitter/follow/livekit)](https://twitter.com/livekit)
[![Ask DeepWiki for understanding the codebase](https://deepwiki.com/badge.svg)](https://deepwiki.com/livekit/agents)
[![License](https://img.shields.io/github/license/livekit/livekit)](https://github.com/livekit/livekit/blob/master/LICENSE)

<br />

需要 JS/TS 版本？请查看 [AgentsJS](https://github.com/livekit/agents-js)

## Agents 是什么？

<!--BEGIN_DESCRIPTION-->

Agent 框架用于在服务器上构建**实时、可编程**的参与者。借助它可以打造多模态语音 Agent，能够**看、听、理解**并完成对话。

<!--END_DESCRIPTION-->

## 特性

- **灵活集成**：完善的生态，可按场景组合 STT、LLM、TTS 与 Realtime API。
- **内置任务调度**：内置任务调度与分发，配合 [Dispatch API](https://docs.livekit.io/agents/build/dispatch/) 将终端用户接入 Agent。
- **丰富的 WebRTC 客户端**：基于 LiveKit 开源 SDK，覆盖主流平台。
- **电话集成**：与 LiveKit [电话能力](https://docs.livekit.io/sip/) 无缝配合，支持 Agent 主叫/被叫。
- **与客户端交换数据**：通过 [RPC](https://docs.livekit.io/home/client/data/rpc/) 及其他 [数据 API](https://docs.livekit.io/home/client/data/) 与客户端同步数据。
- **语义轮次检测**：使用 Transformer 判断用户是否说完一轮，减少抢话。
- **MCP 支持**：原生支持 MCP，可便捷接入 MCP 服务器提供的工具。
- **内置测试框架**：编写测试并结合 judge，保障 Agent 行为符合预期。
- **开源**：全栈可自建，包括广泛使用的 WebRTC 媒体服务器 [LiveKit Server](https://github.com/livekit/livekit)。

## 安装

安装核心 Agents 库及常用模型厂商插件：

```bash
pip install "livekit-agents[openai,silero,deepgram,cartesia,turn-detector]~=1.4"
```

## 文档与指南

框架说明与使用方式见[官方文档](https://docs.livekit.io/agents/)。

### 使用 AI 编程助手开发

若使用 AI 编程助手基于 LiveKit Agents 开发，建议如下配置：

1. **安装 [LiveKit 文档 MCP 服务](https://docs.livekit.io/mcp)** — 为编程助手提供最新 LiveKit 文档、跨仓库代码检索与可运行示例。

2. **安装 [LiveKit Agent Skill](https://github.com/livekit/agent-skills)** — 提供架构建议与语音 AI 最佳实践，涵盖工作流、交接、任务与测试模式。

   ```shell
   npx skills add livekit/agent-skills --skill livekit-agents
   ```

Agent Skill 与 MCP 配合最佳：Skill 侧重**如何设计与搭建**，MCP 提供**当前 API 细节**以便正确实现。

## 核心概念

- **Agent**：带明确指令、基于 LLM 的应用。
- **AgentSession**：容纳 Agent 的容器，管理与终端用户的交互。
- **entrypoint**：交互会话的入口，类似 Web 服务中的请求处理函数。
- **AgentServer**：主进程，负责任务调度并为用户会话启动 Agent。

## 用法

### 简单语音 Agent

---

```python
from livekit.agents import (
    Agent,
    AgentServer,
    AgentSession,
    JobContext,
    RunContext,
    cli,
    function_tool,
    inference,
)
from livekit.plugins import silero


@function_tool
async def lookup_weather(
    context: RunContext,
    location: str,
):
    """Used to look up weather information."""

    return {"weather": "sunny", "temperature": 70}


server = AgentServer()


@server.rtc_session()
async def entrypoint(ctx: JobContext):
    session = AgentSession(
        vad=silero.VAD.load(),
        # any combination of STT, LLM, TTS, or realtime API can be used
        # this example shows LiveKit Inference, a unified API to access different models via LiveKit Cloud
        # to use model provider keys directly, replace with the following:
        # from livekit.plugins import deepgram, openai, cartesia
        # stt=deepgram.STT(model="nova-3"),
        # llm=openai.LLM(model="gpt-4.1-mini"),
        # tts=cartesia.TTS(model="sonic-3", voice="9626c31c-bec5-4cca-baa8-f8ba9e84c8bc"),
        stt=inference.STT("deepgram/nova-3", language="multi"),
        llm=inference.LLM("openai/gpt-4.1-mini"),
        tts=inference.TTS("cartesia/sonic-3", voice="9626c31c-bec5-4cca-baa8-f8ba9e84c8bc"),
    )

    agent = Agent(
        instructions="You are a friendly voice assistant built by LiveKit.",
        tools=[lookup_weather],
    )

    await session.start(agent=agent, room=ctx.room)
    await session.generate_reply(instructions="greet the user and ask about their day")


if __name__ == "__main__":
    cli.run_app(server)
```

运行上述示例需要配置环境变量：

- LIVEKIT_URL
- LIVEKIT_API_KEY
- LIVEKIT_API_SECRET

### 多 Agent 交接

---

下列代码为节选，完整示例见 [multi_agent.py](examples/voice_agents/multi_agent.py)

```python
...
class IntroAgent(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions=f"You are a story teller. Your goal is to gather a few pieces of information from the user to make the story personalized and engaging."
            "Ask the user for their name and where they are from"
        )

    async def on_enter(self):
        self.session.generate_reply(instructions="greet the user and gather information")

    @function_tool
    async def information_gathered(
        self,
        context: RunContext,
        name: str,
        location: str,
    ):
        """Called when the user has provided the information needed to make the story personalized and engaging.

        Args:
            name: The name of the user
            location: The location of the user
        """

        context.userdata.name = name
        context.userdata.location = location

        story_agent = StoryAgent(name, location)
        return story_agent, "Let's start the story!"


class StoryAgent(Agent):
    def __init__(self, name: str, location: str) -> None:
        super().__init__(
            instructions=f"You are a storyteller. Use the user's information in order to make the story personalized."
            f"The user's name is {name}, from {location}"
            # override the default model, switching to Realtime API from standard LLMs
            llm=openai.realtime.RealtimeModel(voice="echo"),
            chat_ctx=chat_ctx,
        )

    async def on_enter(self):
        self.session.generate_reply()


@server.rtc_session()
async def entrypoint(ctx: JobContext):
    userdata = StoryData()
    session = AgentSession[StoryData](
        vad=silero.VAD.load(),
        stt="deepgram/nova-3",
        llm="openai/gpt-4.1-mini",
        tts="cartesia/sonic-3:9626c31c-bec5-4cca-baa8-f8ba9e84c8bc",
        userdata=userdata,
    )

    await session.start(
        agent=IntroAgent(),
        room=ctx.room,
    )
...
```

### 测试

自动化测试对构建可靠 Agent 至关重要，尤其是 LLM 行为非确定时。LiveKit Agents 提供原生测试集成，便于编写稳定用例。

```python
@pytest.mark.asyncio
async def test_no_availability() -> None:
    llm = google.LLM()
    async AgentSession(llm=llm) as sess:
        await sess.start(MyAgent())
        result = await sess.run(
            user_input="Hello, I need to place an order."
        )
        result.expect.skip_next_event_if(type="message", role="assistant")
        result.expect.next_event().is_function_call(name="start_order")
        result.expect.next_event().is_function_call_output()
        await (
            result.expect.next_event()
            .is_message(role="assistant")
            .judge(llm, intent="assistant should be asking the user what they would like")
        )

```

## 示例

更多示例与详细配置见 [examples 目录](examples/)。另有仓库 [python-agents-examples](https://github.com/livekit-examples/python-agents-examples)。

<table>
<tr>
<td width="50%">
<h3>🎙️ 入门 Agent</h3>
<p>面向语音对话优化的入门示例。</p>
<p>
<a href="examples/voice_agents/basic_agent.py">代码</a>
</p>
</td>
<td width="50%">
<h3>🔄 多用户按键说话</h3>
<p>房间内多用户通过按键说话，Agent 分别响应。</p>
<p>
<a href="examples/voice_agents/push_to_talk.py">代码</a>
</p>
</td>
</tr>

<tr>
<td width="50%">
<h3>🎵 背景音</h3>
<p>环境音与「思考中」音效，增强真实感。</p>
<p>
<a href="examples/voice_agents/background_audio.py">代码</a>
</p>
</td>
<td width="50%">
<h3>🛠️ 动态创建工具</h3>
<p>运行时动态创建 function tool。</p>
<p>
<a href="examples/voice_agents/dynamic_tool_creation.py">代码</a>
</p>
</td>
</tr>

<tr>
<td width="50%">
<h3>☎️ 外呼</h3>
<p>主动外拨电话的 Agent</p>
<p>
<a href="https://github.com/livekit-examples/outbound-caller-python">代码</a>
</p>
</td>
<td width="50%">
<h3>📋 结构化输出</h3>
<p>利用 LLM 结构化输出引导 TTS 语气。</p>
<p>
<a href="examples/voice_agents/structured_output.py">代码</a>
</p>
</td>
</tr>

<tr>
<td width="50%">
<h3>🔌 MCP 支持</h3>
<p>使用 MCP 服务器提供的工具</p>
<p>
<a href="examples/voice_agents/mcp">代码</a>
</p>
</td>
<td width="50%">
<h3>💬 纯文本 Agent</h3>
<p>无需语音，同一套代码可做纯文本集成</p>
<p>
<a href="examples/other/text_only.py">代码</a>
</p>
</td>
</tr>

<tr>
<td width="50%">
<h3>📝 多用户转写</h3>
<p>为房间内所有用户生成转写</p>
<p>
<a href="examples/other/transcription/multi-user-transcriber.py">代码</a>
</p>
</td>
<td width="50%">
<h3>🎥 视频虚拟形象</h3>
<p>接入 Tavus、Hedra、Bithuman、LemonSlice 等 AI 形象</p>
<p>
<a href="examples/avatar_agents/">代码</a>
</p>
</td>
</tr>

<tr>
<td width="50%">
<h3>🍽️ 餐厅点餐与订位</h3>
<p>完整示例：处理餐厅来电的 Agent。</p>
<p>
<a href="examples/voice_agents/restaurant_agent.py">代码</a>
</p>
</td>
<td width="50%">
<h3>👁️ Gemini Live 视觉</h3>
<p>完整示例（含 iOS）：具备视觉能力的 Gemini Live Agent。</p>
<p>
<a href="https://github.com/livekit-examples/vision-demo">代码</a>
</p>
</td>
</tr>

</table>

## 运行 Agent

### 在终端中测试

```shell
python myagent.py console
```

在终端模式下运行 Agent，使用本机麦克风与扬声器，便于快速验证行为。  
该模式不依赖外部服务，适合本地调试。

### 配合 LiveKit 客户端开发

```shell
python myagent.py dev
```

启动 Agent 服务进程，并在文件变更时热重载；单进程可高效承载多路并发 Agent。

Agent 会连接 LiveKit Cloud 或自建服务器，需设置：

- LIVEKIT_URL
- LIVEKIT_API_KEY
- LIVEKIT_API_SECRET

可使用任意 LiveKit 客户端 SDK 或电话集成接入。快速体验可使用 [Agents Playground](https://agents-playground.livekit.io/)。

### 生产环境运行

```shell
python myagent.py start
```

以适合生产的配置运行 Agent。

## 参与贡献

Agents 框架处于快速迭代领域，我们欢迎各类贡献：反馈、修 Bug、功能、新插件与工具、或文档改进。可在本仓库提 Issue、开 PR，或在 [LiveKit 社区](https://docs.livekit.io/intro/community/) 交流。

### 开发环境

本项目使用 [uv](https://docs.astral.sh/uv/) 管理依赖，开发安装：

```shell
uv sync --all-extras --dev
```

### 示例

[`examples`](examples/) 目录包含大量示例。运行前在 `examples/.env` 中配置 LiveKit 与各模型厂商凭证（参考 `examples/.env.example`），然后执行：

```shell
uv run examples/voice_agents/basic_agent.py dev
```

详见 [examples README](examples/README.md)。

### 测试

单元测试位于 `tests` 目录：

```shell
uv run pytest tests/test_tools.py
```

各插件的集成测试需要不同 API 密钥，在 GitHub CI 中针对维护者提交的 PR 自动运行，细节见 [tests 工作流](.github/workflows/tests.yml)。

### 代码格式

使用 [ruff](https://github.com/astral-sh/ruff) 格式化与检查：

```shell
uv run ruff format
uv run ruff check --fix
```

### 文档

使用 [pdoc](https://github.com/pdoc3/pdoc) 在本地生成文档：

```shell
uv sync --all-extras --group docs
uv run --active pdoc --skip-errors --html --output-dir=docs livekit
```

<!--BEGIN_REPO_NAV-->
<br/><table>
<thead><tr><th colspan="2">LiveKit 生态</th></tr></thead>
<tbody>
<tr><td>Agents SDK</td><td><b>Python</b> · <a href="https://github.com/livekit/agents-js">Node.js</a></td></tr><tr></tr>
<tr><td>LiveKit SDK</td><td><a href="https://github.com/livekit/client-sdk-js">Browser</a> · <a href="https://github.com/livekit/client-sdk-swift">Swift</a> · <a href="https://github.com/livekit/client-sdk-android">Android</a> · <a href="https://github.com/livekit/client-sdk-flutter">Flutter</a> · <a href="https://github.com/livekit/client-sdk-react-native">React Native</a> · <a href="https://github.com/livekit/rust-sdks">Rust</a> · <a href="https://github.com/livekit/node-sdks">Node.js</a> · <a href="https://github.com/livekit/python-sdks">Python</a> · <a href="https://github.com/livekit/client-sdk-unity">Unity</a> · <a href="https://github.com/livekit/client-sdk-unity-web">Unity (WebGL)</a> · <a href="https://github.com/livekit/client-sdk-esp32">ESP32</a> · <a href="https://github.com/livekit/client-sdk-cpp">C++</a></td></tr><tr></tr>
<tr><td>入门应用</td><td><a href="https://github.com/livekit-examples/agent-starter-python">Python Agent</a> · <a href="https://github.com/livekit-examples/agent-starter-node">TypeScript Agent</a> · <a href="https://github.com/livekit-examples/agent-starter-react">React App</a> · <a href="https://github.com/livekit-examples/agent-starter-swift">SwiftUI App</a> · <a href="https://github.com/livekit-examples/agent-starter-android">Android App</a> · <a href="https://github.com/livekit-examples/agent-starter-flutter">Flutter App</a> · <a href="https://github.com/livekit-examples/agent-starter-react-native">React Native App</a> · <a href="https://github.com/livekit-examples/agent-starter-embed">Web Embed</a></td></tr><tr></tr>
<tr><td>UI 组件</td><td><a href="https://github.com/livekit/components-js">React</a> · <a href="https://github.com/livekit/components-android">Android Compose</a> · <a href="https://github.com/livekit/components-swift">SwiftUI</a> · <a href="https://github.com/livekit/components-flutter">Flutter</a></td></tr><tr></tr>
<tr><td>服务端 API</td><td><a href="https://github.com/livekit/node-sdks">Node.js</a> · <a href="https://github.com/livekit/server-sdk-go">Golang</a> · <a href="https://github.com/livekit/server-sdk-ruby">Ruby</a> · <a href="https://github.com/livekit/server-sdk-kotlin">Java/Kotlin</a> · <a href="https://github.com/livekit/python-sdks">Python</a> · <a href="https://github.com/livekit/rust-sdks">Rust</a> · <a href="https://github.com/agence104/livekit-server-sdk-php">PHP（社区）</a> · <a href="https://github.com/pabloFuente/livekit-server-sdk-dotnet">.NET（社区）</a></td></tr><tr></tr>
<tr><td>资源</td><td><a href="https://docs.livekit.io">文档</a> · <a href="https://docs.livekit.io/mcp">文档 MCP 服务</a> · <a href="https://github.com/livekit/livekit-cli">CLI</a> · <a href="https://cloud.livekit.io">LiveKit Cloud</a></td></tr><tr></tr>
<tr><td>LiveKit Server 开源</td><td><a href="https://github.com/livekit/livekit">LiveKit server</a> · <a href="https://github.com/livekit/egress">Egress</a> · <a href="https://github.com/livekit/ingress">Ingress</a> · <a href="https://github.com/livekit/sip">SIP</a></td></tr><tr></tr>
<tr><td>社区</td><td><a href="https://community.livekit.io">开发者社区</a> · <a href="https://livekit.io/join-slack">Slack</a> · <a href="https://x.com/livekit">X</a> · <a href="https://www.youtube.com/@livekit_io">YouTube</a></td></tr>
</tbody>
</table>
<!--END_REPO_NAV-->
