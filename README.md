# IGV Desktop — Sequence Extractor & Drag-Download Edition

基于官方 [IGV (Integrative Genomics Viewer)](https://github.com/igvteam/igv) 开发的增强绿色便携版，新增**特定 Feature 上下游序列提取**、**`Shift + 左键拖拽` 拉选序列右键下载 FASTA** 以及 **ROI 红条右键下载**功能，提供 **Windows 64 位** 与 **Mac M1/M2/M3/M4 (Apple Silicon)** 开箱即用便携包（内置 OpenJDK 21，免安装 Java）。

---

## 新增功能一览

### 1. `Shift + 左键拖拽` 拉选序列 → 右键下载 FASTA
- 在 **Sequence 序列轨道** 或任意数据轨道上，按住 **`Shift` + 鼠标左键横向拖拽**，实时绘制蓝色半透明高亮选区并显示坐标与长度。
- 松开后在选区上**点击鼠标右键**（Mac 双指轻点），即可：
  - **`Download Selected Sequence (FASTA)...`**：一键保存为 `.fasta` 文件（自动识别序列轨道正负链方向，80 bp 折行）；
  - **`Extract / Preview with Flanks...`**：打开交互弹窗预览、微调上下游扩展、反向互补或复制；
  - **`Copy Selected Sequence`**：直接复制到剪贴板；
  - **`Save as Region of Interest (ROI)`**：将选区保存为持久化 ROI；
  - **`Clear Selection`**：清除选区。
- *原有操作完全保留：普通左键拖拽仍为平移视图，`Shift + 单击` 仍为放大视图。*

### 2. 特定 Feature 右键自定义上下游序列提取
- 在任意基因、外显子或 BED/GFF/GTF Feature 上**右键点击** → 选择 **`Copy Sequence with Flanks...`**。
- 支持：
  - 自定义 **Upstream (5')** 与 **Downstream (3')** 扩展碱基数（bp）；
  - **链方向感知（Strand-aware）**：负链自动将高坐标侧作为 5' 上游并进行反向互补，确保 5' → 3' 方向；
  - **软遮蔽（Soft-masking）**：上下游调控区小写、核心 Feature 大写；
  - **染色体边界保护**：自动防止坐标 $< 0$ 或超出染色体末端；
  - 实时预览、复制到剪贴板、另存为 `.fasta`。

### 3. 原生 ROI 红条右键下载增强
- 使用工具栏 Region of Interest（红色方括号）工具标记区间后，右键点击顶部红条，新增 **`Download Sequence (FASTA)...`** 与 **`Extract Sequence with Flanks...`**。

---

## 便携版下载与使用

| 平台 | 便携包文件 | 启动方式 |
| :--- | :--- | :--- |
| **Windows 64-bit** | `IGV_v2.19.0_Portable_Win64.zip` | 解压后直接双击 `igv.bat` |
| **macOS Apple Silicon (M1/M2/M3/M4)** | `IGV_v2.19.0_Mac_M1_AppleSilicon.zip` | 解压后运行 `IGV_2.19.0.app` |

> **macOS 首次打开提示**：由于为本地自定义编译的未签名应用，首次打开如提示“无法验证开发者”或“应用已损坏”，请在终端执行一次：
> ```bash
> xattr -cr /你的路径/IGV_2.19.0.app
> ```

---

## License

This project is based on [IGV](https://github.com/igvteam/igv) and is licensed under the **MIT License** (see [LICENSE](LICENSE)).

The pre-packaged portable archives bundle **Eclipse Temurin OpenJDK 21**, which is licensed under the **GNU General Public License, version 2, with the Classpath Exception** (full legal notices are included inside `jdk-21/legal/`).
