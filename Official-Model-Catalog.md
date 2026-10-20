# 官方模型清单

官方 GPT 模型目录从 [OpenAI Codex 公共仓库](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json) 同步，不依赖本机 Codex CLI 版本。目录下载不调用付费模型；实际使用仍取决于官方账号权限和额度。

## 刷新与选择

控制台「模型与服务」选中 OpenAI 官方，刷新并选择模型。CLI 对照：

```bash
codex-mixin provider discover official
codex-mixin provider list --json
```

目录中的 context window、推理档位、图片能力等用于生成托管模型信息；手动覆盖上下文应符合上游真实限制。保存后重启客户端或打开新会话。

## 缓存与失败

合法目录缓存在 `official-models.json`，支持条件请求减少重复下载。刷新失败时保留上次可用缓存并报告错误，不把失败当作空目录。

v0.7.4 接入 Codex 不再以官方模板可用或安装官方 CLI 为前提：模板获取失败且无可用缓存时，会提示并继续使用已配置的供应商模型。官方清单不可用不等于自定义模型不能接入。

清单下载走普通网络，和官方 GPT 的 [ECH](ECH-GPT-Access) 请求路径不同。清单能下载也不代表账号有权使用其中每个模型。
