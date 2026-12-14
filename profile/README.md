<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aosar-dark.svg">
    <img src="assets/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture</p>

[English](https://github.com/aosars/.github/blob/main/profile/README.md) · [简体中文](https://github.com/aosars/.github/blob/main/profile/README.zh-CN.md)

AOSAR is an independent automotive basic software (BSW) project. We are starting
with Classic, with a longer-term direction toward Adaptive and service-oriented
architectures (SOA).

Classic uses AUTOSAR CP R26-11 as its reference. Its C11 modules expose
C99-compatible interfaces. The planned Rust configuration tool will share a
model, validation and code generation across its command-line and graphical
interfaces.

Classic passes RX-01 through RX-08 on Windows and Linux with a simulated CAN
driver and handwritten configuration tables. MCU validation is still pending.

[Project roadmap](https://github.com/aosars/aosar/blob/main/ROADMAP.md)
· [Classic architecture](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.md)
· [Configuration tool design](https://github.com/aosars/aosar-classic/blob/main/config/README.md)

AOSAR-owned code and documentation are licensed under [Apache-2.0](../LICENSE).
Third-party components retain their own licenses.

Copyright 2026 AOSAR.
