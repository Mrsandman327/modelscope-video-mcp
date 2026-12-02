# modelscope-video-mcp

基于官方 [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) 的 [ModelScope](https://www.modelscope.cn) 视频生成 MCP 服务,提供一个工具:

| 工具 | 说明 |
|---|---|
| `modelscope_video_generate` | 用视频模型文生视频:提交异步任务 → 轮询 → 下载 mp4 到本地,返回文件路径 |

参数:

| 参数 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `prompt` | 是 | - | 画面描述 |
| `model` | 否 | `MiniMax/MiniMax-H3` | 模型 ID,可覆盖配置 |
| `duration` | 否 | 服务端默认 | 时长(秒),0 或省略表示不下发 |
| `resolution` | 否 | 服务端默认 | 如 `1280x720` |
| `filename` | 否 | `video` | 文件名(不含扩展名) |
| `save_dir` | 否 | 进程当前目录 | 保存目录 |
| `poll_interval` | 否 | `5` | 轮询间隔(秒) |
| `max_wait` | 否 | `900` | 最长等待(秒) |

生成成功返回落盘路径,例如:

```
生成成功(model=MiniMax/MiniMax-H3, task=vid_xxx):
E:\work\video.mp4
```

视频只落盘、不内联返回。

## 构建

```bash
go build -o modelscope-video-mcp.exe .
```

依赖:Go 1.25+,官方 go-sdk v1.7.0。编译后 `go vet ./...` 应无本项目代码告警。

## 环境变量

| 变量 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `MODELSCOPE_API_KEY` | 是 | - | ModelScope API Key(`ms-` 开头) |
| `MODELSCOPE_BASE_URL` | 否 | `https://api-inference.modelscope.cn` | API 基地址(填到域名即可,末尾 `/` 或误带的 `/v1` 会自动去掉) |
| `MODELSCOPE_VIDEO_MODEL` | 否 | `MiniMax/MiniMax-H3` | 模型 ID |

缺失 `MODELSCOPE_API_KEY` 时服务启动即报错退出。

## 调用流程

ModelScope 视频生成是**异步任务式**接口,三步走:

```
① POST {MODELSCOPE_BASE_URL}/v1/videos/generations
     header: Authorization: Bearer <key>
             Content-Type: application/json
             X-ModelScope-Async-Mode: true
     body:   {"model": "MiniMax/MiniMax-H3", "prompt": "...", "duration": 5, "resolution": "1280x720"}
     → {"request_id": "...", "status": "PENDING", "task_id": "vid_..."}

② GET  {MODELSCOPE_BASE_URL}/v1/tasks/{task_id}
     header: Authorization: Bearer <key>
             X-ModelScope-Task-Type: video_generation
     → {"task_status": "SUCCEED", "outputs": {"url": "https://...mp4"}}

③ 下载 outputs.url 到本地,按 Content-Type 决定扩展名(兜底 .mp4)
```

轮询间隔默认 5s,总等待默认 900s;状态出现 `FAILED` / `CANCELED` 立即报错,其余状态持续轮询到超时。

`duration` 与 `resolution` 是可选透传字段,不传就不下发,由服务端取默认值。

## MCP 客户端接入

### opencode

在 opencode 配置(`opencode.jsonc`,全局或项目级)的 `mcp.servers` 段添加:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "modelscope-video": {
        "type": "local",
        "disabled": false,
        "command": ["E:/mcp/modelscope-video-mcp.exe"],
        "environment": {
          "MODELSCOPE_API_KEY": "ms-xxxx",
          "MODELSCOPE_VIDEO_MODEL": "MiniMax/MiniMax-H3"
        }
      }
    }
  }
}
```

### Claude Code

```json
{
  "mcpServers": {
    "modelscope-video": {
      "type": "stdio",
      "command": "E:/mcp/modelscope-video-mcp.exe",
      "args": [],
      "env": {
        "MODELSCOPE_API_KEY": "ms-xxxx",
        "MODELSCOPE_VIDEO_MODEL": "MiniMax/MiniMax-H3"
      }
    }
  }
}
```

### OpenAI Codex CLI

```toml
[mcp_servers.modelscope-video]
command = "E:/mcp/modelscope-video-mcp.exe"
args = []
env = { MODELSCOPE_API_KEY = "ms-xxxx", MODELSCOPE_VIDEO_MODEL = "MiniMax/MiniMax-H3" }
```

> 三个客户端差异:opencode 用 `command` 数组 + `environment`;Claude Code 用 `command` 字符串 + `env`;Codex 用 TOML 段 + `env` 表。都通过 stdio 拉起本进程。

## 验证

```powershell
.\modelscope-video-mcp.exe -transport http -http-addr :18099
```

另开一个终端跑:

```python
import requests
base = "http://127.0.0.1:18099/"
h = {"Accept": "application/json, text/event-stream", "Content-Type": "application/json"}

r = requests.post(base, headers=h, json={"jsonrpc":"2.0","id":1,"method":"initialize",
    "params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}})
print("initialize:", r.text[:200])
h["Mcp-Session-Id"] = r.headers["Mcp-Session-Id"]

requests.post(base, headers=h, json={"jsonrpc":"2.0","method":"notifications/initialized"})
r = requests.post(base, headers=h, json={"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}})
print("tools:", r.text[:400])
```

预期:`initialize` 返回 `serverInfo: {name: modelscope-video-mcp, version: v1.0.0}`;`tools/list` 返回 `modelscope_video_generate` 及其 8 个参数(`required: ["prompt"]`)。

## 传输

```bash
modelscope-video-mcp.exe                                      # stdio(默认)
modelscope-video-mcp.exe -transport http -http-addr :8080      # http (StreamableHTTP)
```

## 实现说明

- 非类型化 handler(`server.AddTool` + `mcp.ToolHandler`),结果只发 `TextContent`
- 错误统一转 `IsError: true` result
- 分阶段超时:提交 120s / 单次轮询 60s / 下载 600s;任务总等待由 `max_wait` 控制
- 视频文件上限 512 MiB,超限读入会被截断后写盘(不建议)
- `model` 必须是服务白名单里的 ID,例如 `MiniMax/MiniMax-H3`、`Wan-AI/Wan2.1-T2V-1.3B`

## 已知限制

- 平台的任务页会列出大量权重搬运仓库(ComfyUI 量化版、safetensors 切片),它们不是可调用服务;只有白名单内的模型 ID 能被 api-inference 受理
- 视频生成排队时间波动大,`max_wait` 默认 900s,必要时调大
- 生成的 mp4 可能带一条空音轨,播放器里属正常现象
