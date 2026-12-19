<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aosar-dark.svg">
    <img src="assets/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture</p>

[English](https://github.com/aosars/.github/blob/main/profile/README.md) · [简体中文](https://github.com/aosars/.github/blob/main/profile/README.zh-CN.md)

[AOSAR](https://github.com/aosars/aosar) is an independent automotive basic
software (BSW) project. Our first implementation is
[AOSAR Classic](https://github.com/aosars/aosar-classic). Adaptive and
service-oriented architectures (SOA) are longer-term goals.

[Documentation portal](https://docs.aosar.org/)
· [Classic documentation](https://docs.aosar.org/aosar-classic/)
· [Architecture](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.md)
· [Project roadmap](https://github.com/aosars/aosar/blob/main/ROADMAP.md)

Classic uses AUTOSAR CP R26-11 as a reference. Its C11 modules expose
C99-compatible interfaces. The host example sends and receives Classical CAN
and CAN FD frames through Com, PduR, LSduR and CanIf.

With a simulated CAN driver and handwritten configuration tables, Classic
passes RX-01 through RX-08 on Windows and Linux. MCU validation is pending.
The planned [Rust configuration tool](https://github.com/aosars/aosar-classic/blob/main/config/README.md)
will share a model, validation and code generation between its CLI and GUI.

[Contributing](https://github.com/aosars/aosar/blob/main/CONTRIBUTING.md)
· [Brand assets](https://github.com/aosars/aosar/blob/main/brand/README.md)

For general inquiries, email [contact@aosar.org](mailto:contact@aosar.org).

See each repository for its license. Third-party materials retain their own terms.

Copyright 2026 AOSAR.
