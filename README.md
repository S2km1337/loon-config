# loon-config

Loon 规则配置，只包含 General / Proxy Group / Rule / Remote Rule。


## 订阅地址

```
https://raw.githubusercontent.com/S2km1337/loon-config/main/ALL.loon.conf
```

国内网络较慢时可用 jsDelivr 镜像：

```
https://testingcf.jsdelivr.net/gh/S2km1337/loon-config@main/ALL.loon.conf
```

注意：这个镜像前面还有一层 Cloudflare 缓存，仓库更新后最多要约 12 小时才会变成新版，jsDelivr 的清缓存也清不掉。刚更新完想马上用，请用上面的 raw 地址，或 `https://cdn.jsdelivr.net/gh/S2km1337/loon-config@main/ALL.loon.conf`。

## 使用

1. Loon → 配置 → 添加配置 → 填入上面的 URL。
2. 在 Loon 的「节点」页添加自己的订阅（本配置不内置订阅）。
3. 首次加载远程规则需要联网，失败可在「规则」页手动更新。

## 说明

- `[Remote Filter]` 里的 `全部节点` 会排除套餐、到期、官网等提示节点。
- Loon 的筛选器只支持 `NodeSelect` / `NameKeyword` / `NameRegex`，**不能按订阅名筛选**。
  因此 `AI节点` 默认等于 `全部节点`；如需只让部分节点进 AI 分组，把 `ALL.loon.conf` 中
  `AI节点` 的 `FilterKey` 改成匹配这些节点名的正则。
- 分组：OpenAI / Gemini / Muse 都走 `AI服务`；Telegram / TikTok / Emby / Spotify 都走 `社交媒体`。
- `Bybit` 分组用 `Bybit节点` 筛选器，排除美国节点（Bybit 对美国、中国大陆 IP 直接返回 403），不提供 DIRECT。
- `Binance` 分组用 `Binance节点` 筛选器，排除美国、加拿大、荷兰节点（币安禁止国家清单，受限地区 API 返回 451），第一个选项是 DIRECT。
- `Amazon` 分组：第一个选项是 DIRECT（默认直连），后面是全部节点；规则覆盖各国购物站、Prime Video、Alexa / Kindle，不含 AWS 和 amazon.cn。
- 两个交易所筛选器也会排除 `US-Balancer-01` 这类只用前缀标地区的节点名。
- 修改本仓库文件后，在 Loon 里下拉刷新配置即可生效。
