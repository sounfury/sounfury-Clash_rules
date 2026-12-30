# sounfury-Clash_rules

3x-ui 从这里读取分流规则，与各账号的节点合并后下发。客户端直接订阅面板地址即可。

## 小鸡精简版

在 3x-ui 的 Clash 订阅设置中开启自定义路由，填写以下地址。

```text
https://raw.githubusercontent.com/sounfury/sounfury-Clash_rules/main/routing-lite.yaml
```

开启 `subClashRemoteDNS` 可一并下发 `dns` 和 `sniffer`，需要 3x-ui v3.11.0 或以上版本。

- `PROXY` 复用面板默认组名，按 `🗄️|` 前缀筛选自建节点。第一项固定为各账号共用的 SF Vless，支持手动选择 `DIRECT`。更改默认节点的入站备注时，请同步修改 `proxies` 和 `filter`，否则面板会因节点名无法匹配而拒绝合并规则。
- 局域网、国内流量和自定义直连例外走 `DIRECT`，广告走 `REJECT`。Google Play、AI、自定义代理列表和未匹配流量走 `PROXY`。
- 策略组筛选只决定可选节点。要停止拉取某个外部订阅，请在面板对应账号中移除该来源。

## 多订阅版

`routing.yaml` 保留原来的地区、倍率和应用分组。需要恢复时，将路由来源改为以下地址。

```text
https://raw.githubusercontent.com/sounfury/sounfury-Clash_rules/main/routing.yaml
```

多订阅版按节点名前缀区分 `[🌸]` 主订阅、`[H]` 辅订阅和 `🗄️` 自建节点。

## 维护

直接编辑对应的 YAML 或 `rule/*.list` 并推送。3x-ui 对远程路由有约 10 分钟缓存，刷新后再更新客户端订阅。外部规则集由客户端按各自的 `interval` 更新。`hosts`、`tun` 和通用参数留在客户端配置。
