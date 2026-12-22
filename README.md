# scripts

公开脚本发布仓，存放混淆后的脚本、QuantumultX 模块配置和 BoxJS 订阅配置。

## Banana Travel SIM

- QuantumultX 模块配置: `https://raw.githubusercontent.com/taotie6/scripts/main/banana-travelsim.conf`
- 混淆脚本: `https://raw.githubusercontent.com/taotie6/scripts/main/scripts/banana-travelsim.js`
- BoxJS 配置: `https://raw.githubusercontent.com/taotie6/scripts/main/boxjs/banana-travelsim.boxjs.json`

## 有知有行 Token

- QuantumultX 远程重写配置: `https://raw.githubusercontent.com/taotie6/scripts/main/youzhiyouxing_token.conf`
- 混淆脚本: `https://raw.githubusercontent.com/taotie6/scripts/main/scripts/youzhiyouxing_token.js`
- BoxJS 配置: `https://raw.githubusercontent.com/taotie6/scripts/main/boxjs/youzhiyouxing_token.boxjs.json`

在 Quantumult X 的 `[rewrite_remote]` 中添加：

```conf
https://raw.githubusercontent.com/taotie6/scripts/main/youzhiyouxing_token.conf, tag=有知有行 Token 获取, update-interval=86400, opt-parser=false, enabled=true
```

资源字段说明：

- `tag=有知有行 Token 获取`：远程资源标签
- `update-interval=86400`：每 86400 秒（24 小时）检查更新
- `opt-parser=false`：不经过 QX 资源解析器
- `enabled=true`：启用远程资源

本资源会自动声明 MITM 域名 `api.youzhiyouxing.cn` 与 `api.youzhiyouxing.com`。
请确认已开启重写、MITM 并信任 Quantumult X 证书，然后退出有知有行 App 重新登录（或重新打开 App 触发 `/v1/users/me`），
抓取结果会写入 BoxJS 的 `youzhiyouxing_token` 等字段。

抓取来源：

- 登录响应体 `POST /api/v1/users/auth/login` 的 `token` 字段（首次登录唯一来源，请求头中还没有 Token）；
- 用户信息响应体 `GET /api/v1/users/me` 的 `renew_token` 字段（自动续期）；
- 已登录请求的 `Authorization` / `x-Authorization` 等请求头。

> 若 Quantumult X 已缓存旧版远程资源（`update-interval=86400`），请在「远程重写」中手动刷新该资源，或删除后重新添加。
