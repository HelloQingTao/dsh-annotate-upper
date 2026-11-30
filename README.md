# dsh-annotate-upper

**English | [中文](#中文)**

Element annotation and review panel for the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Desktop and web client. Open a local app you are already running, click the elements you want changed, write a note on each, and send the whole review to the conversation as one structured block.

> This package (`dsh-annotate-upper`) is a fork of [alaliqing/dsh-annotate](https://github.com/alaliqing/dsh-annotate), maintained at [HelloQingTao/dsh-annotate-fork](https://github.com/HelloQingTao/dsh-annotate-fork).

## Install

With the Desktop or web CLI and Node.js 20+ available:

```sh
dsh plugin --profile desktop add dsh-annotate-upper@0.1.15-fork.1
```

Replace `desktop` with your profile name if needed. After the current task finishes, restart that profile and refresh the browser, then open **Annotations** from the right sidebar (or press `⌘/Ctrl⇧B`).

## What you get

- A sidebar tab (**Annotations**, `⌘/Ctrl⇧B`) listing the local development servers that are actually running, with page titles, refreshed every five seconds.
- Each app opens on its own isolated loopback preview origin, at its original paths, so root-absolute assets, SPA routes and WebSocket upgrades just work.
- Click an element to write a note. Markers follow the element through window and nested scrolling, resizing and layout shifts, and hide when the element is clipped or gone.
- Mark mode keeps native vertical and horizontal scrolling.
- **Send annotations** sends the review alone; **Add to composer** merges it into your draft. A rejected send keeps the annotations, and your draft and attachments are never sent by accident.
- Compact feedback: original URL, full notes and element locators.
- English and Chinese, switchable in the toolbar.

## Compatibility

Chromium is the validated browser. A restartable, local DeepSeek Harness Desktop or web client is required. Local development only: proxy targets are restricted to loopback.

## Package contents

| File | Role |
| --- | --- |
| `lib/index.js` | Host half: discovery, the loopback preview proxy, the host API |
| `lib/client.js` | Client half: the sidebar tab |
| `lib/shim.js` | Injected into previewed documents: URL and socket mapping, navigation reports |
| `lib/overlay.js` | Injected into previewed documents: picking, markers, comment cards |
| `cordis.patch.yml` | Bundle layer that activates the plugin automatically |

## License

MIT.

---

## 中文

用于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 桌面端与 Web 客户端的「页面批注」面板。打开一个你正在运行的本地应用，点选想改的元素，逐个写批注，然后把整份批注作为一条结构化信息发回会话。

> 本包（`dsh-annotate-upper`）是 [alaliqing/dsh-annotate](https://github.com/alaliqing/dsh-annotate) 的 fork，维护在 [HelloQingTao/dsh-annotate-fork](https://github.com/HelloQingTao/dsh-annotate-fork)。

### 安装

需要桌面端或 Web 的 CLI 以及 Node.js 20+：

```sh
dsh plugin --profile desktop add dsh-annotate-upper@0.1.15-fork.1
```

如果你用的 profile 不叫 `desktop`，把命令里的 `desktop` 换成你的 profile 名。当前任务结束后重启该 profile 并刷新浏览器，然后在右侧栏打开 **Annotations**（或按 `⌘/Ctrl⇧B`）。

### 功能

- 右侧栏新增 **Annotations** 标签页（`⌘/Ctrl⇧B`），每 5 秒刷新一次，列出本机真正在跑的本地开发服务及其页面标题。
- 每个应用在独立的回环预览源上打开，沿用原始路径，根路径绝对资源、SPA 路由和 WebSocket 升级都能正常工作。
- 点击元素即可写批注；标记会跟随元素滚动、缩放和布局变化，元素被裁掉或消失时自动隐藏。
- 标注模式下保留原生竖向与横向滚动。
- 「Send annotations」只发送批注；「Add to composer」把它合并进你的草稿。发送失败会保留批注，草稿和附件不会被误发。
- 反馈紧凑：原始 URL、完整批注和元素定位符。
- 支持中英文，可在工具栏切换。

### 兼容性

已验证浏览器为 Chromium；需要可重启的本地 DeepSeek Harness 桌面端或 Web 客户端。仅限本地开发：代理目标限制在回环地址。

### 文件构成

| 文件 | 作用 |
| --- | --- |
| `lib/index.js` | 宿主半：服务发现、回环预览代理、宿主 API |
| `lib/client.js` | 客户端半：侧栏标签页 |
| `lib/shim.js` | 注入被预览的文档：URL 与 socket 映射、导航上报 |
| `lib/overlay.js` | 注入被预览的文档：选取、标记、批注卡片 |
| `cordis.patch.yml` | 自动激活插件的 bundle 层 |

### 许可证

MIT。
