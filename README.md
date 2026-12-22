曹嘉辉的简历
============

> 📄 **完整简历（PDF）**：[通用版 resume-zh.pdf](https://github.com/cjhonlyone/resume_cjh/releases/download/latest/resume-zh.pdf) ・ [IC 设计岗位版 resume-zh-ic.pdf](https://github.com/cjhonlyone/resume_cjh/releases/download/latest/resume-zh-ic.pdf)

北京航空航天大学 电子信息工程学院 信号与信息处理专业博士（2026 年毕业），现从事 IC 设计工作，前端与后端均有涉及。

- 博士期间研究方向：MIMO 雷达波形设计与信号处理、软件定义无线电、高速实时信号处理
- 工程经验：7 年 FPGA / 数字电路 / 嵌入式系统设计开发，熟悉 Verilog、C、Python
- 科研成果：以第一作者发表 SCI 论文 3 篇、EI 会议论文 3 篇（IEEE TAES、Electronics Letters、IEEE Radar Conf. 等）
- 开源项目：
  - [NandFlashController](https://github.com/cjhonlyone/NandFlashController)：支持 ONFI 2.1 的多路 NAND Flash 控制器 IP
  - [picorv32_Xilinx](https://github.com/cjhonlyone/picorv32_Xilinx)：基于 PicoRV32 RISC-V 软核的网络通信 SoC
  - AXI IP 核套件：[ADC-lvds](https://github.com/cjhonlyone/ADC-lvds)、[axi_dna](https://github.com/cjhonlyone/axi_dna)、[axi_max1270](https://github.com/cjhonlyone/axi_max1270) 等

联系方式：caojiahui@buaa.edu.cn ・ GitHub [@cjhonlyone](https://github.com/cjhonlyone)

文件说明
--------

每次推送到 `main` 分支后，GitHub Actions 会自动编译两份 PDF 并发布到
[Release `latest`](https://github.com/cjhonlyone/resume_cjh/releases/tag/latest)，仓库中不再保存 PDF 文件。

| 文件 | 说明 |
| --- | --- |
| [`resume-zh.tex`](resume-zh.tex) | 中文简历（通用版，侧重科研与教学） |
| [`resume-zh-ic.tex`](resume-zh-ic.tex) | 中文简历（芯片 / FPGA 设计岗位版） |
| [`resume.cls`](resume.cls) | LaTeX 简历模板 |

编译
----

需要 XeLaTeX、latexmk，以及字体 IBM Plex（Serif、Mono）、Noto Serif CJK SC 和 LaTeX 宏包 `fontawesome5`。
Debian/Ubuntu 下可执行：

```sh
sudo apt install texlive-xetex latexmk texlive-fonts-extra fonts-ibm-plex fonts-noto-cjk
```

然后编译单个文件：

```sh
latexmk -xelatex resume-zh.tex
latexmk -xelatex resume-zh-ic.tex
```

也可以直接 `make` 编译两份简历，或用 `make docker` / `make podman` 在容器中编译。

致谢与许可
----------

简历模板来自 [Weitian LI 的 resume](https://github.com/liweitianux/resume)，其又基于
[YAAC: Another Awesome CV](https://github.com/darwiin/yaac-another-awesome-cv) 和
[Plasmati Graduate CV](https://www.latextemplates.com/template/plasmati-graduate-cv)。

- 模板 [`resume.cls`](resume.cls) 遵循 [LPPL 1.3c](https://www.latex-project.org/lppl.txt)
- 简历内容遵循 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

---

Jiahui Cao's Resume
===================

> 📄 **Full resume (PDF, in Chinese)**: [general version resume-zh.pdf](https://github.com/cjhonlyone/resume_cjh/releases/download/latest/resume-zh.pdf) ・ [IC design version resume-zh-ic.pdf](https://github.com/cjhonlyone/resume_cjh/releases/download/latest/resume-zh-ic.pdf)

Ph.D. in Signal and Information Processing from the School of Electronic and Information Engineering,
Beihang University (2026). Currently working in IC design, covering both front-end and back-end.

- Ph.D. research: MIMO radar waveform design and signal processing, software-defined radio, high-speed real-time signal processing
- Engineering: 7 years of FPGA / digital circuit / embedded system design; proficient in Verilog, C and Python
- Publications: 3 SCI journal papers and 3 EI conference papers as first author (IEEE TAES, Electronics Letters, IEEE Radar Conf., etc.)
- Open-source projects:
  - [NandFlashController](https://github.com/cjhonlyone/NandFlashController): multi-channel NAND Flash controller IP compliant with ONFI 2.1
  - [picorv32_Xilinx](https://github.com/cjhonlyone/picorv32_Xilinx): networking SoC built around the PicoRV32 RISC-V soft core
  - AXI IP core suite: [ADC-lvds](https://github.com/cjhonlyone/ADC-lvds), [axi_dna](https://github.com/cjhonlyone/axi_dna), [axi_max1270](https://github.com/cjhonlyone/axi_max1270), etc.

Contact: caojiahui@buaa.edu.cn ・ GitHub [@cjhonlyone](https://github.com/cjhonlyone)

Files
-----

On every push to `main`, GitHub Actions builds both PDFs and publishes them to the
[`latest` release](https://github.com/cjhonlyone/resume_cjh/releases/tag/latest); PDFs are no longer stored in the repository.

| File | Description |
| --- | --- |
| [`resume-zh.tex`](resume-zh.tex) | Chinese resume (general version, focused on research and teaching) |
| [`resume-zh-ic.tex`](resume-zh-ic.tex) | Chinese resume (for IC / FPGA design positions) |
| [`resume.cls`](resume.cls) | LaTeX resume template |

Build
-----

Requires XeLaTeX, latexmk, the fonts IBM Plex (Serif, Mono) and Noto Serif CJK SC, and the LaTeX package `fontawesome5`.
On Debian/Ubuntu:

```sh
sudo apt install texlive-xetex latexmk texlive-fonts-extra fonts-ibm-plex fonts-noto-cjk
```

Then build each file:

```sh
latexmk -xelatex resume-zh.tex
latexmk -xelatex resume-zh-ic.tex
```

Or simply run `make` to build both, or `make docker` / `make podman` to build in a container.

Credits & License
-----------------

The template is based on [Weitian LI's resume](https://github.com/liweitianux/resume), which in turn is based on
[YAAC: Another Awesome CV](https://github.com/darwiin/yaac-another-awesome-cv) and
[Plasmati Graduate CV](https://www.latextemplates.com/template/plasmati-graduate-cv).

- The template [`resume.cls`](resume.cls) is licensed under [LPPL 1.3c](https://www.latex-project.org/lppl.txt)
- The resume content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
