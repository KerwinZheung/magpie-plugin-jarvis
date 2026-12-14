# magpie-plugin-jarvis

给 magpie 用的 **贾维斯公益站（https://jarvisai.to）** provider 插件。站点是 Sub2API 架构的 OpenAI 兼容网关。

## 做什么

1. **邮箱 + 密码登录**：换面板 JWT；刷新令牌一次一换，续期后自动写回，不会把账号刷成 `REFRESH_TOKEN_INVALID`。
2. **自动识别 key**：账号下已有的 key 全部复用，一把都没有才建一把 `magpie-1`（不重复建）。
3. **别名模型**：每把 key 的名称当作别名，模型显示成 `JV-<key名称>-<真实模型>`。请求时插件把别名还原成真实模型名，并换成该别名对应的 key。
4. **每日签到**：站点自己的签到页是 <https://jarvisai.to/perks/>（"签到 · 战甲补给"），接口在 `/perks/api/` 下：`GET status` 查状态、`POST checkin` 领取。插件优先走这套；站点若改回 Sub2API 的 `/api/checkin` 扩展，会自动回退过去。

## 登录方式

1. **浏览器登录（推荐）**：点一下会起一个独立的 Chrome/Edge 窗口，在里面正常登录（Turnstile 由浏览器自己过），登录成功后插件用 CDP 把 `auth_token` 取回来，窗口自动关掉。
2. **网页令牌**：自己从浏览器 `localStorage.auth_token` 复制粘贴。
3. **邮箱 + 密码**：本站在登录接口上挂了 Turnstile，这条路会被拒（`turnstile verification failed`）。
4. **API key**：能用模型，但签不了到。

## 安装

```bash
magpie plugin add github:KerwinZheung/magpie-plugin-jarvis
magpie plugin login jarvis
```

登录方式选「账号登录（邮箱 + 密码）」。

## 模型命名

```
JV-<key名称>-<真实模型>     例如  JV-默认-gpt-5.6-sol
```

## 签到

- 已签：`今天已签到（连签 N 天）`
- 成功：`签到成功，+$X.XX（连签 N 天）`
- 账号被封：`账号已停用，无法签到`
- 站点没有签到接口：`该站没有开启每日签到`

签到用面板 JWT（网页里的 `localStorage.auth_token`），API key 调不了 `/perks/api/*`。

## 上下文长度（列表里的 200K 是哪来的）

上游 `/v1/models` 只返回 `id`、`display_name`，**不给上下文长度**；面板接口也只有价格。
所以插件**不猜**：模型条目里不写 `context`，让 magpie 的「模型设置 › 上下文窗口」说了算。

为什么之前写死 200K 就改不动：magpie 对「所有模型」的上下文设置（`contexts["*"]`）有上限规则——
**不会超过模型自己声明的窗口**（`windowIn`：用户设的比模型声明的还大时，取模型的）。
插件写死 128K/200K，你在界面里填 300K 就会被压回去。去掉声明之后，填多少就是多少。

现在：

- 不设 → 显示 `unknown`，由你决定
- 界面里设 `300k` / `512k` / `1m` → 立即生效，`magpie model spec <provider>/<model>` 可查
- 想在插件层面给默认值（可选）：

```json
{ "contextWindow": 512000, "outputWindow": 64000, "contexts": { "gpt-6.3-astra": 1000000 } }
```

- `contextWindow`：不填 = 不声明（推荐，让界面说了算）
- `contexts`：按真实模型名逐个覆盖
- `outputWindow`：最大输出，默认 32000（这一项没有上限规则，界面里改了也会生效）

## 说明

- 只做 provider 和签到，不改 magpie 的任何其它配置。
- key、JWT 由 magpie 的账号存储保管，插件只在请求时读取。
