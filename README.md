# rule

个人分流规则，只有 `Surge/*.list` 四份。

Surge、Loon 和 Clash（Mihomo，`format: text`）都直接按 raw 地址加载这四份文件，
所以**文件不要改名或移动**，否则客户端会静默丢掉整份规则。

策略：`PersonalProxy`→Proxy，`PersonalDirect`→DIRECT，`PersonalReject`→REJECT，`Emby`→Emby。

## 改规则

改 `Surge/<名字>.list`，提交并 push 到 main 就行，没有生成步骤。

- 三端读同一份，所以只用 Surge 和 Mihomo 都认识的类型：`DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR` 等。
  Mihomo 遇到不认识的行只记日志、跳过，不会报错。
- `extended-matching` / `pre-matching` 是 Surge 独有，Mihomo 会忽略；`no-resolve` 三端都认。

## 验证 Surge 生效

客户端到更新周期才会重新拉规则集，改完想立刻生效必须手动刷新：

```bash
surge-cli external-resource update all   # 规则集应为 ready
surge-cli rule match <domain>            # 看命中的是哪个规则集
surge-cli rule temp list                 # 临时规则优先于 profile 规则
```

拿一条改变了匹配宽度的规则做子域探针（旧规则不命中子域、新规则命中），才能证明加载的是新文件。

## 更多

- [`docs/rule-notes.md`](docs/rule-notes.md)：实测定论
- [`docs/gotchas.md`](docs/gotchas.md)：踩过的坑
