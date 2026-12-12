<div align="center">

# StoryLab

**芙桃（FKSTao）本地故事模型 · PC 调参台**

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20CPU-green?style=flat-square&logo=windows)](#)
[![Framework](https://img.shields.io/badge/Framework-Python-blue?style=flat-square&logo=python)](#)
[![Model](https://img.shields.io/badge/Model-1.5M%20PLE%20int4-blueviolet?style=flat-square)](#)
[![Companion](https://img.shields.io/badge/Device-FKSTao%20芙桃-orange?style=flat-square)](https://github.com/FuKouShengTao/FKSTao)
[![DSH](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

</div>

在 PC 上（**纯 CPU，不占 GPU，不碰硬件**）直接跑芙桃那颗 1.5M 参数 PLE 故事模型，
把**所有采样参数摊成滑块**，直观看它在没有设备限制时能写到什么程度。

### 权重三档视角

- **fp32 原始** — 模型真上限：无量化损失，这是"天花板"；上下文直接用满 seq_len（zh4=512），不受设备 256 限制。
- **int4 模拟** — 按设备同款 int4 group 量化再反量化、浮点累加：反映量化损失。
- **设备真机 int8 定点** — 需在设备上验证（见 [S3生成极限报告.md](S3生成极限报告.md)）。

### 功能

- **滑块调参** — temperature / top-k / top-p / repeat penalty 等全摊开，即时预览生成文本。
- **量化对照** — fp32 与 int4 同参数并排，看"量化到底丢了多少"。
- **tokenizer** — 内置 `tokenizer.json`，与设备端词表一致。
- **极限报告** — S3 真机吞吐/生成上限实测结论（[S3生成极限报告.md](S3生成极限报告.md)）。

### 启动

```powershell
python storylab.py
```

依赖与权重放置见 [使用教程.md](使用教程.md)（`ckpts/` 权重与 `test-models/` 测试模型不入库，自行放置）。

### 相关仓库

- **[FKSTao](https://github.com/FuKouShengTao/FKSTao)** — 芙桃固件（ESP32-S3 / WROOM-32E 离线 AI 控制台），调好的参数同步回设备即用。

## 许可

Copyright (c) 2026 FuKouShengTao

StoryLab 依 **GPL-3.0** 授权发布（与芙桃主项目一致）：可自由使用、修改与再分发，再分发须同协议并保留版权声明；没有任何担保。完整条款见 [LICENSE](LICENSE)。
