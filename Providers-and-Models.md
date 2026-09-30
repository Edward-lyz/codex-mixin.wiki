# Provider 与模型

## 内置预设

| 预设 | 上游 | 对话协议 | 模型列表来源 |
| --- | --- | --- | --- |
| `baidu-oneapi` | Baidu OneAPI | Anthropic Messages / OpenAI Responses | OneAPI 可用模型接口 |
| `openrouter` | OpenRouter | OpenAI Chat Completions | `/v1/models` |
| `deepseek` | DeepSeek | OpenAI Chat Completions | `/v1/models` |
| `opencode-go` | OpenCode Go | OpenAI Responses | 服务目录 |
| `aws-bedrock` | AWS Bedrock | Anthropic Messages | 配置和发现 |
| `custom` | 自己填 | Responses、Chat Completions 或 Messages | `/v1/models` 或手动添加 |

## 添加 Provider

平时在 macOS 的“模型与服务”窗口或 TUI 的 Providers 页面添加就行。写脚本时可以用：

```bash
codex-mixin provider add --preset openrouter --key "$OPENROUTER_API_KEY"
codex-mixin provider add --preset deepseek --key "$DEEPSEEK_API_KEY"
```

查看已添加的 Provider：

```bash
codex-mixin provider list
codex-mixin provider list --json
```

## 自定义 Provider

至少要填这几项：唯一的 Provider ID、显示名称、上游根地址、协议类型，以及 API Key 或上游要求的其他认证字段。

根地址可以写 `https://example.com`、`https://example.com/v1`，或者服务实际使用的其他前缀。`/v1/models` 是模型列表接口，不能当根地址用。如果填的是完整的推理 URL，确认拼出来的地址里没有重复的 `/v1`。

支持三种协议：OpenAI Responses、OpenAI Chat Completions 和 Anthropic Messages。

保存前可以在界面里点连接测试，或者运行：

```bash
codex-mixin provider test <provider-id>
```

## 发现和选择模型

```bash
codex-mixin provider discover <provider-id>
codex-mixin provider select <provider-id> --model <model-id>
codex-mixin provider probe <provider-id>
```

`discover` 重新拉取上游的模型列表。`select` 设置要用的完整模型列表，多个模型就重复写 `--model`。`probe` 只探测已经选进 Codex 的模型，免得对整个大目录发请求，产生费用或触发限流。

选中的模型变了之后，网关会更新托管的 Codex 模型目录，并同步到已安装的 Claude Code、DSH、OpenCode 和 Pi。

## 模型元数据

很多 `/models` 接口只返回模型 ID。context window、是否支持图片输入、是否支持 thinking 这些信息，Codex Mixin 按下面的顺序补齐：

1. Provider 自己返回的字段。
2. 本地或远端的 models.dev 元数据。
3. 内置的模型系列规则。
4. 仍然不知道的能力，发一个最小请求探测，结果长期缓存。

Provider 自己给出的字段优先，不会被模糊匹配的结果覆盖。只有元数据里写明支持图片输入，才会开启图片能力。

## 自动增删模型

网关会定期刷新动态 Provider 的模型列表：

- 一次只新增几个模型时，可以自动选上，并且只探测新增的这几个。
- 一次新增很多时，要等你手动确认，以免上游接口出错把列表搞乱。
- 上游删掉的模型，会从缓存和已选列表里移除。
- macOS 上，自动新增和下线都会发系统通知。

## 辅助模型和 Auto Review

可以指定一个 Provider 作为辅助模型的上游。不指定时，Codex Auto Review 照常用官方模型；指定后，可以映射到这个 Provider 自带的 `codex-auto-review`，也可以选一个已加入的模型。

如果辅助模型被上游下线，这个设置会被清空，改回官方模型，不会转到别的模型上。

## 图片生成

Provider 可以配置一个 OpenAI 兼容的图片生成路径，例如 `/v1/images/generations`。不配置时，Codex 继续用官方的 imagegen。

自定义图片上游目前只支持纯文本生图。带参考图的编辑请求会直接报错，不会转交给别的后端。
