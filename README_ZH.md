<div align="center">

# 13.3inch DSI LCD

**1920 × 1080 IPS 显示屏 · 十点电容触摸 · DSI 接口**

[English](README.md) | **简体中文**

[产品页面](https://www.waveshare.com/13.3inch-dsi-lcd.htm) · [使用教程](https://www.waveshare.com/wiki/13.3inch_DSI_LCD) · [结构图纸](hardware/mechanical/) · [三维模型](hardware/mechanical/13.3inch-DSI-LCD.stp)

<img src="docs/images/13.3inch-DSI-LCD.png" alt="微雪 13.3inch DSI LCD" width="780">

</div>

## 产品介绍

微雪 13.3inch DSI LCD 是一款适用于树莓派的全高清 IPS 电容触摸显示屏，分辨率为 1920 × 1080，支持十点触摸。显示采用 DSI 接口，触摸采用 I²C 通信，支持通过软件调节背光亮度，配备钢化玻璃面板。

本仓库提供产品的结构尺寸图、二维 CAD 图纸及三维模型，方便进行外壳设计、安装孔位确认和整机结构适配。接线、系统配置及显示设置请参阅[官方使用教程](https://www.waveshare.com/wiki/13.3inch_DSI_LCD)。

## 产品特性

| 项目 | 说明 |
| --- | --- |
| 显示屏 | 13.3 英寸 IPS |
| 分辨率 | 1920 × 1080 像素 |
| 触摸方式 | 十点电容触摸 |
| 接口 | DSI 显示接口 · I²C 触摸通信 |
| 亮度调节 | 支持软件调节背光亮度 |
| 玻璃面板 | 钢化玻璃，硬度 6H |
| 适用主板 | 树莓派 5 / 4B / 3B+ / 3A+ / 3B；CM5 / CM4 / CM3+ / CM3 需搭配合适的底板 |
| 操作系统 | Raspberry Pi OS，支持的版本及配置方法见使用教程 |

## 资料下载

| 资料 | 文件链接 | 用途 |
| --- | --- | --- |
| 结构尺寸图 | [PDF](hardware/mechanical/13.3inch-DSI-LCD.pdf) | 查看整体尺寸、安装孔位及正面、侧面、背面视图 |
| 二维 CAD 图纸 | [DWG](hardware/mechanical/13.3inch-DSI-LCD.dwg) | 导入 CAD 软件，用于安装和外壳设计 |
| 三维 CAD 模型 | [STEP / STP](hardware/mechanical/13.3inch-DSI-LCD.stp) | 检查装配配合及外壳空间 |
| 产品详情 | [官方产品页面](https://www.waveshare.com/13.3inch-dsi-lcd.htm) | 查看产品规格、配件及可选版本 |
| 使用说明 | [官方使用教程](https://www.waveshare.com/wiki/13.3inch_DSI_LCD) | 查看接线、软件配置及常见问题 |

### 图纸使用方法

1. 先查看 PDF，确认产品外形尺寸和安装孔位。
2. 在 GitHub 文件页面点击 **Download raw file** 下载 DWG 或 STEP 文件，再使用兼容的 CAD 软件打开。
3. 外壳定稿前，请根据实物版本及所选背板配置核对结构尺寸。

## 仓库结构

```text
13.3inch-DSI-LCD/
├── README.md
├── README_ZH.md
├── docs/
│   └── images/                  # 产品图片
└── hardware/
    └── mechanical/
        ├── README.md
        ├── README_ZH.md
        ├── 13.3inch-DSI-LCD.pdf  # 结构尺寸图
        ├── 13.3inch-DSI-LCD.dwg  # 二维 CAD 图纸
        └── 13.3inch-DSI-LCD.stp  # 三维 CAD 模型
```

## 技术支持

安装及配置问题请先查阅[官方使用教程](https://www.waveshare.com/wiki/13.3inch_DSI_LCD)。如发现仓库资料缺失或文件有误，请[提交 Issue](https://github.com/waveshareteam/13.3inch-DSI-LCD/issues)，并注明产品版本及对应文件名。
