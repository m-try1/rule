# 实测定论

## `extended-matching` 不是后缀匹配

`extended-matching` 只让规则**额外**匹配 TLS SNI 和 HTTP Host，不提供后缀语义。
后缀能力只来自 `DOMAIN-SUFFIX` 本身。

实测（用未改动的规则做探针，`Emby.list:8` 是 `DOMAIN,neo.iflya321.com,extended-matching`）：

```
surge-cli rule match neo.iflya321.com        → 命中 Emby.list
surge-cli rule match x.neo.iflya321.com      → 落到 FINAL
```

## 查 Surge 实际在用的 DoH 端点

`surge-cli dump dns` 每条缓存记录的 `From:` 字段就是该域名**本次实际走的上游**。
2026-10-23 实测：阿里 DoH 走的是 `<账号专属>.alidns.com`，不是 `dns.alidns.com`。

命令写作 `dump dns`，`dns dump` 报 `Unknown command`。
DoH 连接本身不进 `dump request` 历史，查 DoH 走没走代理只能靠 `From:` 和 `rule match`。

## 为什么 DNS 兜底写 `alidns.com`

`DOMAIN,dns.alidns.com` 罩不住账号专属端点（它是 `alidns.com` 的另一个子域），
改成 `DOMAIN-SUFFIX,alidns.com` 后实测命中。

**这两条（`alidns.com`、`doh.pub`）为什么保留**：`ChinaNoMedia_All.list` 已覆盖它们，
当下不靠个人规则也是 DIRECT。保留理由是用户要求兜底防上游变动——外部规则集哪天删了，
个人规则必须独立罩住。判断标准是**能否独立成立**，不是当下有没有别处先命中。

副作用：`*.alidns.com` 整片走 DIRECT。将来若要让某个子域走代理，这条会抢先挡住。

## Emby 站群判定

`test.28.al` 归入 `Emby.list:14` 的依据：`dump request` 有 3 条记录（SenPlayer，HTTPS+QUIC）；
解析到 Cloudflare IP（`104.21.17.237`、`172.67.178.219`），与 `st.stentvessel.xyz`、
`neo.iflya321.com` 同一 CDN；`dump traffic-stat-host` 下行 7.2 MB 量级相当。
用 `DOMAIN` 而非 `DOMAIN-SUFFIX`，与同文件其他三条一致，避免误伤 `28.al` 下其他站点。

## 命中数低不代表规则没用

2026-10-23 `dump rule-usage`：`PersonalDirect.list` 17 次，`Emby.list` 3 次
（同期 `blackmatrix7/Direct.list` 140 次）。`PersonalDirect` 装的是家居设备、内网域名、
DNS 上游这类低频目标，命中数低是正常的。别据此删规则。

## Mihomo 加载实测（2026-12-31，v1.19.33）

- 四份 `Clash/*.yaml` 加载正常，条数与 Surge 源一致。
- Mihomo 也能**直接**加载 `Surge/*.list`（`behavior: classical` + `format: text`），
  `extended-matching` 会被忽略。168 个探测目标的命中结果与 yaml 逐条相同。
- Loon 没做客户端加载实测。
