<!-- Personalized GitHub profile for AbdUllahAbdelhadyz -->
<div align="center">

<img src="assets/banner.png" width="100%" alt="Abdullah Abdelhady — Computer Vision & AI Engineer. From Pixels to Intelligence." />

# Hi, I'm Abdullah Abdelhady 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdullah%20Abdelhady-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdullahabdelhady/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--5216--7633-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0001-5216-7633)

</div>

## About Me

I'm a Computer Vision & AI Engineer with hands-on experience building end-to-end AI solutions for medical imaging, microscopy, and real-world visual applications.

I work across the computer vision lifecycle: data preparation, model development, evaluation, inference optimization, and deployment. I'm particularly interested in efficient AI systems for resource-constrained hardware.

- 🔬 **Medical AI:** microscopy, cell detection, segmentation, morphology analysis, and multi-object tracking.
- ⚡ **Model optimization:** PyTorch, ONNX Runtime, TensorRT, and CUDA inference.
- 📄 **Document AI:** OCR, layout analysis, table recognition, and structured data extraction.
- 🌱 **Exploring:** Edge AI, robotics perception, and autonomous systems.

## Featured Projects

### [YOLO Inference Optimization](https://github.com/AbdUllahAbdelhadyz/Yolo-Inference-Optimization)

A reproducible YOLOv8n deployment and benchmarking pipeline from PyTorch to ONNX and native TensorRT, focused on efficient inference on a 4 GB GPU.

| Metric | PyTorch FP32 | TensorRT FP32 |
| :--- | ---: | ---: |
| GPU-resident forward latency | 22.01 ms | **11.85 ms** |
| Core end-to-end latency | 27.72 ms | **17.31 ms** |
| Core throughput | 36.07 FPS | **57.76 FPS** |
| Peak process RAM | 601.48 MiB | **296.47 MiB** |

**60.1% higher core throughput** with negligible mAP degradation across 5,000 COCO val2017 images.

<sub>Benchmark: NVIDIA Quadro P1000 (4 GB), YOLOv8n, FP32, batch size 1, 640 × 640. Core timing excludes JPEG decoding, visualization, and file writing.</sub>

### [Document AI Toolkit](https://github.com/AbdUllahAbdelhadyz/Document-Ai-Toolkit)

A modular document understanding pipeline combining OCR, layout detection, table recognition, figure extraction, and schema-validated JSON/JSONL exports.

- **300/300** historical scanned pages processed after recovery.
- **3.49×** single-scan CPU speedup (100.07 s → 28.63 s).
- **100%** JSON schema validity and **82** passing automated tests.
- Checkpoint-based recovery, failure isolation, and interactive Gradio review interface.

<sub>Single-scan benchmark on Intel Core i7-8850H; completion and schema validity do not represent OCR accuracy. Extracted content requires human review.</sub>

## Technical Skills

### Languages & Computer Vision

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![SAM / MedSAM](https://img.shields.io/badge/SAM%20%2F%20MedSAM-1D798A?style=flat-square)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square)

### Inference & Deployment

![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-4C566A?style=flat-square)
![TensorRT](https://img.shields.io/badge/TensorRT-507D0D?style=flat-square&logo=nvidia&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-507D0D?style=flat-square&logo=nvidia&logoColor=white)

### Engineering & Development

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A7EA3?style=flat-square&logo=pytest&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)

## Areas of Expertise

| Computer Vision | Applied AI & Engineering |
| :--- | :--- |
| Object detection | Model benchmarking & profiling |
| Instance segmentation | GPU inference optimization |
| Multi-object tracking | Data preparation & annotation workflows |
| Image classification | OCR & structured document extraction |
| Medical image analysis | Reproducible AI pipelines |

## Let's Connect

I'm interested in collaboration and opportunities in **Computer Vision, Medical AI, Edge AI, and applied AI engineering**.

- [LinkedIn](https://www.linkedin.com/in/abdullahabdelhady/)
- [GitHub repositories](https://github.com/AbdUllahAbdelhadyz?tab=repositories)
- [ORCID](https://orcid.org/0009-0001-5216-7633)

<!-- Optional: add a GitHub statistics widget here later if you prefer one.
     External statistics services may be temporarily unavailable or rate-limited. -->
