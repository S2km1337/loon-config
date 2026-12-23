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

## 更新与验收

先发布并验证 `rules/` 中的列表，再发布引用它们的配置。**仅把本地配置导入手机并不会读取电脑上的列表**。新地址未发布或 CDN 缓存未更新时，规则可能缺失。更新后在 Loon 的「规则」页检查加载和内存，并确认 Gemini、iCloud、GitHub 以及国内外兜底的实际命中。

## 规则来源

本地规则（`[Rule]`）整体优先于远程规则（`[Remote Rule]`），远程规则按文件顺序匹配。

- 去广告：[217heidai/adblockfilters](https://github.com/217heidai/adblockfilters) 的 `dist` 分支（`main` 分支已停更）。
  被它误拦的 `aweme.snssdk.com`（抖音）、`dns.weixin.qq.com`（微信）在本地规则里放行直连。
- AI：本仓库 `rules/AI.list`；另保留 blackmatrix7 Copilot 列表（里面的 Bing / 微软接口 AI.list 没收）。
- TikTok：本仓库 `rules/TikTok.list`。
- 主要服务列表由 MetaCubeX 的域名数据和精选补丁生成，保留旧版 IP / User-Agent 条目。其余历史列表仍用于局域网、Emby、PT、Copilot 等未迁移类别。
- 国内直连：blackmatrix7 China，加上排在 Global 之后的 [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules)
  `ruleset/direct.txt`（每天更新，约 10 万条）；两边都收的域名以 Global 为准。
- GeoIP：`[General]` 的 `geoip-url` 用 [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) 的 `Country-without-asn.mmdb`。
  没用增强版 `Country.mmdb`：它把 CloudFront 国内节点等 IP 标成 `CLOUDFRONT`，`GEOIP,CN` 会漏掉。
- QUIC（UDP 443）和 STUN（UDP 3478）：目标是国内 IP 的直连；其余照旧（QUIC 拒绝、回落 TCP，STUN 走节点选择）。

## rules/ 下的列表

| 文件 | 策略 | 内容 |
|---|---|---|
| `rules/AI.list` | AI服务 | MetaCubeX geosite `category-ai-!cn` / `openai` / `google-gemini` / `xai`，加上 FlClash 配置里手写的 AI服务 规则、blackmatrix7 OpenAI / Gemini 独有的条目；不含 Claude（单独的 Claude 组）和豆包、DeepSeek 等国内 AI |
| `rules/TikTok.list` | 社交媒体 | MetaCubeX geosite `tiktok`，加上 blackmatrix7 TikTok 独有的国际版域名；不含 `snssdk.com`、`amemv.com`、`douyin` 等抖音 / 今日头条的国内接口 |
| `rules/AppleCN.list`、`rules/Apple.list` | 直连、Apple | 先匹配国内服务，再匹配通用 Apple 域名 |
| GitHub、Microsoft、OneDrive | Github、Microsoft | GitHub 优先于微软通用规则 |
| Google、YouTube | 同名分组 | Google 泛域名排在 AI、YouTube 之后 |
| Twitter、Telegram、Spotify、Netflix、Disney | 按配置指定 | 服务域名和原有 IP、UA 补充 |
| Oracle、Docker、Steam、BiliBili、Global | 按配置指定 | 专项服务优先，最后使用非国内域名分类 |

本仓库共 19 个列表。Google / Microsoft 的泛域名不能放回本地规则，否则会抢先命中 AI 接口。国内 IP 兜底使用可切换的「直连」组，其余走「漏网之鱼」。

列表由维护端脚本 `loon_gen.py` 生成（不在本仓库，只用 Python 标准库，需保留旧版 IP/UA 缓存）：

```
python3 -I loon_gen.py           # 拉最新上游，有变化才改写 rules/ 下的文件
python3 -I loon_gen.py --check   # 只比对、不写文件；有变化时退出码为 1
python3 -I loon_gen.py --cached-services --check  # 离线比对服务组，不重建 AI/TikTok
```


## 说明

- `[Remote Filter]` 里的 `全部节点` 会排除套餐、到期、官网等提示节点。
- Loon 的筛选器只支持 `NodeSelect` / `NameKeyword` / `NameRegex`，**不能按订阅名筛选**。
  因此 `AI节点` 默认等于 `全部节点`；如需只让部分节点进 AI 分组，把 `ALL.loon.conf` 中
  `AI节点` 的 `FilterKey` 改成匹配这些节点名的正则。
- 分组：OpenAI / Gemini 都走 `AI服务`；Muse 单独走 `Muse`；Telegram / TikTok / Emby / Spotify 都走 `社交媒体`。
- `Bybit` 分组用 `Bybit节点` 筛选器，排除美国节点（Bybit 对美国、中国大陆 IP 直接返回 403），不提供 DIRECT。
- `Binance` 分组用 `Binance节点` 筛选器，排除美国、加拿大、荷兰节点（币安禁止国家清单，受限地区 API 返回 451），第一个选项是 DIRECT。
- `Amazon` 分组：第一个选项是 DIRECT（默认直连），后面是全部节点；规则覆盖各国购物站、Prime Video、Alexa / Kindle，不含 AWS 和 amazon.cn。
- 两个交易所筛选器也会排除 `US-Balancer-01` 这类只用前缀标地区的节点名。
- 列表和配置都发布、缓存更新后，再下拉刷新并检查 Loon 的规则加载状态。
