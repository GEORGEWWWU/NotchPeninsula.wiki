# 🔌 HTTP 自定义消息推送 API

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

*提示：每次收到合法的请求时，系统会自动赋予该消息一个基于当前运行时间的动态通知 ID，强制触发灵动岛的 UI 渲染更新。*

## 响应结果

如果消息成功接收并解析，接口将返回 HTTP 200 状态码，并附带以下 JSON 响应：

```json
{
  "ok": true
}
```

## 调用示例

1. 使用 Invoke-RestMethod (PowerShell)
```shell
Invoke-RestMethod -Uri "http://127.0.0.1:47300/api/activities/" -Method POST -ContentType "application/json; charset=utf-8" -Body '{"kind": "桌面自动化","title": "任务完成","subtitle": "文件备份已于 14:00 结束"}'
```

2. 使用 Python (配合 requests 库)
```python
import requests

url = "[http://127.0.0.1:47300/api/activities/](http://127.0.0.1:47300/api/activities/)"
payload = {
    "kind": "系统监控",
    "title": "CPU 温度警告",
    "subtitle": "当前温度已超过 80°C，请注意散热"
}

response = requests.post(url, json=payload)
print(response.text) # 输出: {"ok":true}
```

3. 搭配 NSDPRO PostForwarder (手机消息转发)
你可以直接使用第三方工具 [NSDPRO PostForwarder](https://github.com/ShiguangMeng/NSDPRO-PostForwarder)。它能在电脑端监听指定端口，接收手机端的 POST 请求，提取内容并自动 URL 解码后，直接转发至本接口 [http://127.0.0.1:47300/api/activities](http://127.0.0.1:47300/api/activities)，实现手机短信、App 通知在电脑灵动岛的实时显示。

