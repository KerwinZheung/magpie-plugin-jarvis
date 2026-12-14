# magpie-plugin-jarvis

给 magpie 用的 **贾维斯公益站（https://jarvisai.to）** provider 插件。站点是 Sub2API 架构的 OpenAI 兼容网关。

## 做什么

1. **邮箱 + 密码登录**：换面板 JWT；刷新令牌一次一换，续期后自动写回，不会把账号刷成 `REFRESH_TOKEN_INVALID`。
2. **自动识别 key**：账号下已有的 key 全部复用，一把都没有才建一把 `magpie-1`（不重复建）。
3. **别名模型**：每把 key 的名称当作别名，模型显示成 `JV-<key名称>-<真实模型>`。请求时插件把别名还原成真实模型名，并换成该别名对应的 key。
4. **每日签到**：先探 `GET /api/checkin/status`；站点没开签到（404）时返回 `该站没有开启每日签到`，开了就自动走 `POST /api/checkin` 领取，不用改插件。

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

## 签到现状（2026-12-14 实测）

`https://jarvisai.to/api/checkin/status` → **404**，`/api/checkin` → **404**，`/checkin/` 只是前端 404 页。
即站点当前**没有每日签到接口**，插件会如实报 `该站没有开启每日签到`。
若站点之后上线签到（Sub2API 的 checkin 扩展），插件无需改动即可自动签到。

## 说明

- 只做 provider 和签到，不改 magpie 的任何其它配置。
- key、JWT 由 magpie 的账号存储保管，插件只在请求时读取。
