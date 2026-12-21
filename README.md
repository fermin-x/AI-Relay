<div align="center">
  <img src="docs/images/relay.svg" width="76" height="76" alt="">
  <h1>AI-Relay · 任务接力台</h1>
  <p><strong>换个 AI 助手，从上次停下的地方继续。</strong></p>
  <p>Local-first task handoffs for Codex, Cursor, Kiro, TRAE and other AI assistants.</p>
  <p>
    <a href="https://github.com/fermin-x/AI-Relay/archive/refs/heads/main.zip"><strong>下载 ZIP</strong></a> ·
    <a href="./快速上手.md">使用手册</a> ·
    <a href="./templates/">任务模板</a> ·
    <a href="./README.en.md">English</a>
  </p>
</div>

在 Codex 里写完初稿，换到 Cursor 复核，过几天又想用 Kiro 或 TRAE 接着改。**最新稿在哪？哪些结论已经核实？接下来该做什么？**

AI-Relay 把这些信息写进每个任务自己的 `PROJECT.md`。下一位助手读取这份记录和对应文件就能继续。你可以用本地网页查看所有任务，也可以直接用文本编辑器维护记录。无需安装依赖、启动服务器或配置 API Key。

[![任务接力台实拍。左侧列出编码、Git 维护、视频与写作任务，右侧显示写作示例的下一步、交接口令和已完成的两项计划。](docs/images/dashboard.png)](docs/images/dashboard.png)

## 第一次接力，试着续写一份初稿

1. [下载 ZIP](https://github.com/fermin-x/AI-Relay/archive/refs/heads/main.zip) 并解压。双击 `项目总览.html`，在「演示」里选择 `writing-demo`。这份[初稿](projects/writing-demo/drafts/guide-v1.md)还剩两处「待补」。
2. 点「连接任务库」，选择同时包含 `AGENTS.md` 和 `projects/` 的根目录。刷新网页时会尝试自动读取原任务库。若浏览器需要授权，点「重新连接」。[刷新后只看到内置预览怎么办？](./快速上手.md#刷新后如何找回已保存的任务)
3. 用两个能读写本地文件的 AI 工具先后打开**同一份解压目录**。也可以在同一个工具里开两个独立会话，按顺序试用。

**工具 A · 写完第一处，留下交接记录**

```text
先读根目录 AGENTS.md，接手 writing-demo。保留 guide-v1.md，
在 drafts/guide-v2.md 补完“怎样从一个工具切换到另一个”。
然后交接 writing-demo，把新稿路径和剩下的一处待补写进任务记录。
```

等 A 保存并停止编辑。在网页点「刷新」，确认「资料与成果」里出现了第二版，再打开另一个工具。

**工具 B · 在新会话接手，无需粘贴上一段对话**

```text
先读 AGENTS.md，接手 writing-demo。告诉我最新稿件是哪一版、还有哪处待补。
核对文件后，从最新稿继续补完“怎样确认接手成功”，另存为 drafts/guide-v3.md。
最后交接 writing-demo，记录尚未完成的核验。
```

**怎样算接力成功？** B 能找到第二版，第三版保留了 A 写的切换步骤，并补上了接手核验方法。你可以在 `projects/writing-demo/drafts/` 对照三份稿件。

## 看看其他任务怎么交接

| 场景 | 下一位助手需要知道什么 | 打开示例 |
| --- | --- | --- |
| 编码 | 改动边界、编码规范、测试命令和未测项 | [发布清单按状态筛选](projects/coding-demo/PROJECT.md) |
| Git 维护 | 分支、工作区状态、风险和待确认操作 | [发布前的 Git 变更核对](projects/git-demo/PROJECT.md) |
| 视频创作 | 镜头编号、时间码、素材和下一个待改镜头 | [30 秒短片分镜](projects/video-demo/drafts/shots-v1.md) |
| 调研 | 证据来源、版本取舍、已经交付的文件 | [AI 概念与调用关系图谱](projects/ai-atlas/PROJECT.md) |
| 写作 | 最新稿、引用、剩余意见和交付条件 | [跨工具交接指南](projects/writing-demo/PROJECT.md) |

## 用在自己的项目里

点「新建任务」，输入名称并选择[任务类型](templates/)。网页自动生成编码，例如 `coding-20261218143025123`。点击「工作文件位置」可直接粘贴路径，留空就用本任务目录。点「保存任务」或按 Ctrl + Enter，未连接时选择任务库根目录即可建档。

编码任务可以从[编码规范库](standards/README.md)多选 13 组技术栈规范和 8 项通用约束。点「识别技术栈」选择本地代码目录，核对勾选结果，按需补充要求。约束随任务保存到 `PROJECT.md`，供下一个工具按模块检查和交接。

也可以直接让助手建档。下面的例子指定了便于记忆的编号。

```text
先读 AGENTS.md，新建编码任务 order-filter，归属“订单服务”。
目标是按订单状态筛选列表。保持现有接口不变，补充空结果测试。
先登记目标、范围、编码约束和计划，未确认的项标为待确认，暂不改代码。
```

之后在旧工具里说 `交接 order-filter`，在新工具里说 `接手 order-filter`。面板也能复制这两条口令。现有代码仓库、视频工程和素材可以留在原处，详见[外部工作区入口](外部工作区入口.md)。

| 文件 | 用途 |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | 约定接手、核对、备份与写回流程 |
| `projects/<id>/PROJECT.md` | 当前目标、范围、计划、验证结果和下一步 |
| `SOURCES.md` 和 `DECISIONS.md` | 在任务目录中保留证据来源与选择理由 |
| `drafts/` · `deliverables/` · `history/` | 分开保存过程稿、交付件和旧版任务记录 |

## 使用边界

- **聊天记录**　面板不会读取其他工具的聊天历史。助手需要能读取任务文件。如果工具无法访问本地目录，可用「无文件权限版」，检查内容后再复制给它。
- **多人或多工具编辑**　同一任务一次只让一个工具写入。网页保存前会检查版本，编辑已有记录时会备份旧版 `PROJECT.md`。代码和稿件请另外保留版本。
- **隐私**　使用自己的任务时，建议在私人副本里工作。请勿把密钥、客户资料、私人草稿或本地任务历史推送到公开仓库。

遇到接力中断？欢迎[提交问题](https://github.com/fermin-x/AI-Relay/issues)，说明使用的工具、浏览器、操作步骤和预期结果。请先去除私人信息。
