<h1 align="center">Hi, I'm Saurabh Tiwari</h1>
<h3 align="center">Computer Vision & ML · Open-source contributor to OpenCV, Kornia and timm</h3>
<p align="center">B.Tech IT @ Manipal Institute of Technology (2027) · Ex-Samsung PRISM (Samsung R&D Institute India)</p>

---

### What I do
I build vision systems that understand what happens in images and video: detecting and tracking objects, reading old documents, and turning scenes into structured data that models can reason over. I also work on the libraries underneath them: OpenCV's DNN engine, Kornia (PyTorch and Rust), timm and sbi.

The work I enjoy most is finding the bugs that are hard to see. Kernels that lose precision in float32, operators that quietly ignore an argument, tests that stopped running years ago. I reproduce the bug, check the fix against a trusted reference, measure what it costs on CPU and GPU, and add tests so it stays fixed.

<p align="center">
  <img src="https://github.com/SaurabhCodes-16/SaurabhCodes-16/raw/main/assets/allmight.gif" width="360" alt="All Might, My Hero Academia">
</p>
<p align="center"><em>"Go beyond! Plus Ultra!"</em></p>
<p align="center">— <strong>All Might</strong></p>

---

### Open source

#### OpenCV · DNN engine and core
- **[ONNX `MelWeightMatrix` operator](https://github.com/opencv/opencv/pull/31360)**: the mel filter bank behind speech models such as Whisper. It matches the ONNX reference on 20,000 random configurations and ONNX Runtime bit for bit. Test models are in [opencv_extra](https://github.com/opencv/opencv_extra/pull/1498).
- **[ONNX `Dropout` training mode](https://github.com/opencv/opencv/pull/31588)** ([issue](https://github.com/opencv/opencv/issues/31555)): `cv::RNG_MT19937` reproduces NumPy's random stream bit for bit, so OpenCV can be checked against the official ONNX training-dropout test data. It covers FP16, BF16 and FP8, and it stops the importer from merging seedless Dropout nodes that must draw different masks. Test model in [opencv_extra](https://github.com/opencv/opencv_extra/pull/1513).
- **[Empty M/N/K dimensions in the GEMM layer](https://github.com/opencv/opencv/pull/31305)**, with 56 parameterized tests.
- **Restoring lost test coverage**: [Hu-moment accuracy tests](https://github.com/opencv/opencv/pull/30465) (invariance checks, validated with mutation testing) and [all four `accumulate*` functions](https://github.com/opencv/opencv/pull/31284) on masked and non-continuous ROI inputs.

#### Kornia · differentiable computer vision in PyTorch and Rust
- **[`guided_blur` float32 precision](https://github.com/kornia/kornia/pull/7058)** ([issue](https://github.com/kornia/kornia/issues/7038)): `E[I²] − E[I]²` cancels out on smooth, bright images, with errors of up to **537 gray levels** on CUDA with TF32. I replaced it with pairwise merging of window moments (Chan, Golub and LeVeque), which keeps float32 on every device including MPS and brings the error below **0.003 levels**. Benchmarked on CPU, an RTX 4050 and a T4.
- **[u8 `warp_affine` / `warp_perspective` honour `interpolation`](https://github.com/kornia/kornia-rs/pull/1780)** in kornia-rs (Rust core and Python bindings), with an API change worked out with the maintainer.
- **Bug reports with reproducers**: the [CUDA u8 warp is bilinear-only](https://github.com/kornia/kornia-rs/issues/1795) (confirmed on a T4), [one nearest-index rule instead of three copies](https://github.com/kornia/kornia-rs/issues/1808) (equivalence checked on all 2³² float32 inputs), and [playground Rust snippets that don't compile](https://github.com/kornia/kornia.github.io/issues/18).

#### Hugging Face timm
- Resize position embeddings so pretrained **[NesT](https://github.com/huggingface/pytorch-image-models/pull/2918)** and **[PiT](https://github.com/huggingface/pytorch-image-models/pull/2927)** weights load at a new image size.
- **[`group_matcher` for MetaFormer, PiT and CSATv2](https://github.com/huggingface/pytorch-image-models/pull/2941)**, so layer-wise learning-rate decay works on these models.

#### sbi · simulation-based inference (NumFOCUS)
- **[1-D pairplot histograms get the requested number of bins](https://github.com/sbi-dev/sbi/pull/2330)**; reported a [`to_pyro_distribution` crash](https://github.com/sbi-dev/sbi/issues/2302) for a single observation.

#### More
- **Clad** (automatic differentiation for C++): [literal synthesis for complex, array and record types](https://github.com/vgvassilev/clad/pull/2333) and a [compiler crash in `#pragma clad`](https://github.com/vgvassilev/clad/pull/2334).
- **OSS-Fuzz**: a [fuzzer for pip's archive unpacking](https://github.com/google/oss-fuzz/pull/16797) that builds crafted zip and tar files and fails on any write or link outside the target directory.
- **nlohmann/json**: [canonical JSON serialization per RFC 8785](https://github.com/nlohmann/json/pull/5871); passes all official test vectors.
- Also: [llama.cpp](https://github.com/ggml-org/llama.cpp/pull/24173), [AgentField](https://github.com/Agent-Field/agentfield/pull/1294).

---

### Projects
- **[Photo Scanner](https://github.com/SaurabhCodes-16/photo-scanner)** · [live demo](https://saurabhcodes-16.github.io/photo-scanner/): scan old printed photos in a phone browser with OpenCV.js. Live edge detection, sub-2 px corner refinement that tells a white border from a shadow, perspective correction and enhancement, all on the device.
- **[SteVe](https://github.com/SaurabhCodes-16/SteVe): spatio-temporal scene graphs for video QA.** YOLOv8 + ByteTrack produce per-frame `(subject, predicate, object)` triplets, and an LLM reasons over them. LoRA fine-tuned Qwen2.5-1.5B on the STAR benchmark: **69.6% → 81.6%** accuracy, after finding and removing answer leakage from the ground-truth action labels.
- **[renaissance-ocr](https://github.com/SaurabhCodes-16/renaissance-ocr): OCR for 17th-century printed Spanish.** OpenCV page cleanup and line segmentation, a CRNN trained with CTC on synthetic degraded lines, and an LLM post-correction step that rejects replies that rewrite too much of a line.
- **[Document Q&A API](https://github.com/SaurabhCodes-16/Document-Retrieval):** RAG backend (FastAPI, BGE embeddings, Gemini) built for the HackRx hackathon.

### Experience
- **Samsung PRISM intern:** real-time 60 Hz telemetry pipelines in C++/Python with 3D coordinate transforms; cut pipeline latency by 40%. Received a Certificate of Excellence.

---

### Currently
- Adding ONNX operators to OpenCV's DNN engine and fixing the edge cases they expose
- Comparing kornia-rs image processing against OpenCV and fixing the differences
- Learning: vision foundation models (DINOv2, CLIP, SAM), video transformers, edge deployment (ONNX / TensorRT)
- Ask me about: OpenCV, Kornia, numerical precision in image kernels, object tracking, OCR, scene graphs, PyTorch, LoRA fine-tuning

---

### Tech Stack
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### Let's Connect
<p align="center">
  <a href="mailto:spssgzp4@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/saurabh-tiwari-902ba327b"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://twitter.com/saurabh_dev"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" /></a>
</p>
