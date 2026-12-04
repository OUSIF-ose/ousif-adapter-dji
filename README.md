# ousif-adapter-dji

> OUSIF DJI 无人机适配器（P0，待共建）。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/calvinusys
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 设备适配器（无人机） |
| 责任 SIG | Adapter SIG |
| 许可 | Apache-2.0 |
| 站点状态 | 待共建（planned / 待联调） |

## 与站点适配器目录的对应

站点 `https://152.136.39.242/ousif/#adapters` 中 `dji-cloud` 条目的口径是：

- 协议：MQTT / Cloud API；版本：待联调；状态：待共建
- 需先取得厂商接口授权、明确设备型号与固件版本，再实现并验证
- 当前**不声明任何设备型号兼容性**，也不提供运动控制实现

## 共建路径

1. 提交共建任务，说明接口版本、可提供的资料与测试设备。
2. 按统一消息契约实现遥测映射、指令下发与两阶段回执（`ACCEPTED` → `SUCCEEDED`/`FAILED`）。
3. 完成本地联锁、租约代次与过期校验后，登记受控联调证据。
4. 通过 `ousif-conformance-suite` 用例后发布版本。

过渡期可先用通用通道接入：`ousif-http`、`ousif-ws`、`mqtt5`（站点目录均标记「可运行」），工具包见 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。

## 协议口径（V1.0 草案）

物模型三要素（属性/事件/服务）、能力分级 L1–L5（V1.0 到 L4）、六级 Topic 七通道、18 位设备编码（2+4+12）。详见 `ousif-protocol-spec`。

## 参与共建

CLA/DCO 双轨；代码变更需单测、静态分析与安全扫描。GitHub/Gitee 通过 `.github/workflows/mirror-to-gitee.yml` 对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。
