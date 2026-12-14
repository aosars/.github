<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aosar-dark.svg">
    <img src="assets/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture（汽车开放软件架构）</p>

[English](https://github.com/aosars/.github/blob/main/profile/README.md) · [简体中文](https://github.com/aosars/.github/blob/main/profile/README.zh-CN.md)

AOSAR 是一个独立的汽车基础软件（BSW）项目，从 Classic 起步，长期面向 Adaptive 与面向服务的架构（SOA）发展。

Classic 以 AUTOSAR CP R26-11 为参考，采用 C11 实现基础软件，对外提供兼容 C99 的接口。配置工具计划使用 Rust 开发，命令行和图形界面共用配置模型、校验与代码生成逻辑。

Classic 使用模拟 CAN 驱动和手写配置表，已在 Windows 和 Linux 主机上通过 RX-01 至 RX-08。MCU 验证尚未完成。

[项目路线图](https://github.com/aosars/aosar/blob/main/ROADMAP.zh-CN.md)
· [Classic 架构](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.zh-CN.md)
· [配置工具设计](https://github.com/aosars/aosar-classic/blob/main/config/README.zh-CN.md)

AOSAR 自有的代码与文档采用 [Apache-2.0](../LICENSE) 许可证。第三方组件仍适用各自的许可证。

Copyright 2026 AOSAR.
