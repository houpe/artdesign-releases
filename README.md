<div align="center">

# artdesign

**本地优先的设计工作台：风格、原型、需求文档，收在一处，交给任意 Agent。**

[![下载](https://img.shields.io/badge/下载-macOS%2014%2B-111111?style=flat-square)](../../releases/latest)
[![License](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](../../releases/latest)

</div>

![风格库](docs/screenshots/02-styles.jpg)

## 这是什么

artdesign 是一个 macOS 原生应用（SwiftUI），把设计师和产品经理日常要用的几样东西放在一个本地工作台里：

- **风格库**：每套风格是一份 `DESIGN.md`（配色、字体、圆角、组件规则），任意 Coding Agent 都能直接读取并按它写页面
- **提取风格**：内置浏览器打开任意网页，一键抽出配色、字体、圆角、阴影与布局骨架，生成新的 `DESIGN.md`
- **复刻页面**：多页收集网页 / 截图 / HTML，一键生成 1:1 复刻提示词，放进「我的设计」继续改字、评论、切换页面
- **新建设计**：选风格、写需求、加参考图，生成第一屏；没有 Key 时直接给出可复制给 Agent 的提示词
- **需求文档**：标准 PRD / 一页纸 / 埋点 / 迭代说明四套模板，Markdown 编辑与预览，可绑定到设计
- **连接 Agent**：App 自身就是 MCP 服务器，一键接入 22 个 Agent

所有数据都是本地文件，保存在 `~/Documents/artdesign`，不上传。

## 安装

1. 从 [Releases](../../releases/latest) 下载 `artdesign-x.y.z.dmg`
2. 拖进「应用程序」
3. 首次打开：右键 App → 打开（未公证）

要求 macOS 14+，Apple Silicon。

## 截图

| 提取风格 | 新建设计 |
| --- | --- |
| ![提取风格](docs/screenshots/06-fork.jpg) | ![新建设计](docs/screenshots/07-new-design.jpg) |

| 文档模板 | 连接 Agent |
| --- | --- |
| ![文档模板](docs/screenshots/10-templates.jpg) | ![连接 Agent](docs/screenshots/12-agent.jpg) |

## 连接 Agent（MCP）

App 自身是 MCP stdio 服务器：

```bash
/Applications/artdesign.app/Contents/MacOS/artdesign --mcp
```

提供 14 个工具：`list_styles` / `get_style` / `list_elements` / `list_inspirations` / `create_prototype` / `add_page` / `revise_prototype` / `get_prototype` / `list_prototypes` / `list_designs` / `read_design` / `list_docs` / `get_doc` / `write_doc`。

在 App 的「连接 Agent」页点「接入」，会按各 Agent 自己的配置格式写入，其它配置原样保留：

| Agent | 配置文件 |
| --- | --- |
| Claude Code | `~/.claude.json` |
| Claude 桌面版 | `…/Claude/claude_desktop_config.json` |
| OpenCode | `~/.config/opencode/opencode.json` |
| Codex · Grok Build | `~/.codex/config.toml` · `~/.grok/config.toml` |
| Gemini CLI · Cursor · Windsurf · ZCode · Qoder · Trae · Antigravity | 各自 `mcpServers` |
| OMP · Pi · Factory Droid · WorkBuddy · CodeBuddy · Kimi | 各自 `mcp.json` |
| VS Code | `…/Code/User/mcp.json` |
| GitHub Copilot CLI | `~/.copilot/mcp-config.json` |

接入后对 Agent 说：「用 artdesign 的『墨白极简官网』风格做一个落地页」。

## 浏览器插件

安装包自带 Chromium 插件（Chrome / Edge / Arc / Brave 通用）：

1. artdesign → 设置 → 浏览器插件 →「安装到浏览器」
2. 浏览器打开 `chrome://extensions`，开启「开发者模式」
3. 「加载已解压的扩展程序」，选择「导出插件文件夹」导出的目录

之后在任意网页点插件图标：**Fork 页面** 存进「我的设计」，**提取风格** 生成 `DESIGN.md`。需要登录的页面也能用。

## 数据目录

```
~/Documents/artdesign/
  styles/<slug>/        DESIGN.md · preview.html · meta.json
  prototypes/<slug>/    index.html · meta.json · comments.json
  docs/<slug>/          doc.md · meta.json
  doc-templates/<slug>/ template.md · meta.json
```

## 反馈

遇到问题请到 [Issues](../../issues) 附上系统版本和截图。
