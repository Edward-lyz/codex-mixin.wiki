# 供应商与模型

桌面控制台在「模型与服务」中配置；Web 面板同样使用「模型与服务」页面。通常只需添加供应商、填凭据、刷新模型、选择并保存。

## 选择预设

| 供应商 | 凭据与协议 |
| --- | --- |
| 官方 OpenAI | ChatGPT OAuth，OpenAI Responses |
| Baidu OneAPI | API Key，Anthropic Messages；GPT 系列走 Responses |
| OpenRouter | API Key，Chat Completions |
| DeepSeek | API Key，Responses |
| Antigravity | Google OAuth，Gemini |
| OpenCode Go | API Key，Responses |
| AWS Bedrock (Mantle) | Bedrock API Key 或 AWS 访问密钥，Messages |
| 自定义 | 按上游要求选择 Responses、Chat Completions、Messages 或 Gemini |

以当前界面提供的字段为准。OneAPI 额度查询可能另需额度用户名，AWS 凭据按所选认证方式填写。

## OAuth

添加官方 OpenAI 或 Antigravity 时按浏览器引导登录；Antigravity 由 Mixin 原生处理 Token 续期、项目发现、模型与额度查询，不依赖本机安装其 CLI。登录等待可以取消，超时后重新发起。

Antigravity 的模型列表取决于账号实际权限，不使用固定种子列表；后台会定期刷新，失败时保留上次成功目录并显示错误。新发现的模型需手动选择。Google Search 适配针对 Gemini 模型，不能推断该供应商下的 Claude / GPT 也支持 Google Search。

## 自定义端点

填写唯一 ID、显示名称、API 根地址、协议和凭据。根地址例如 `https://example.com/v1`，不要填模型列表接口或重复拼接 `/v1`。先测试连接，再刷新并选择模型。

模型列表与能力来自上游声明、模型元数据和真实探测；未知值保持未知。需要手动模型 ID 或 context window 覆盖时，按上游真实限制填写，不要为了避免压缩而盲目调大。

## 能力探测与测速

模型操作菜单可手动探测能力，更新 Reasoning、Function Calling、Tool Search 和 Web Search 等结果。探测与测速都会发真实请求，可能产生费用和限流；连接成功不等于所有能力都可用。

保存模型选择后，Mixin 会同步托管目录与已接入客户端。客户端仍显示旧模型时，重启客户端或打开新会话。

## CLI 对照

```bash
codex-mixin provider list --json
codex-mixin provider discover <id>
codex-mixin provider select <id> --model <model-id>
codex-mixin provider test <id>
codex-mixin provider probe <id>
```

`select` 设置完整的已选列表，多个模型重复传 `--model`。更多参数见 [CLI 参考](CLI-Reference)。
