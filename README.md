# IGV Desktop — Sequence Extractor & Drag-Download Edition

**English** | [简体中文](README_CN.md)

An enhanced portable distribution of [IGV (Integrative Genomics Viewer)](https://github.com/igvteam/igv) featuring **feature sequence extraction with customizable flanking regions**, **`Shift + Left-Drag` sequence selection with right-click FASTA download**, and **enhanced ROI sequence download**. Pre-packaged with bundled OpenJDK 21 for **Windows (64-bit)** and **macOS Apple Silicon (M1/M2/M3/M4)** — no separate Java installation required.

---

## Key Features

### 1. `Shift + Left-Drag` Sequence Selection & Right-Click Download
- Hold **`Shift` + Left-Click & Drag** horizontally on the **Sequence track** (or any data track) to highlight any arbitrary genomic interval with a live coordinate and length badge.
- Release the mouse and **right-click** (or two-finger tap on macOS) inside the highlighted blue selection:
  - **`Download Selected Sequence (FASTA)...`**: Save the selected sequence directly as a standard `.fasta` file (80 bp line wrapping, automatically respecting the Sequence track strand orientation).
  - **`Extract / Preview with Flanks...`**: Open the interactive dialog to preview, add upstream/downstream flanks, reverse-complement, copy, or save.
  - **`Copy Selected Sequence`**: Copy the raw sequence directly to the clipboard.
  - **`Save as Region of Interest (ROI)`**: Convert the temporary selection into a persistent IGV ROI.
  - **`Clear Selection`**: Dismiss the highlight overlay.
- *All native IGV interactions remain intact: normal left-drag still pans the view, and `Shift + Click` still zooms in.*

### 2. Feature Right-Click Sequence Extractor with Flanking Regions
- Right-click any gene, exon, or BED/GFF/GTF feature and choose **`Copy Sequence with Flanks...`**.
- Capabilities:
  - Customizable **Upstream (5')** and **Downstream (3')** flanking lengths (bp).
  - **Strand-aware (5' → 3')**: Automatically treats higher coordinates as the 5' upstream region on negative-strand (`-`) features and applies reverse-complement conversion.
  - **Soft-masking**: Optional lowercase flanking regions with UPPERCASE target feature sequence for visual clarity.
  - **Boundary clamping**: Safely clamps coordinates to `[0, chromosome_length]` to prevent out-of-bounds errors.
  - Live monospaced preview, one-click clipboard copy, and `.fasta` file export.

### 3. Enhanced Native ROI Right-Click Menu
- When right-clicking the red bar of a **Region of Interest (ROI)**, two new options are available alongside `Copy sequence`:
  - **`Download Sequence (FASTA)...`**
  - **`Extract Sequence with Flanks...`**

---

## Portable Downloads & Usage

> Note: The `.zip` archives are tracked via **Git LFS**. On GitHub, click the file name and then click **Download raw file** (or clone with `git lfs pull`).

| Platform | Archive | How to Launch |
| :--- | :--- | :--- |
| **Windows 64-bit** | `IGV_v2.19.0_Portable_Win64.zip` | Extract and double-click `igv.bat` |
| **macOS Apple Silicon (M1/M2/M3/M4)** | `IGV_v2.19.0_Mac_M1_AppleSilicon.zip` | Extract and open `IGV_2.19.0.app` |

### macOS First-Launch Note (Gatekeeper)
Because this is a locally built, unsigned custom `.app` bundle, macOS Gatekeeper may display *"app is damaged"* or *"unidentified developer"* on first launch. Run the following command once in **Terminal** to clear the quarantine attribute:

```bash
xattr -cr /path/to/IGV_2.19.0.app
```

### Memory Configuration (Optional)
Default maximum heap memory is set to `8 GB` (`-Xmx8g`).
- **Windows**: Edit `-Xmx8g` in `igv.bat` (e.g., `-Xmx16g`).
- **macOS**: Create or edit `~/.igv/java_arguments` and add `-Xmx16g`.

---

## License

This project is based on [IGV](https://github.com/igvteam/igv) and is licensed under the **MIT License** (see [LICENSE](LICENSE)).

The pre-packaged portable archives bundle **Eclipse Temurin OpenJDK 21**, which is licensed under the **GNU General Public License, version 2, with the Classpath Exception** (full legal notices are included inside `jdk-21/legal/`).
