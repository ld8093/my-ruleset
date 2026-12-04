# 规则集补齐记录

> 仅存九号出行、豆包、元宝三套规则集的整理口径与落库状态。

## 一、九号出行（Ninebot）

- **抓包依据**：2026-12-04 抓包 603 条请求、19 个主机。
- **构成**：22 条 = 21 条精确主机 + 1 条 `DOMAIN-SUFFIX,ninebot.cn`。
- **精确主机**：HAR 实抓 8 条（`cn-cbu-gateway` / `h5-bj` / `api-jhcx-v6-bj` / `steeldust` / `cnnx-omsgw` / `api-passport-bj` / `avatar-cn` / `oms-oss-public`）；官网与证书实访 13 条（`api5-bj.ninebot.cn`、`account-bj`、`account`、`sso`、`app.ninebot.cn`、`app.ninebot.com`、`webdeveloper`、`developer-home`、`www`、四条 `app-*-cdn.ninebot.cn`）。
- **不加 `ninebot.com` 整域后缀**：该域下混有埋点主机，纳入即违背只收业务域的口径。代价是新编号节点不预置命中，由 `GEOIP,CN` 兜底。
- **不收**：`segway.com`（海外）、`segway.com.cn`（归属未证）、`ninebot.com.cn`（503）、`ninebot-link.com`（企业端）、`segway-ninebot.com`（邮件域）。

## 二、豆包（Doubao）

- **来源**：原 `doubao-merge.list` 75 条，剔纯采集域后 61 条；Loon / Shadowrocket 另带 4 条 `IP-ASN`，共 65 条。
- **剔除**：`i.snssdk.com`、`log.snssdk.com`、`log.doubao.com`、`ma.zijieapi.com`、`mon.zijieapi.com`、`timon.zijieapi.com`、`mmt-log-report.zijieapi.com`、`pitaya.bytedance.com`、`dig.bdurl.net`、`lf3-short.ibytedapm.com`，以及整域后缀 `snssdk.com` / `zijieapi.com` / `ibytedapm.com` / `bdurl.net`。
- **保留的边界域**：`abtest-ch.snssdk.com`（AB 分流）、`security.snssdk.com`（风控校验）属业务链路；`snssdk.com`、`zijieapi.com` 后缀下的功能主机（`ecomuser` / `jsb` / `lf` / `polaris` / `tnc*` / `vcs`）走精确匹配。

## 三、元宝（Yuanbao）

- **来源**：原 `yuanbao-merge.list` 59 条，剔纯采集域后 52 条。
- **剔除**：`oth.str.beacon.qq.com`、`otheve.beacon.qq.com`、`h.trace.qq.com`、`rumt-zh.com`，以及整域后缀 `beacon.qq.com` / `byat.cn` / `rumt-zh.com`。
- **保留的边界域**：`data.ab.qq.com`（实验配置）、`smscat.byat.cn`（验证码短信）、`tdid.m.qq.com`（设备标识，须走境内出口以免 IP 与账号归属不一致）、`mazu.m.qq.com` 与 `rmonitor.qq.com`（监控，暂留）。

## 四、三客户端与落库

- 命名 `<应用>-<客户端>.list`，三种格式均为纯文本三段式 `TYPE,值,DIRECT`，仅首行标题，无其它注释。
- Clash 版为纯文本而非 yaml provider：FlClash 规则集入口按文本逐行解析，yaml 的 `payload:` 结构读不出规则。
- 现行版本 commit `b888586`（含 `65da253` 的九号 Loon），九份均已远端与本地逐字节校验。
- 旧四份 `doubao-merge.list` / `doubao-shadowrocket.list` / `yuanbao-merge.list` / `yuanbao-shadowrocket.list` 保留未动，切换实测后另行决定是否删除。

## 五、名单定位

三份名单只做一件事：让这三个 App 的流量走境内直连，不因解析到境外节点而落到代理。表内域名同时获得“不被拦截规则误伤”的豁免，因此只收业务域；拦截规则由本人另行维护。
