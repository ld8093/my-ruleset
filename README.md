# 我的代理规则集与自用配置

把原来分散在几个仓库里的分流规则、客户端配置和订阅合并脚本统一整理到这个仓库，方便集中维护。规则清单供 Clash、Shadowrocket 等客户端通过规则集引用；配置只提供分流编排，不含节点、订阅链接或任何凭证。

## 目录结构

### Clash/ Clash 配置与脚本

| 文件 | 用途 |
| --- | --- |
| `DNS防泄漏.yaml` | Clash 配置：DNS 分流防泄漏、规则集、地区代理组与分流规则 |
| `Merge.yaml` | 合并后的 Clash 主配置 |
| `Merge 2.yaml` | 另一版 Clash 配置副本 |
| `doubao.yaml` | 豆包服务配置片段 |
| `yuanbao.yaml` | 元宝服务配置片段 |
| `Subscription link.js` | 双订阅合并脚本，按 Provider 拆分挂载到不同策略组 |
| `覆写脚本.list` | 覆写规则脚本 |

### rules/ 规则清单

| 文件 | 用途 |
| --- | --- |
| `foreign/foreign.list` | 国外 / 开发相关域名，走代理分组 |
| `direct/MyDirect.list` | 国内站点直连域名，指向 DIRECT |
| `reject/REJECT.list` | 广告 / 追踪域名，指向 REJECT 拦截 |
| `script-hub/Script Hub.list` | 重写 / 策略转换规则 |
| `service/doubao-shadowrocket.list` | 豆包直连清单（后缀泛化 + IP-ASN 口径） |
| `service/doubao-merge.list` | 豆包直连清单（HAR 提取精确域名口径） |
| `service/yuanbao-shadowrocket.list` | 元宝直连清单（HAR 筛选口径） |
| `service/yuanbao-merge.list` | 元宝直连清单（HAR 精确域名口径） |

### config/ Shadowrocket 配置

| 文件 | 用途 |
| --- | --- |
| `shadowrocket/Shadowrocket.conf` | Shadowrocket 主配置：策略组与分流规则 |

## 使用方式

- **规则清单**：在主配置里通过 raw 地址引用 `rules/` 下对应清单，规则段指向对应策略组。
- **Clash 配置**：在 Clash 中导入 `Clash/` 下对应文件，节点使用自己的订阅。
- **Shadowrocket 配置**：在 Shadowrocket 中导入 `config/shadowrocket/` 下对应文件，节点使用自己的订阅。
- **订阅脚本**：在 Script Hub 或对应脚本环境运行，脚本内的订阅地址替换为自己的 Provider 链接。

## 备注

- 清单按个人使用场景取舍，不保证覆盖完整或长期有效。
- 豆包、元宝各有两套口径的清单，按需选用，暂未合并。
- 公开规则集的可用性由对应上游项目维护。
