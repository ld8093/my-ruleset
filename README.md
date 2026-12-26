# 我的代理规则集与自用配置

把原来分散在几个仓库里的分流规则、客户端配置和订阅合并脚本统一整理到这个仓库，方便集中维护。规则清单按 Loon、Clash、Shadowrocket 三个客户端分别存放，均按各自客户端的规则集语法编写；配置只提供分流编排，不含节点、订阅链接或任何凭证。

## 目录结构

### Clash/ Clash 配置与脚本

| 文件 | 用途 |
| --- | --- |
| `DNS防泄漏.yaml` | Clash 配置：DNS 分流防泄漏、规则集、地区代理组与分流规则 |
| `Merge.yaml` | 合并后的 Clash 主配置 |
| `Merge 2.yaml` | 另一版 Clash 配置副本 |
| `Subscription link.js` | 双订阅合并脚本，按 Provider 拆分挂载到不同策略组 |
| `覆写脚本.list` | 覆写规则脚本 |
| `rules/` | Clash（Mihomo）规则集：`behavior: classical`、`format: text`，规则行不带策略列 |

### loon/ Loon 规则集

Loon 远程规则集，规则行不带策略列，引用时在 `[Remote Rule]` 或 `[Rule]` 指定策略。

| 文件 | 用途 |
| --- | --- |
| `rules/MyDirect.list` | 国内站点直连域名 |
| `rules/foreign.list` | 国外 / 开发相关域名，走代理分组 |
| `rules/REJECT.list` | 广告 / 追踪域名，配合 REJECT 策略使用 |
| `rules/china-mobile.list` | 中国移动直连清单（含云盘 / 移动爱家 / 中国移动 App） |
| `rules/doubao.list` | 豆包直连清单 |
| `rules/ninebot.list` | 九号出行直连清单 |
| `rules/yuanbao.list` | 元宝直连清单 |

### Shadowrocket/ 配置与规则集

| 文件 | 用途 |
| --- | --- |
| `Shadowrocket.conf` | Shadowrocket 主配置：策略组与分流规则 |
| `rules/MyDirect.list` | 国内站点直连域名 |
| `rules/foreign.list` | 国外 / 开发相关域名，走代理分组 |
| `rules/REJECT.list` | 广告 / 追踪域名，配合 REJECT 策略使用 |
| `rules/china-mobile.list` | 中国移动直连清单（含云盘 / 移动爱家 / 中国移动 App） |
| `rules/doubao.list` | 豆包直连清单 |
| `rules/ninebot.list` | 九号出行直连清单 |
| `rules/yuanbao.list` | 元宝直连清单 |
| `rules/Script Hub.list` | Script Hub 重写 / 策略转换规则 |

## 使用方式

- **规则清单**：在主配置里通过 raw 地址引用对应客户端 `rules/` 下的同名清单，规则段指向对应策略组。
- **Clash 配置**：在 Clash 中导入 `Clash/` 下对应文件，节点使用自己的订阅。
- **Shadowrocket 配置**：在 Shadowrocket 中导入 `Shadowrocket/` 下对应文件，节点使用自己的订阅。
- **订阅脚本**：在 Script Hub 或对应脚本环境运行，脚本内的订阅地址替换为自己的 Provider 链接。

## 备注

- 清单按个人使用场景取舍，不保证覆盖完整或长期有效。
- 豆包、元宝、九号出行、中国移动及自用通用规则均按客户端分别提供同名清单。
- 公开规则集的可用性由对应上游项目维护。
