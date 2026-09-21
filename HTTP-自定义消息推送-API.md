NotchPeninsula (灵动岛) 在后台运行期间，会持续开启一个轻量级的本地 HTTP 监听服务。你可以通过向本地端口发送特定的 JSON 数据，将任何你想要的文本或通知推送到灵动岛上显示。

这使得它可以无缝对接各类自动化工具（如 Python 脚本、按键精灵、Tasker）、第三方消息转发服务（如 NSDPRO PostForwarder），或者你自己编写的任何程序。

## 接口详情

- **请求地址**: `http://127.0.0.1:47300/api/activities/`
- **请求方式**: `POST`
- **Content-Type**: `application/json`

## 请求参数 (JSON)

程序会对接收到的原始数据进行 JSON 解析。为了兼容性，程序底层会自动修复非法的反斜杠转义。

| 字段名 | 类型 | 说明 | 默认值 |
| :--- | :--- | :--- | :--- |
| `kind` | String | 消息类型，将作为灵动岛顶部的应用名称 (AppName) 显示。 | `"手机消息"` |
| `title` | String | 通知的主标题。 | `""` (空字符串) |
| `subtitle` | String | 通知的副标题或正文内容，将映射为显示的 Body。 | `""` (空字符串) |
| `icon` | String | 自定义图标。支持「内置别名 / 图片链接 / 内联 base64 / 本地文件路径」四种写法，详见下一节。 | `""`（使用程序预设的通知图标） |

*提示：每次收到合法的请求时，系统会自动赋予该消息一个基于当前运行时间的动态通知 ID，强制触发灵动岛的 UI 渲染更新。*

## 自定义图标 (`icon`)

默认情况下，灵动岛使用程序预设的通知图标。想让消息显示你自己的图标，在 JSON 里加一个 `icon` 字段即可。
程序会按字段内容自动识别下面四种写法，**任选一种**：

| 写法 | 示例 | 说明 |
| :--- | :--- | :--- |
| 内置别名 | `"icon": "qq"` | 使用程序内置的图标，可用别名见下表。 |
| 图片链接 | `"icon": "https://example.com/icon.png"` | 程序自动下载并缓存（3 秒超时、单张上限 4MB）。断网或链接失效时回退预设图标。 |
| 内联图 | `"icon": "data:image/png;base64,iVBORw0KGgo..."` | 也可以直接传纯 base64 串。不依赖网络，最稳；代价是请求体变大。 |
| 本地文件路径 | `"icon": "C:/icons/wechat.png"` | 仅当图标文件在本机时可用。**推荐用正斜杠**，见下方说明。 |

**内置别名**（不区分大小写）：

| 别名 | 对应图标 |
| :--- | :--- |
| `qq` | QQ |
| `bilibili` / `bili` | 哔哩哔哩 |
| `chrome` | Chrome |
| `edge` | Edge |
| `potplayer` | PotPlayer |
| `windows` / `wintoast` / `default` | 程序预设的通知图标 |

> 想让某个 App 名也能当别名用，把 `wechat-icon.png` 这样的图片丢进程序目录的 `data/image/` 即可
> （命名规则 `<别名>-icon.png` 或 `<别名>-logo.png`），无需修改程序。

关于图标的几个行为：

- **异步加载**：消息会先用预设图标立刻弹出来，图标解析完成后再自动换成你的图。所以下载图片**不会延迟消息出现**。
- **失败静默回退**：路径不存在、链接打不开、base64 不合法、别名没有对应图片……任何一种失败都只是继续用预设图标，不影响消息本身显示。
- **自动缩放**：超过 112px 的图片会自动等比缩小（岛上实际只画 28px），放心传大图。
- **容错**：`icon` 字段缺失、或类型不是字符串（比如误写成数字）时，只忽略图标，消息照常显示。

> ⚠️ **关于本地路径的反斜杠**：程序为兼容非标准 JSON，会把请求里的反斜杠统一加倍。
> 因此本地路径**建议统一用正斜杠** `C:/icons/a.png`（Windows 上完全等价），
> 写 `C:\icons\a.png` 或 `C:\\icons\\a.png` 都可能出现识别不到的意外。

## 响应结果

如果消息成功接收并解析，接口将返回 HTTP 200 状态码，并附带以下 JSON 响应：

```json
{
  "ok": true
}
```

## 调用示例

1. 基础推送（PowerShell）

```shell
Invoke-RestMethod -Uri "http://127.0.0.1:47300/api/activities/" -Method POST -ContentType "application/json; charset=utf-8" -Body '{"kind": "桌面自动化","title": "任务完成","subtitle": "文件备份已于 14:00 结束"}'
```

2. 带自定义图标（PowerShell）

```shell
# ① 内置别名
Invoke-RestMethod -Uri "http://127.0.0.1:47300/api/activities/" -Method POST -ContentType "application/json; charset=utf-8" -Body '{"kind":"系统监控","title":"CPU 温度警告","subtitle":"当前温度已超过 80°C","icon":"qq"}'

# ② 本地文件（注意用正斜杠）
Invoke-RestMethod -Uri "http://127.0.0.1:47300/api/activities/" -Method POST -ContentType "application/json; charset=utf-8" -Body '{"kind":"下载完成","title":"任务结束","subtitle":"文件已保存","icon":"C:/icons/wechat.png"}'

# ③ 图片链接
Invoke-RestMethod -Uri "http://127.0.0.1:47300/api/activities/" -Method POST -ContentType "application/json; charset=utf-8" -Body '{"kind":"服务器告警","title":"磁盘空间不足","subtitle":"剩余 3%","icon":"https://example.com/warn.png"}'
```

3. 使用 Python（配合 requests 库）

```python
import base64
import requests

URL = "http://127.0.0.1:47300/api/activities/"

# ① 内置别名
requests.post(URL, json={
    "kind": "系统监控",
    "title": "CPU 温度警告",
    "subtitle": "当前温度已超过 80°C，请注意散热",
    "icon": "qq",
})

# ② 内联 base64（把本地图片读进来，不依赖网络）
with open(r"C:\icons\wechat.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

requests.post(URL, json={
    "kind": "微信",
    "title": "新消息",
    "subtitle": "在吗？",
    "icon": "data:image/png;base64," + b64,
})

# ③ 图片链接
requests.post(URL, json={
    "kind": "服务器告警",
    "title": "磁盘空间不足",
    "subtitle": "剩余 3%",
    "icon": "https://example.com/warn.png",
})
```

4. 搭配 NSDPRO PostForwarder (手机消息转发)

你可以直接使用第三方工具 [NSDPRO PostForwarder](https://github.com/ShiguangMeng/NSDPRO-PostForwarder)。它能在电脑端监听指定端口，接收手机端的 POST 请求，提取内容并自动 URL 解码后，直接转发至本接口 [http://127.0.0.1:47300/api/activities](http://127.0.0.1:47300/api/activities)，实现手机短信、App 通知在电脑灵动岛的实时显示。

> 该工具只转发 `kind` / `title` / `subtitle`，不带 `icon`，所以这类消息会使用预设图标。
> 想让它也带图标，需要在转发前自行往 JSON 里补 `icon` 字段。

## 常见问题排查

- **请求失败 / 连不上**：确认灵动岛程序正在运行；若 47300 端口被其他程序占用，程序日志里会出现 `[HTTP接口] 端口监听启动失败`。
- **消息没弹出来**：确认用的是 `POST` 且 `Content-Type: application/json`。整段 JSON 语法错误会导致整条消息被丢弃（日志会记 `[HTTP接口] 消息解析或处理异常`）。
- **图标没换成我的**：图标是异步解析的，链接很慢（超过 3 秒）会直接超时回退预设图标；本地路径和内置别名应当立刻生效。
  开启程序的「调试模式」后，日志里会有一行 `[HTTP接口] 收到发送端消息推送到灵动岛 -> 类型: ..., 标题: ..., 内容: ..., 图标: ...`，可以用它确认 `icon` 到底有没有被收到、以及收到的是什么。
