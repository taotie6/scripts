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

开启 `api.youzhiyouxing.com` 的 MITM 后打开有知有行 App，抓取结果会写入 BoxJS 的 `youzhiyouxing_token` 等字段。
