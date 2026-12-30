# rule

个人分流规则。**`Surge/*.list` 是唯一源，`Clash/*.yaml` 由 `build.py` 生成，不要手改。**

Surge 和 Loon 直接加载 `Surge/*.list`，Clash（Mihomo）加载 `Clash/*.yaml`，都按 raw 地址引用，
所以**文件不要改名或移动**，否则客户端会静默丢掉整份规则。

策略：`PersonalProxy`→Proxy，`PersonalDirect`→DIRECT，`PersonalReject`→REJECT，`Emby`→Emby。

## 改规则

只改 `Surge/<名字>.list`，然后：

```bash
./build.py           # 重新生成 Clash/*.yaml
./build.py --check   # 校验是否过期，过期 exit 1
git commit -am "..." && git push
```

忘了跑也没关系：push 到 main 后 Actions 会跑单元测试和 `build.py`，有差异就自动提交回 main，
所以下次改之前先 `git pull`。

`extended-matching` / `pre-matching` 是 Surge 独有，转换时丢弃；`no-resolve` 保留；注释原样带过。
未知的规则类型或选项直接 exit 2，不静默丢规则。支持的类型见 `build.py` 的 `CLASH_TYPES`。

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
