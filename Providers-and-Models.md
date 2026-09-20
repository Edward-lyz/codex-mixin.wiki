# Provider 与模型

## Provider preset

| Preset | 默认上游 | 对话协议 | 模型来源 |
| --- | --- | --- | --- |
| `baidu-oneapi` | Baidu OneAPI | Anthropic Messages / OpenAI Responses | OneAPI 可用模型接口 |
| `openrouter` | OpenRouter | OpenAI Chat Completions | `/v1/models` |
| `deepseek` | DeepSeek | OpenAI Chat Completions | `/v1/models` |
| `opencode-go` | OpenCode Go | OpenAI Responses | 服务目录 |
| `aws-bedrock` | AWS Bedrock | Anthropic Messages | 配置和发现 |
| `custom` | 用户提供 | Responses、Chat Completions 或 Messages | `/v1/models` 或手工模型 |

## 添加 Provider

普通用户建议在 macOS“模型与服务”窗口或 TUI Providers 页面添加。自动化可用：

```bash
codex-mixin provider add --preset openrouter --key "$OPENROUTER_API_KEY"
codex-mixin provider add --preset deepseek --key "$DEEPSEEK_API_KEY"
```

查看结果：

```bash
codex-mixin provider list
codex-mixin provider list --json
```

## 自定义 Provider

自定义配置至少需要：

- 唯一 Provider ID。
- 显示名称。
- 上游根地址。
- 协议类型。
- API Key 或上游要求的认证字段。

根地址可以是 `https://example.com`、`https://example.com/v1` 或服务实际使用的其他前缀。不要把 `/v1/models` 当作推理根地址。若填写完整推理 URL，确认最终拼接结果不会重复 `/v1`。

支持的主要协议：

- OpenAI Responses。
- OpenAI Chat Completions。
- Anthropic Messages。

保存前可使用界面中的连接测试，或：

```bash
codex-mixin provider test <provider-id>
```

## 模型发现与选择

```bash
codex-mixin provider discover <provider-id>
codex-mixin provider select <provider-id> --model <model-id>
codex-mixin provider probe <provider-id>
```

- `discover` 刷新上游模型列表。
- `select` 设置完整的模型允许列表；重复 `--model` 可选择多个。
- `probe` 只探测已经加入 Codex 的模型能力，避免对整个大目录产生付费或限流请求。

模型集合变化后，网关会刷新托管 Codex catalog，并同步已安装的 Claude Code、DSH、OpenCode 和 Pi 模型列表。

## 模型 metadata

许多 `/models` 接口只返回模型 ID。Codex Mixin 会按以下来源补齐 context window、图像输入和 thinking 等字段：

1. Provider 自己声明的字段。
2. 本地或远端 models.dev metadata。
3. 内置模型族规则。
4. 对仍未知的能力执行最小探测并持久缓存。

Provider 明确声明的字段优先，不会被模糊匹配覆盖。图片能力只在 metadata 明确包含 image 输入时启用。

## 自动新增和下线

网关会周期性刷新动态 Provider：

- 单次新增少量模型时，可自动加入选择并只探测新增模型。
- 大批新增会等待人工确认，避免异常接口污染模型列表。
- 上游删除的模型会从缓存和选择中移除。
- macOS 会对自动新增和下线发送系统通知。

## 辅助模型与 Auto Review

一个 Provider 可以被指定为辅助模型上游。没有指定时，Codex Auto Review 继续使用官方模型；指定后可映射 Provider 自带的 `codex-auto-review`，或选择一个已加入的上游模型。

辅助模型被上游下线时，选择会清空并回到官方路径，不会悄悄路由到未知模型。

## 图片生成

Provider 可配置 OpenAI-compatible 图片生成路径，例如 `/v1/images/generations`。未配置时保留 Codex 官方 imagegen 路径。

自定义图片上游当前只代理纯文本生图。带参考图片的编辑请求会明确失败，不会静默切换到其他后端。
