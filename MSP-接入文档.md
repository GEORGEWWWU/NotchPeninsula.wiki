# NotchPeninsula MSP 接入 API

NotchPeninsula 的灵动岛对外暴露为一个 MSP（Model Sensing Protocol）节点：**`notchpeninsula`**。

外部程序连上它之后可以做三件事：

| 能做什么 | 用哪一节 |
|---|---|
| 让灵动岛弹一条通知（可带图标） | [工具 `notify`](#52-notify) / [信号订阅](#9-让灵动岛显示你自己的通知) |
| 读 / 控系统媒体播放 | [工具 `media_status`](#53-media_status) / [工具 `media_control`](#54-media_control) |
| 接收灵动岛自己的系统通知、媒体变化 | [信号 API](#8-信号-api) |

> 本文只讲 `notchpeninsula` 这一个节点。协议本身（信号线格式、握手、心跳、通配符规则）见
> NuGet 上的 [SDK 说明](https://www.nuget.org/packages/ModelSensingProtocol)。

---

## 1. 前置条件

**① 打开开关。** 这个功能是**实验性**的，而且**默认关闭**：

> **设置 → 通用设置 → 「MSP 接入」**（标题后的琥珀色小标签标着「实验性」）

不打开的话节点根本不会启动。开关**改完立刻生效**，不需要重启程序。

默认关闭是有意的：打开后它会**监听一个本地端口**，并让本机任何 MSP 程序都能弹通知、读甚至控制系统媒体 ——
这属于对外暴露的接口面，需要你自己确认。

**② 运行要求。**

| 对端语言 | 要求 |
|---|---|
| C# | .NET 10 SDK |
| Python | Python 3.10 或更高 |

**③ 发现方式：共享目录，零配置。**

节点在共享目录 `~/.msp/nodes` 里写一份自己的声明文件（`notchpeninsula.json`），
同时扫描同一目录发现别人。两边用默认值即可，不需要配任何东西。

---

## 2. 安装 SDK

**C#** —— 已发布在 nuget.org，目前只有 `0.1.0-alpha.1` 这一个预发布版本，所以要显式写 `--version`：

```bash
dotnet add package ModelSensingProtocol --version 0.1.0-alpha.1
```

**Python** —— 参考实现**尚未公开发布**，`pip install msp-py` 装不到，请向 MSP 项目方索取分发包。

> 分发包名是 `msp-py`，但 **import 的名字是 `msp`**（写代码时 `import msp`）。依赖 `watchdog` 会自动装上。

---

## 3. 连接

**Python**

```python
import time
from msp import MSPNode, Preset

node = MSPNode("my_app", preset=Preset.LOCAL_AI)
node.start()

deadline = time.time() + 15
while time.time() < deadline and "notchpeninsula" not in node.connections():
    time.sleep(0.3)
time.sleep(1.5)          # 别急着调用，见第 10 节「首次调用失败」

print(node.call("notchpeninsula", "ping", {}).unwrap())
node.stop()
```

**C#**

```csharp
using Msp.Core;

var node = new MspNode("my_app", Preset.LocalAi);
node.Start();

// 等它出现在邻居列表里，再调（首调注意事项见第 10 节）
Thread.Sleep(3000);
Console.WriteLine(node.Call("notchpeninsula", "ping", new { }).Unwrap());

node.Stop();
```

连上之后可以先自省一下对端能力：

```python
peer = node.peer("notchpeninsula")
peer.tools()      # ['ping', 'notify', 'media_status', 'media_control']
peer.signals()    # 4 条广播信号，见第 8 节
peer.patterns()   # ['msp/request-reply', 'msp/publish-subscribe']
```

> **节点 id 规则**：只能用小写字母、数字、`_` 和 `-`（正则 `[a-z0-9_-]+`）。

---

## 4. 节点能力清单

`notchpeninsula` 在握手时向对端宣告以下清单，可用 `peer.Tools()` / `Signals()` / `Patterns()` / `HasTool()` 读到。

| 项 | 值 |
|---|---|
| `node_id` | `notchpeninsula` |
| 预设 | `LOCAL_SOFTWARE` |
| 模式 | `msp/request-reply`、`msp/publish-subscribe` |
| 能力角色 | `pub`、`sub`、`req`、`rep`（四项齐全） |
| 传输 | `tcp`（仅本地） |
| 发现 | `directory` —— 读 + 写 `~/.msp/nodes` |
| 连接策略 | `eager` —— 发现即连 |
| 工具 | `ping`、`notify`、`media_status`、`media_control` |
| 信号 | `notify.toast.raised`、`notify.notchpeninsula.reminder.raised`、`media.track.changed`、`media.playback.changed` |

> 本节点**不宣告** `msp/multi-round`。它只会同步回一个结果，用不到多轮追问，
> 宣告自己不实现的模式属于对协议撒谎。

---

## 5. 工具 API

工具走 `msp/request-reply`，**点对点**：只有你这一台灵动岛会响应。

> ⚠️ Python 的 `call(peer_id, tool, args, timeout=5.0)` 里 **`args` 是必填的**，
> 没有形参的工具也要传 `{}`。

### 5.1 `ping`

健康检查。无参数。

| 返回字段 | 类型 | 说明 |
|---|---|---|
| `node` | string | 节点 id，固定 `notchpeninsula` |
| `preset` | string | 预设名，固定 `LOCAL_SOFTWARE` |
| `patterns` | string[] | 支持的模式 |
| `capabilities` | string[] | 能力角色 |
| `uptime_sec` | number | 节点已运行秒数 |
| `peers` | string[] | 当前已连接的对端节点 id |

```json
{
  "node": "notchpeninsula",
  "preset": "LOCAL_SOFTWARE",
  "patterns": ["msp/request-reply", "msp/publish-subscribe"],
  "capabilities": ["pub", "sub", "req", "rep"],
  "uptime_sec": 128,
  "peers": ["my_app"]
}
```

### 5.2 `notify`

**让灵动岛弹一条通知。点对点，不广播。**

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `kind` | string | 是 | 显示成通知的「来源」标签 |
| `title` | string | 是 | 标题 |
| `body` | string | 是 | 正文 |
| `content` | array | 否 | 内容块数组，用来给图标，见[第 7 节](#7-内容块与图标) |

```python
node.call("notchpeninsula", "notify", {
    "kind":  "我的应用",
    "title": "构建完成",
    "body":  "3 个任务通过",
    "content": [{"type": "resource_link", "uri": "qq"}],   # 可选：图标
}, timeout=15)
```

返回：

```json
{ "ok": true, "kind": "我的应用", "source": "我的应用",
  "title": "构建完成", "body": "3 个任务通过", "icon": "qq", "blocks": 0 }
```

| 返回字段 | 说明 |
|---|---|
| `ok` | 是否受理。`false` 时另有 `error` 字段 |
| `kind` / `source` | 实际生效的来源标签（`kind` 为空时回退成 `MSP`） |
| `title` / `body` | 实际显示的文本（`title` 为空时会用 `body` 顶上） |
| `icon` | 图标的**描述**，不是 base64 —— 见 [7.3](#73-怎么确认图标有没有认出来) |
| `blocks` | 没能渲染的内容块数量 |

**两个重要语义：**

- **立刻返回，不等通知显示完。** `duration`（停留时长）与「这次调用耗时多久」毫无关系，
  实测给 60 秒也是 0.6 ms。回执语义是「**已受理**」，不是「已显示完」。
- **`content` 是可选的，而且「不带图标」才是最普遍的情况。** 纯文字通知不用给 `content`。

### 5.3 `media_status`

只读当前媒体播放状态。无参数。

| 返回字段 | 类型 | 说明 |
|---|---|---|
| `active` | bool | 是否有活动的媒体会话 |
| `playing` | bool | 是否正在播放 |
| `title` | string | 曲名 |
| `artist` | string | 艺术家 |
| `elapsed` | string | 已播放时长，`m:ss` 文本 |
| `progress` | number | 播放进度，`0.0` ~ `1.0` |

没有任何媒体会话时也会正常返回（不报错）：`active` / `playing` 为 `false`，文本字段为空串，
`elapsed` 为 `"0:00"`，`progress` 为 `0`。

### 5.4 `media_control`

控制媒体播放。

| 参数 | 类型 | 必填 | 取值 |
|---|---|---|---|
| `action` | string | 是 | `toggle`（切换播放/暂停）、`play`、`pause`、`next`、`prev` |

```python
node.call("notchpeninsula", "media_control", {"action": "next"})
```

返回：

```json
{ "ok": true, "action": "next" }
```

- `action` 大小写不敏感，返回值是归一化后的小写形式（`prev` 也接受 `previous`）。
- 媒体引擎没初始化或动作不认识时返回 `{"ok": false, "error": "..."}`。

---

## 6. 通知载荷规范

`notify` 工具的入参，与 `notify.*` 信号的 payload，**共用同一套形状**：

```json
{
  "kind":     "来源标识",
  "title":    "标题",
  "body":     "正文",
  "duration": 6,
  "content":  [ { "type": "resource_link", "uri": "qq" } ]
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `kind` | string | 来源标签。**广播路径**不给就回退成发布者节点 id；**工具路径**不给就是 `MSP` |
| `title` / `body` | string | 文本通道 |
| `duration` | number | 停留秒数，夹到 `1` ~ `60`，默认 `6`。**只在广播路径生效**（工具路径固定 6 秒） |
| `content` | array | 可选富内容通道，见下 |

**文本降级规则**：`title` 与 `body` 都为空时，回头取 `content` 里第一个 `text` 块的文本当正文。
反过来，`title` 为空而 `body` 有内容时，把 `body` 顶上去当标题。

`content` 的元素是 MSP / MCP 的六种内容块（`text` / `image` / `audio` / `resource` / `resource_link` / `blob_ref`）。
宿主按自己的渲染能力取用：**认不出的 `type` 一律跳过，不会让整条通知失败** ——
工具路径会把它计进回执的 `blocks`，广播路径只记日志。
域特定字段（例如系统通知的 `aumid` / `receivedAt`）允许与上面这些并列共存。

---

## 7. 内容块与图标

### 7.1 图标怎么给

**不给图标是最普遍的情况** —— 省略 `content` 就用默认图标。

要给图标，在 `content` 里放一个图像块：

```json
{ "type": "resource_link", "uri": "qq" }
```

```json
{ "type": "image", "data": "<base64>", "mimeType": "image/png" }
```

- `resource_link.uri` **直接当图标来源**，认这四类：内置别名（如 `qq`、`windows`）、
  http(s) 图片链接、`file://` URL、本地文件路径。
- `image` 是内嵌图，`data` 是 base64，`mimeType` 缺省按 `image/png` 处理 —— 不想依赖外部文件时用。

### 7.2 有多个图像块时取哪个

按两级判定：

1. 第一个标了 `annotations.role = "icon"` 的 `image` / `resource_link` 块；
2. 一个都没标，就取**第一个** `image` / `resource_link` 块 ——
   一条**通知**载荷里的图像块，唯一合理的读法就是图标，所以不强迫发送端写注解。

> 想显式指定图标之一时，请给 `image` 块写 `annotations`。
> 注意 `resource_link` 上的 `annotations` 会被 MSP 的解析器丢掉（协议缺口），
> 要标记就用 `image` 块。

### 7.3 怎么确认图标有没有认出来

看 `notify` 回执里的 `icon` 字段：

| 回执里的 `icon` 长什么样 | 含义 |
|---|---|
| `qq` 这类别名 | 认出来了，用了内置图标 |
| `内联图(812 字符)` | 走的是 base64 内嵌图 |
| `(未提供)` | 载荷里没找到图像块，用了默认图标 |

> 图标解析失败**不会**让通知失败，只会静默回退到默认图标。

---

## 8. 信号 API

信号走 `msp/publish-subscribe`。**广播只扇出给已连接的对端** —— 用 `node.connections()` 确认真的连上了。

`notchpeninsula` 会广播 4 条信号，连上就能收到：

| 信号路径 | 什么时候发 | payload |
|---|---|---|
| `notify.toast.raised` | 收到系统通知（Windows Toast） | `kind` / `title` / `body` / `content` / `aumid` / `receivedAt` |
| `notify.notchpeninsula.reminder.raised` | 宿主内部提醒（插件 `PostReminder`） | `kind` / `title` / `body` |
| `media.track.changed` | 换曲 | `title` / `artist` / `app` / `playing` |
| `media.playback.changed` | 播放态变化（播放 / 暂停 / 会话有无） | `active` / `playing` / `title` / `artist` |

订阅（过滤器支持 `*` 匹配单段、`**` 匹配任意段）：

```python
@node.on("notify.**")
def on_notify(sig):
    print(sig.path, sig.payload)

@node.on("media.**")
def on_media(sig):
    print(sig.path, sig.payload)
```

`notify.toast.raised` 的完整示例（`content` 里是通知图标）：

```json
{ "kind": "微信",
  "title": "张小明",
  "body": "在吗？",
  "content": [{"type": "image", "data": "<base64>", "mimeType": "image/png",
               "annotations": {"role": "icon"}}],
  "aumid": "WeChat.exe",
  "receivedAt": "2026-10-08T13:08:18Z" }
```

**两点说明：**

- `notify.notchpeninsula.reminder.raised` 比另外三条多一段应用名。前三条的实体
  （`toast` / `track` / `playback`）是系统里客观存在、换个软件也讲得通的来源；
  而「提醒」是 NotchPeninsula 自己的插件 API 概念，别的软件没有。
  写成 `notify.reminder.raised` 等于把私有概念伪装成通用信号，对端没法判断这是不是标准通知。
  加一段应用名后语义变成「notify 域下、来源是 notchpeninsula 的提醒」，仍然落在 `notify.**` 里，
  对端用一个过滤器就能全收。
- `media.*` 信号**只报事件级变化**（换曲 / 播放态翻转）。进度、歌词这类每 250 ms 就动的量不广播，
  否则广播会被刷屏；要拿当前状态请直接调 [`media_status`](#53-media_status) 工具。
  `media.*` 不走上面那套 notify 形状，就是表里那几个域字段。

---

## 9. 让灵动岛显示你自己的通知

往 `notify.**` 发一条就行，**任意深度**都可以：

```python
node.publish("notify.myapp.done", {
    "kind":  "我的应用",
    "title": "构建完成",
    "body":  "3 个任务通过",
})
```

它会按[第 6 节](#6-通知载荷规范)那套载荷解析，然后显示在岛上。`duration` 在这里可以自定义（1~60 秒）。

**两条路别搞混：**

| 你想干什么 | 用哪个 |
|---|---|
| 只让这一台岛弹一下 | [`notify` **工具**](#52-notify) —— 点对点，不广播 |
| 让所有订阅者都看得见 | `publish("notify.<实体>.<动作>")` |

> ⚠️ **别把收到的对端通知再转发出去。** 两个都订阅了 `notify.**` 的节点如果都这么做，
> 会互相转发对方的通知直到无限循环。接收侧不转发，只显示。

---

## 10. 故障排查

### 首次调用报「连接断开」或超时

**同一个根因**：两侧都是 `eager`（发现即连），协议层会做一次连接去重、只保留其中一条。
关键点是 —— **去重本身不花时间**（实测「建立」与「关闭」落在同一个瞬间），
但 **「连接出现」早于「连接稳定」**：`connections()` 刚变成非空的那一刻去重还没生效，
此时调用就可能走在被关掉的那条上。

**对策是「等稳定 + 首调重试」两道：**

```python
# ① 等到连接集合连续 1 秒不再变化（变空也算稳定：下一次 call 会干净地重新拨一次）
def wait_settled(hold=1.0, timeout=6.0):
    deadline, last, since = time.monotonic() + timeout, None, None
    while time.monotonic() < deadline:
        cur = tuple(sorted(node.connections()))
        now = time.monotonic()
        if cur != last:
            last, since = cur, now
        elif since is not None and now - since >= hold:
            return
        time.sleep(0.1)

# ② 首调再重试一次兜底
for i in range(3):
    r = node.call("notchpeninsula", "ping", {}, timeout=10)
    if not r.is_error:
        break
    time.sleep(1.0)
```

节点侧的 `eager` 策略是「本机软件」这个角色的定位，不要为了躲它改成 `lazy`。

### 调用失败怎么判

**失败不是 `is_error`。** 工具失败返回 `{"ok": false, "error": "…"}`，而 `is_error` 一直是 `false`。
**判失败请看 `structured.ok`。**

### 图标没出来

见 [7.3](#73-怎么确认图标有没有认出来)：看回执的 `icon` 字段。
解析失败不会让通知失败，只会回退默认图标。

### 没收到广播

广播**只扇出给已连接**的对端。用 `node.connections()` 确认 `notchpeninsula` 真的在里面。
另外确认设置里的「MSP 接入」开关是打开的 —— 关着的话节点根本没启动。

### 通知显示了但来源栏是「插件提醒」

说明对端节点没给 `kind`，且它走的是宿主内部提醒通道。走 `notify` 工具或
`publish("notify.*")` 时请带上 `kind`。

---

## 11. 限制与已知代价

- **开关打开后，宿主那个 250 ms 的媒体采样器会常驻**（本节点对媒体事件是常驻订阅）。
  这是为「接收 `media.*` 广播」付出的持续开销；关掉开关即退订、采样归零。
- **系统通知广播里的图标可能是兜底图标**：一条通知会发两帧（先兜底图标抢时间、后补真实图标），
  但本节点只在首帧广播，不重复发第二帧。
- **没有媒体进度流**，只有事件级广播；需要当前进度请轮询 `media_status`。
- **`notify` 工具是点对点的**，不会转发给其它节点；跨节点转发要自己 `publish`，
  并注意第 9 节的回声警告。
- 传输目前只有**本地 TCP**，而且发现依赖**本机**共享目录 `~/.msp/nodes` ——
  也就是说实际只能与同一台机器上的节点互联，跨机不在本节点范围内。
