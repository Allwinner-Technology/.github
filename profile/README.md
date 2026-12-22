<div align="center">

<picture>
  <img alt="Allwinner Technology" src="./assets/banner-light.png" width="320" />
</picture>

<h1>Allwinner Technology · 全志科技</h1>

<p>
  <strong>卓越的智能应用处理器 SoC、高性能模拟器件和无线互联芯片设计厂商</strong><br />
  <sub>An outstanding designer dedicated to intelligent application SoC, high performance analog component and wireless connectivity IC.</sub>
</p>

<p>
  <a href="https://www.allwinnertech.com/">
    <img src="https://img.shields.io/badge/Official_Website-全志官网-0052D9?style=for-the-badge" alt="Official Website" />
  </a>
  <a href="https://developers.allwinnertech.com/">
    <img src="https://img.shields.io/badge/Developer_Platform-开发者平台-00A870?style=for-the-badge" alt="Developer Platform" />
  </a>
  <a href="https://space.bilibili.com/3546861780601772">
    <img src="https://img.shields.io/badge/Bilibili-全志科技-FB7299?style=for-the-badge&logo=bilibili&logoColor=white" alt="Bilibili" />
  </a>
  <a href="https://www.zhihu.com/org/quan-zhi-ke-ji-19">
    <img src="https://img.shields.io/badge/Zhihu-全志科技-0066FF?style=for-the-badge&logo=zhihu&logoColor=white" alt="Zhihu" />
  </a>
</p>

</div>

# Welcome to Allwinner Technology on GitHub

All of Allwinner Technology’s official open-source software, relating to our various series of smart application processor SoCs, is available on this GitHub organization.
To explore the full range of SoCs and solutions from Allwinner Technology, please visit our [Official Website](https://www.allwinnertech.com/).

## Get Started

To get started with our platforms and solutions, visit the [Allwinner Developer Platform](https://developers.allwinnertech.com/). The Developer Platform provides chip documentation, SDK resources, technical articles, announcements, and developer community support.

## Get SDK

Allwinner SDKs are managed with `repo`. The SDK is hosted under the **Allwinner Technology** GitHub organization,
All SDK manifests are centralized in the `manifests` repository. Each chip has its own directory.

| SDK | Type | Entry Manifest |
| --- | --- | --- |
| V821 | Linux | `v821/default.xml` |

To initialize and synchronize the SDK, run:

```bash
mkdir tina-sdk
cd tina-sdk

repo init -u https://github.com/Allwinner-Technology/manifests.git \
          -b main \
          -m <chip_name>/default.xml

repo sync
repo start tina-sdk-dev --all
```

<!-- Uncomment and populate the sections below as open-source repositories are published

## Frameworks

Allwinner core development frameworks provide the foundation for building Linux and RTOS applications on Allwinner SoCs.

| Framework | Project |
|---|---|
| Linux SDK | [Tina Linux](https://github.com/Allwinner-Technology) |
| RTOS SDK | [Melis](https://github.com/Allwinner-Technology) |

## Solutions

Allwinner offers ready-to-use software solutions across industrial, automotive, robotics, vision, multimedia, consumer, and AIoT applications.

| Category | Project |
|---|---|
| Vision & Multimedia | [Project Name](https://github.com/Allwinner-Technology) |
| Industrial & Automotive | [Project Name](https://github.com/Allwinner-Technology) |
| Consumer & AIoT | [Project Name](https://github.com/Allwinner-Technology) |

## AI

Allwinner provides AI-focused toolchains, runtimes, and libraries to enable edge intelligence and neural network acceleration on Allwinner SoCs.

| Category | Project |
|---|---|
| Neural Network SDK | [Project Name](https://github.com/Allwinner-Technology) |

-->

## Social Media & Community

Stay up to date with Allwinner Technology’s latest product launches, technical tutorials, and community updates across our official channels.

- Official Website: [allwinnertech.com](https://www.allwinnertech.com/)
- Developer Platform: [developers.allwinnertech.com](https://developers.allwinnertech.com/)
- Bilibili: [Allwinner Technology](https://space.bilibili.com/3546861780601772)
- Zhihu: [Allwinner Technology](https://www.zhihu.com/org/quan-zhi-ke-ji-19)
- 𝕏: [@AllwinnerTech](https://x.com/allwinnertech)
- YouTube: [@AllwinnerTechnology](https://www.youtube.com/@AllwinnerTechnology)
- Community Support: allwinner-opensource-support@allwinnertech.com
