# StoryWeave MCP

[English](./README.md) · [连接与连续性指南（英文）](./GUIDE.md)

**把你的 AI 助手连接到你自己的 StoryWeave 项目。**

[StoryWeave（织文）](https://story-weave.online/landing/) 是一个由作者掌控的长篇小说创作工作台：大纲、世界观与人物连贯性、章节计划、稿件管理。书由你来写，StoryWeave 帮你规划并保持前后一致。它不是 AI 代写工具，也不提供一键生成整本书。

**StoryWeave MCP** 是 StoryWeave 官方的远程 [Model Context Protocol](https://modelcontextprotocol.io) 服务。连接并授权后，支持 MCP 的助手（例如 Cursor、Grok Bot、豆包桌面端、WorkBuddy）可以直接读取你已保存的项目、大纲、章节计划、章节正文、人物卡和设定库，不必再在 StoryWeave 和助手之间来回复制粘贴。获得写入权限后，它还可以新建、修改和删除人物卡与设定库条目。

> 本仓库只包含文档和配置示例，**不包含** StoryWeave 服务端源码。StoryWeave MCP 由 StoryWeave 托管，无需在本地安装或运行任何程序。

## 远程 MCP 地址

```text
https://story-weave.online/api/mcp
```

- **传输方式：** Streamable HTTP（远程 MCP）。
- **认证方式：** OAuth 2.0 授权码流程，带 PKCE（S256）。MCP 客户端会打开 StoryWeave 的登录与授权页面，你用自己的 StoryWeave 账号登录并确认授权。
- **无需 API Key：** 不需要创建、粘贴或在配置文件里保存任何 API Key、令牌或客户端密钥。
- **只能访问你自己的项目：** 连接只能访问你登录的那个 StoryWeave 账号下的项目。

### 授权范围（scope）

StoryWeave MCP 公开了两个 OAuth 授权范围（见公开元数据 [`/.well-known/oauth-protected-resource`](https://story-weave.online/.well-known/oauth-protected-resource)）：

| 授权范围 | 允许的操作 |
| --- | --- |
| `read` | 读取你已保存的项目、大纲、章节计划、章节、人物卡和设定库条目。 |
| `library:write` | 新建、修改和删除人物卡与设定库条目。**不能**写入大纲、章节计划或正文。 |

授权前请仔细查看授权页面。如果连接没有 `library:write`，写入类工具无法修改任何内容。

## 可用工具

线上服务目前提供 **18 个工具**：12 个读取工具和 6 个写入工具。

### 读取工具（`read`）

| 工具 | 作用 |
| --- | --- |
| `list_projects` | 列出你未归档的项目摘要，不含大纲、计划或正文。 |
| `get_project` | 读取一个未归档项目，返回已保存的项目基础信息各项字段。故事前提（premise）分页返回。 |
| `get_outline` | 读取已保存的当前大纲，分页返回。 |
| `get_chapter_plan` | 读取已保存的当前章节拆分计划，分页返回。 |
| `get_plan_job` | 读取当前待处理或进行中的章节拆分任务（如有）。这不是正文生成进度。 |
| `list_chapters` | 列出章节摘要、状态和已保存正文字数，不返回正文。 |
| `get_saved_chapter` | 读取某一章已保存的正文，分页返回。不包含编辑区未保存的内容。状态为 `done` 只表示保存时的状态，不代表已定稿。 |
| `list_characters` | 列出人物卡摘要：姓名、角色定位、性别和更新时间。 |
| `get_character` | 读取一张已保存的人物卡，包括别名和人物小传，分页返回。 |
| `list_codex` | 列出设定库条目摘要：标题、类型、绑定章节、标签和字数，可按条目类型筛选。 |
| `get_codex` | 读取一条已保存的设定，分页返回。 |
| `get_connection` | 查看当前连接使用的账号、已授予的授权范围和授权时间，不会返回令牌或密钥。 |

### 写入工具（`library:write`）

| 工具 | 作用 |
| --- | --- |
| `create_character` | 新建一张人物卡（`name` 必填）。 |
| `update_character` | 只修改人物卡中传入的字段。 |
| `delete_character` | 删除一张人物卡。 |
| `create_codex` | 新建设定库条目（`title`、`content`、`entryType` 必填）。 |
| `update_codex` | 只修改设定库条目中传入的字段。 |
| `delete_codex` | 删除一条设定。 |

**冲突保护：** `update_*` 和 `delete_*` 必须带上上次读取时返回的 `contentVersion`。如果这条内容之后在 StoryWeave 里被改过，写入会被拒绝，而不会覆盖较新的内容。

MCP 目前没有写入大纲、章节计划或正文的工具，也没有生成文本的工具。

## 快速接入

所有客户端只需要填写这个地址：

```text
https://story-weave.online/api/mcp
```

### Cursor

把下面的配置加入全局 MCP 配置（`~/.cursor/mcp.json`）或项目配置（`.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "storyweave": {
      "url": "https://story-weave.online/api/mcp"
    }
  }
}
```

保存后，在 Cursor 的 MCP 设置中连接 **storyweave**。Cursor 提示认证时，在浏览器中登录 StoryWeave 并确认授权。

### Grok Bot

StoryWeave **尚未上架 Grok Bot 插件目录**，需要作为自定义远程 MCP 添加。可以把下面这段话发给你的 Bot：

```text
Please add a custom remote MCP server named StoryWeave at
https://story-weave.online/api/mcp
```

也可以在 Grok Bot 的已连接应用设置中（**Connect apps → Add a custom connector**）自行添加同一地址。随后按提示登录 StoryWeave 并确认授权。

### 豆包桌面端

自定义 MCP 连接器可在**豆包桌面端**使用。根据用户反馈，豆包手机端看不到这个自定义的 StoryWeave 连接器。

1. 在豆包桌面端打开 **技能 · 连接器 · 伙伴**。
2. 选择 **新建 → 新建自定义连接器**。
3. 名称填 `StoryWeave`，传输类型选 **HTTP**，服务器 URL 填 `https://story-weave.online/api/mcp`。自定义 Headers 留空：StoryWeave 使用 OAuth 登录授权，不需要 API Key。
4. 保存并启用连接器，按提示登录 StoryWeave 并确认授权。

豆包桌面端在重启应用后，可能会要求你重新确认授权。

### WorkBuddy

WorkBuddy（个人版）支持自定义连接器。可以在 **连接器 → 自定义连接器** 中添加，也可以写入个人配置文件 `~/.workbuddy/mcp.json`：

```json
{
  "mcpServers": {
    "StoryWeave": {
      "type": "streamableHttp",
      "url": "https://story-weave.online/api/mcp",
      "name": "StoryWeave"
    }
  }
}
```

不需要填写请求头、Client ID、Client Secret 或令牌。按提示登录 StoryWeave 并确认授权。WorkBuddy 在重启应用后，可能会要求你重新确认授权。

### 其他 MCP 客户端

任何支持**远程 Streamable HTTP 且支持 OAuth** 的 MCP 客户端，原则上都可以用同一地址连接。添加远程服务器 `https://story-weave.online/api/mcp`，然后在浏览器中完成 StoryWeave 登录与授权。不同客户端添加远程服务器的方式不同，也并非所有客户端都已与 StoryWeave 实测过。

### 检查连接

对助手说：*“用 StoryWeave 检查当前连接，然后列出我的项目。”* 连接正常时，`get_connection` 会返回你账号的连接信息，`list_projects` 会返回你的项目列表。

## 隐私与安全

- **稿件始终保存在你的 StoryWeave 账号中。** MCP 工具读取的是你自己项目里已保存的内容，连接不会让任何内容公开。
- **由你本人授权。** 访问权限通过登录后的 StoryWeave OAuth 授权页面授予，你的 StoryWeave 密码不会提供给 MCP 客户端。
- **内容会进入助手的服务方。** MCP 工具返回的内容会交给你所连接的 AI 助手，并按该服务方的条款和隐私政策处理。
- **最小权限。** 读取需要 `read`；修改人物卡或设定库需要 `library:write`。MCP 不能修改大纲、章节计划或正文。
- **不用时断开。** 不再使用时，可在 MCP 客户端中移除或停用 StoryWeave 连接器。
- **本仓库不含任何秘密信息。** 这里只有文档和配置示例，没有源码、令牌、客户端密钥或用户数据。

## 常见问题排查

| 问题 | 检查方法 |
| --- | --- |
| 客户端连接失败 | 确认地址与 `https://story-weave.online/api/mcp` 完全一致，并且使用 `https`。 |
| 登录或授权没有完成 | 先在同一浏览器中登录 StoryWeave，再从客户端重新发起连接。 |
| 写入工具失败 | 连接可能没有 `library:write` 授权范围，可用 `get_connection` 查看。 |
| 修改或删除被拒绝 | 该内容在读取之后被改过。重新读取，并用新的 `contentVersion` 重试。 |
| 找不到某个项目 | 已归档的项目和属于其他账号的项目，无法通过 MCP 看到。 |

## 相关链接

- 连接与连续性指南（英文）：[GUIDE.md](./GUIDE.md)
- StoryWeave（简体中文）：https://story-weave.online/landing/
- StoryWeave（English）：https://story-weave.online/en/landing/
- 问题反馈与功能建议：请在本仓库的 Issues 中提交。

请**不要**在 Issue 中粘贴密码、令牌、正文或其他隐私信息。

## 许可证

本仓库中的文档和配置示例采用 [MIT License](./LICENSE)。该许可证仅适用于本仓库，不适用于 StoryWeave 网站服务。
