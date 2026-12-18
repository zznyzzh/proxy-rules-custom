# proxy-rules-custom

Hart 的个人自定义分流规则集，供 Loon / FlClash 订阅使用。由 Muse 维护。

## 规则集

| 文件 | 用途 | 订阅链接 |
|---|---|---|
| Meta.list | Meta 全域名：Muse / Meta AI / Facebook / Instagram / WhatsApp / Messenger / Threads / Oculus | https://raw.githubusercontent.com/zznyzzh/proxy-rules-custom/main/Meta.list |
| APNs.list | Apple 推送服务（APNs）域名与 IP 段 | https://raw.githubusercontent.com/zznyzzh/proxy-rules-custom/main/APNs.list |

## 使用说明

- Loon：配置 → 规则 → 添加规则订阅，粘贴 raw 链接，策略选对应代理组。
- 规则订阅放在其他大类规则前面，避免被先匹配。
- IP 规则统一带 no-resolve。
