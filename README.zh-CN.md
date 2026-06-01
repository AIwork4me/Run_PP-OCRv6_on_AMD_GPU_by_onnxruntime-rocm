# 在 AMD GPU 上使用 ONNX Runtime ROCm 运行 PP-OCRv6

[English README](README.md)

本仓库提供一个已经验证通过的 Jupyter Notebook，用于在 **AMD Radeon GPU** 上通过 **ONNX Runtime ROCm** 运行 **PP-OCRv6**。该项目面向希望在 [Radeon AnruiCloud](https://radeon.anruicloud.com/) 上直接运行和复现实验的用户。

Notebook 使用 [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx) 中的纯 ONNX 实现，自动下载 PP-OCRv6 tiny 检测模型和识别模型，分别运行 CPU 与 AMD GPU 路径，并验证二者输出一致。

![PP-OCRv6 OCR result on AMD GPU](result.png)

## Notebook 内容

- 安装并验证 `onnxruntime-rocm`
- 检查 AMD GPU 执行 provider
- 下载 PP-OCRv6 ONNX 检测模型和识别模型
- 使用 CPU 和 AMD GPU 分别运行 OCR
- 验证 CPU 与 GPU 输出一致性
- 可视化 OCR 检测框和识别文本
- 演示批量 OCR、仅检测、仅识别用法

## 在 Radeon AnruiCloud 上运行

1. 打开 [https://radeon.anruicloud.com/](https://radeon.anruicloud.com/)。
2. 启动带 AMD Radeon GPU 的 ROCm Jupyter 环境。
3. 在 Jupyter 工作区上传或克隆本仓库：

```bash
git clone https://github.com/AIwork4me/Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm.git
cd Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm
```

4. 打开 Notebook：

```text
Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm.ipynb
```

5. 从上到下依次运行所有单元格。

## 环境信息

该 Notebook 已在以下环境验证：

| 项目 | 值 |
| --- | --- |
| Python | 3.12.3 |
| ONNX Runtime | 1.22.2 |
| GPU | AMD Radeon Graphics |
| GFX version | gfx1100 |
| Providers | `MIGraphXExecutionProvider`, `ROCMExecutionProvider`, `CPUExecutionProvider` |

Notebook 会安装所需 Python 包：

```bash
pip install onnxruntime-rocm opencv-python numpy pyclipper matplotlib -i https://mirrors.aliyun.com/pypi/simple/
```

## CPU 与 GPU 一致性结果

已验证运行使用的是上游 PP-OCRv6 ONNX 项目中的 `general_ocr_002.png`。

| 检查项 | 结果 |
| --- | --- |
| 测试图片 | `general_ocr_002.png` |
| 图片尺寸 | 896 x 528 |
| 检测文本区域 | 30 |
| 文本完全一致 | 30 / 30 |
| 置信度最大差异 | 0.00e+00 |
| 检测框完全一致 | 30 / 30 |
| 结论 | PASS |

CPU 与 AMD GPU 在识别文本、置信度和检测框结果上保持一致。

## Notebook 流程

1. 验证 Python、ONNX Runtime、OpenCV、NumPy 和可用 execution providers。
2. 在可用时通过 `rocm-smi` 查看 AMD GPU 信息。
3. 克隆 [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx)。
4. 下载 PP-OCRv6 tiny ONNX 检测模型和识别模型。
5. 使用 CPU 路径运行 OCR，作为参考输出。
6. 使用 `MIGraphXExecutionProvider` 在 AMD GPU 上运行 OCR。
7. 对比 CPU 与 GPU 的文本、置信度和检测框输出。
8. 在图片上绘制检测框和识别标签。
9. 演示批量 OCR、仅检测和仅识别用法。

## 常见问题

| 问题 | 建议处理方式 |
| --- | --- |
| 未看到 `MIGraphXExecutionProvider` | 确认环境已安装 ROCm 和 `onnxruntime-rocm`。 |
| `libhipblas.so.2 not found` | `ln -sf /opt/rocm/lib/libhipblas.so.3 /opt/rocm/lib/libhipblas.so.2` |
| `librocm_smi64.so.7 not found` | `ln -sf /opt/rocm/lib/librocm_smi64.so.1 /opt/rocm/lib/librocm_smi64.so.7` |
| `libamdhip64.so.6 not found` | `ln -sf /opt/rocm/lib/libamdhip64.so.7 /opt/rocm/lib/libamdhip64.so.6` |
| 出现 MIGraphX warning | 部分 warning 可能出现在 provider 初始化阶段，请以一致性验证结果为准。 |

## 参考项目

- [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx)
- [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [ONNX Runtime ROCm Execution Provider](https://onnxruntime.ai/docs/execution-providers/ROCm-ExecutionProvider.html)
