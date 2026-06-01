# Run PP-OCRv6 on AMD GPU with ONNX Runtime ROCm

[中文说明](README.zh-CN.md)

This repository provides a verified Jupyter Notebook for running **PP-OCRv6** on an **AMD Radeon GPU** with **ONNX Runtime ROCm**. It is designed for users who want to run the notebook directly on [Radeon AnruiCloud](https://radeon.anruicloud.com/).

The notebook uses the pure ONNX implementation from [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx), downloads the PP-OCRv6 tiny detection and recognition ONNX models, runs OCR with CPU and AMD GPU providers, and verifies that the results are aligned.

![PP-OCRv6 OCR result on AMD GPU](result.png)

## What This Notebook Covers

- Install and verify `onnxruntime-rocm`
- Confirm AMD GPU execution providers
- Download PP-OCRv6 ONNX detection and recognition models
- Run OCR with CPU and AMD GPU execution
- Verify CPU vs GPU result alignment
- Visualize OCR boxes and recognized text
- Run detection-only and recognition-only examples

## Run on Radeon AnruiCloud

1. Open [https://radeon.anruicloud.com/](https://radeon.anruicloud.com/).
2. Start a ROCm-enabled Jupyter environment with an AMD Radeon GPU.
3. Upload or clone this repository in the Jupyter workspace:

```bash
git clone https://github.com/AIwork4me/Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm.git
cd Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm
```

4. Open the notebook:

```text
Run_PP-OCRv6_on_AMD_GPU_by_onnxruntime-rocm.ipynb
```

5. Run the cells from top to bottom.

## Environment

The notebook was verified with:

| Item | Value |
| --- | --- |
| Python | 3.12.3 |
| ONNX Runtime | 1.22.2 |
| GPU | AMD Radeon Graphics |
| GFX version | gfx1100 |
| Providers | `MIGraphXExecutionProvider`, `ROCMExecutionProvider`, `CPUExecutionProvider` |

The notebook installs the Python packages it needs:

```bash
pip install onnxruntime-rocm opencv-python numpy pyclipper matplotlib -i https://mirrors.aliyun.com/pypi/simple/
```

## CPU vs GPU Alignment Result

The verified run uses `general_ocr_002.png` from the upstream PP-OCRv6 ONNX project.

| Check | Result |
| --- | --- |
| Test image | `general_ocr_002.png` |
| Image size | 896 x 528 |
| Detected text regions | 30 |
| Text exact match | 30 / 30 |
| Max confidence score difference | 0.00e+00 |
| Bounding box exact match | 30 / 30 |
| Verdict | PASS |

The CPU and AMD GPU results are aligned for recognized text, confidence scores, and bounding boxes.

## Notebook Workflow

1. Verify Python, ONNX Runtime, OpenCV, NumPy, and available execution providers.
2. Check AMD GPU information with `rocm-smi` when available.
3. Clone [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx).
4. Download PP-OCRv6 tiny ONNX detection and recognition models.
5. Run OCR on CPU as the reference path.
6. Run OCR on AMD GPU with `MIGraphXExecutionProvider`.
7. Compare CPU and GPU outputs for text, confidence scores, and bounding boxes.
8. Draw detected text boxes and labels on the image.
9. Demonstrate batch OCR, detection-only, and recognition-only usage.

## Troubleshooting

| Issue | Suggested fix |
| --- | --- |
| `MIGraphXExecutionProvider` is not listed | Confirm that the environment has ROCm and `onnxruntime-rocm` installed. |
| `libhipblas.so.2 not found` | `ln -sf /opt/rocm/lib/libhipblas.so.3 /opt/rocm/lib/libhipblas.so.2` |
| `librocm_smi64.so.7 not found` | `ln -sf /opt/rocm/lib/librocm_smi64.so.1 /opt/rocm/lib/librocm_smi64.so.7` |
| `libamdhip64.so.6 not found` | `ln -sf /opt/rocm/lib/libamdhip64.so.7 /opt/rocm/lib/libamdhip64.so.6` |
| MIGraphX warning messages | Some warnings may appear during provider initialization. Use the alignment check to verify correctness. |

## References

- [AIwork4me/ppocrv6_onnx](https://github.com/AIwork4me/ppocrv6_onnx)
- [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [ONNX Runtime ROCm Execution Provider](https://onnxruntime.ai/docs/execution-providers/ROCm-ExecutionProvider.html)
