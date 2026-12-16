# New API Gateway (免费档聚合)

聚合第三方**免费档** AI API（**Numes / OpenRouter / Groq / 智谱 GLM / NVIDIA / Cloudflare**），
既可**直连**（各家用自己的 Key 在 OpenCode 里 `/connect`），也可经本仓库的 **new-api 网关**聚合为统一端点。
基于 [QuantumNous/new-api](https://github.com/QuantumNous/new-api) 自托管。

> 🔒 **安全**：真实 API Key 存放在被 `.gitignore` 忽略的 `.env` 中，**绝不提交**；仓库只包含 `.env.example` 占位符。

## 接入 OpenCode：两种路线

### 路线 A：直连（推荐日常使用）

OpenCode 官方目录已内置 **OpenRouter / Groq / NVIDIA / Cloudflare / 智谱 GLM（`zhipuai`）**，
**无需任何配置**，在 OpenCode 里 `/connect` 选对应 provider、粘贴各家 API Key 即可：

| 上游 | OpenCode 内置 provider | 申请 Key | 免费档 |
|---|---|---|---|
| OpenRouter | `openrouter`（原生运行时） | <https://openrouter.ai/keys>（`sk-or-v1-`） | `openrouter/auto` 等 `:free` 模型 |
| Groq | `groq` | <https://console.groq.com/keys>（`gsk_`） | Llama / GPT-OSS / Qwen |
| NVIDIA | `nvidia` | <https://build.nvidia.com>（`nvapi-`） | dev-test 免费聊天模型 |
| Cloudflare | `cloudflare`（Workers AI） | <https://dash.cloudflare.com>（`cfat_`） | 每日 10,000 Neurons 免费 |
| 智谱 GLM | `zhipuai` | <https://open.bigmodel.cn>（API 密钥） | GLM-4-Flash / GLM-4.7-Flash 0 元档 |

只有 **Numes**（`https://api.numes.ai/api/v1`，`sk-numes-v1-` 开头，免费档 9 个 `:free` 模型）
不在 OpenCode 官方目录，由本仓库提供配置块：

```bash
git clone git@github.com:zseagate/new-api-gateway.git
cd new-api-gateway
bash scripts/setup.sh            # /connect 模式：只合并 numes provider 配置（不含 Key）
# 然后在 OpenCode 里 /connect -> 选「Numes」-> 粘贴 API Key（存入凭据库，立即生效）
# 可选：SET_DEFAULT_MODEL=1 bash scripts/setup.sh 把默认模型设为 numes/deepseek-flash-free
```

手动模式（Key 直写 `settings.apiKey`，一条命令）：

```bash
NUMES_API_KEY=sk-numes-v1-xxxx bash scripts/setup.sh
# 或：bash scripts/setup.sh --key sk-numes-v1-xxxx / KEY_FILE=... / 交互输入
```

### 路线 B：网关聚合（一把令牌访问全部渠道）

```bash
cp .env.example .env      # 填入各上游 Key + NEW_API_TOKEN
source .env
docker compose up -d      # 打开 http://127.0.0.1:3000 走设置向导
# 控制台里添加 Numes / OpenRouter / Groq / 智谱 / NVIDIA / Cloudflare 渠道（字段值见 SETUP.md）
# 生成令牌填回 NEW_API_TOKEN，然后：
./verify.sh               # 验证网关与各渠道
```

把 [opencode.jsonc](./opencode.jsonc) 里的 `gw` 块合并进 `~/.config/opencode/opencode.jsonc`
（`sync-models.py` 会自动同步），在 `/models` 里选 `gw/<model-id>`。

## 目录结构

```
new-api-gateway/
├── README.md                          # 本文档
├── SETUP.md                           # 网关完整安装手册
├── opencode.jsonc                     # OpenCode 对接配置（numes 直连块 + gw 网关块）
├── models.json                        # Numes 模型定义（可增删）
├── templates/
│   └── opencode-providers.jsonc       # numes provider 配置块模板（Key 为占位符）
├── scripts/
│   ├── setup.sh                       # Numes 一键配置（幂等，可重复运行）
│   └── sync-models.py                # 每 6h 同步上游免费模型、测试连通性、更新网关与配置
├── docker-compose.yml                 # new-api 单实例（SQLite，仅绑定 127.0.0.1:3000）
├── .env.example                       # 上游 Key 模板（真实值放 .env）
├── groq-proxy.py                      # Groq 提示词截断代理（控制免费档 ITPM）
├── verify.sh                          # 网关 / 渠道连通性验证
└── systemd/                           # 开机自启与定时同步 unit
```

## 上游渠道（网关视角）

| 渠道 | 类型 | 免费模型 |
|---|---|---|
| **Numes** | 自定义（OpenAI 兼容） | GLM 5.3 / DeepSeek V4.1 Flash / Kimi K3 / Nemotron 等 9 个（`:free`） |
| **OpenRouter** | 内置预设 | `:free` 模型（`openrouter/auto`、Llama、Gemini、Qwen 等） |
| **Groq** | 自定义（OpenAI 兼容） | Llama 3.3 / 3.1 / Mixtral / Gemma 2 |
| **智谱 GLM** | Zhipu_v4（type=26） | GLM-4-Flash / GLM-4-Flash-250414 / GLM-4.7-Flash（0 元档） |
| **NVIDIA** | OpenAI 兼容（type=1） | dev-test 免费聊天模型（Nemotron 3.5 / Kimi / Mistral 等） |
| **Cloudflare** | Cloudflare（type=39） | Workers AI 免费聊天模型（GPT-OSS / Llama 3.3 / Gemma / Qwen 等） |

> 免费模型统一在 `opencode.jsonc` 的 `name` 末尾标注"**免费**"二字，方便 OpenCode 选择器识别。

## 注意

- 免费档普遍限流、可能返回 429；部分模型会用你的数据改进服务或留存 30 天，**勿发送敏感内容**。
- 上游条款由你遵守；免费额度随时可能变更或下线。
- new-api 自身许可证为 **AGPL-3.0**（个人自托管无碍；对外分发/提供服务时注意 copyleft 义务）。
