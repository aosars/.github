<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aosar-dark.svg">
    <img src="assets/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture（汽车开放软件架构）</p>

[English](https://github.com/aosars/.github/blob/main/profile/README.md) · [简体中文](https://github.com/aosars/.github/blob/main/profile/README.zh-CN.md)

[AOSAR](https://github.com/aosars/aosar/blob/main/README.zh-CN.md) 是一个独立的汽车基础软件（BSW）项目。
我们从 [AOSAR Classic][classic] 起步，
长期目标包括 Adaptive 和面向服务的架构（SOA）。

[文档门户](https://docs.aosar.org/zh/)
· [Classic 文档](https://docs.aosar.org/aosar-classic/zh/)
· [架构](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.zh-CN.md)
· [项目路线图](https://github.com/aosars/aosar/blob/main/ROADMAP.zh-CN.md)

Classic 以 AUTOSAR CP R26-11 为参考，采用 C11 实现，对外提供兼容 C99 的接口。
主机示例通过 Com、PduR、LSduR 和 CanIf 收发经典 CAN 和 CAN FD 帧。

Classic 使用模拟 CAN 驱动和手写配置表，已在 Windows 和 Linux 主机上通过 RX-01 至 RX-08。
MCU 验证尚未完成。计划中的 [Rust 配置工具](https://github.com/aosars/aosar-classic/blob/main/config/README.zh-CN.md)
将让命令行和图形界面共用配置模型、校验与代码生成逻辑。

[贡献指南](https://github.com/aosars/aosar/blob/main/CONTRIBUTING.zh-CN.md)
· [品牌素材](https://github.com/aosars/aosar/blob/main/brand/README.zh-CN.md)

一般咨询请发邮件至 [contact@aosar.org](mailto:contact@aosar.org)。

许可条款请参阅各仓库的许可证。第三方材料仍适用各自的条款。

Copyright 2026 AOSAR.

[classic]: https://github.com/aosars/aosar-classic/blob/main/README.zh-CN.md
