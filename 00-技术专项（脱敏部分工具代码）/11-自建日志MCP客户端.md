# 自建日志 MCP 客户端：让 AI 能查日志

> 技术方向：AI+测试 / 工具开发

## 一、问题

排查问题要查日志，但 AI 环境里未必内置日志平台的 MCP 工具。
现象：同一个排查流程，一个环境能自动查日志，另一个环境只能人工查完再贴给 AI。


## 二、MCP 协议要点

MCP（Model Context Protocol）用 JSON-RPC 通信，SSE 传输的流程：

```
1. GET /sse              → 建立长连接，服务端推 endpoint 事件
2. POST /messages?sessionId=xxx  → 客户端发 RPC 请求
3. initialize            → 握手，声明协议版本和能力
4. notifications/initialized → 通知初始化完成
5. tools/list            → 列出可用工具
6. tools/call            → 调用工具拿结果
```

## 三、客户端实现（约 180 行，纯标准库）

关键代码结构：

```python
class SseClient:
    def __init__(self, base, timeout=180):
        self.q = queue.Queue()          # 响应队列
        self.endpoint = None            # 服务端推的 POST 地址
        self._ready = threading.Event() # 等待 endpoint 就绪
        threading.Thread(target=self._listen, daemon=True).start()
        if not self._ready.wait(20):
            raise RuntimeError("等待 MCP endpoint 超时")
        self._rpc("initialize", {...})
        self._notify("notifications/initialized", {})

    def _listen(self):
        # 后台线程读 SSE 流，解析 event/data
        # 拿到 endpoint 后 set(_ready)，其余消息入队

    def _rpc(self, method, params):
        # 分配 id，POST 到 endpoint，从队列等对应 id 的响应
```

设计要点：

- **后台线程 + 队列**：SSE 是长连接，用线程读、用队列传响应，主线程同步等结果
- **endpoint 就绪等待**：连接建立后服务端先推 endpoint，必须等到才能发 RPC
- **id 匹配**：每个请求带 id，响应按 id 从队列里取，支持并发

## 四、两种环境两套方案

| 环境 | 方案 |
|---|---|
| 环境 A | 平台内置日志 MCP，直接用 |
| 环境 B | 自建 SSE 客户端 |

**明确隔离、不混用**，各自文档写清楚。这是踩过坑的：混用会让人在不同环境执行错方法，得出错误结论。

## 五、与 tid 取证链路结合

自建客户端后，日志查询接入 tid 取证链路：

```
给 tid → MCP 客户端查日志 → 拿到 Easy-Es 请求 → ES 重放 → 分值拆解
```

没有内置 MCP 的环境也能"一条命令出结论"。

## 六、方法论：让 AI 能力不依赖平台

- 平台内置能力好用，但不可控
- 自建客户端能保证"换个环境也能用"
- 关键是把能力做成**可调用的工具**，而不是绑死在某个平台的对话里

