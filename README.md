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
- **Restoring lost test coverage**: [Hu-moment accuracy tests](https://github.com/opencv/opencv/pull/30465), with invariance checks, validated with mutation testing.

#### Kornia · differentiable computer vision in PyTorch and Rust
- **[`guided_blur` float32 precision](https://github.com/kornia/kornia/pull/7058)** ([issue](https://github.com/kornia/kornia/issues/7038)): `E[I²] − E[I]²` cancels out on smooth, bright images, with errors of up to **537 gray levels** on CUDA with TF32. I replaced it with pairwise merging of window moments (Chan, Golub and LeVeque), which keeps float32 on every device including MPS and brings the error below **0.003 levels**. Benchmarked on CPU, an RTX 4050 and a T4.
- **[u8 `warp_affine` / `warp_perspective` honour `interpolation`](https://github.com/kornia/kornia-rs/pull/1780)** in kornia-rs (Rust core and Python bindings), with an API change worked out with the maintainer.
- **Bug reports with reproducers**: the [CUDA u8 warp is bilinear-only](https://github.com/kornia/kornia-rs/issues/1795) (confirmed on a T4), [one nearest-index rule instead of three copies](https://github.com/kornia/kornia-rs/issues/1808) (equivalence checked on all 2³² float32 inputs), and [playground Rust snippets that don't compile](https://github.com/kornia/kornia.github.io/issues/18).

#### Hugging Face timm
- Resize position embeddings so pretrained **[NesT](https://github.com/huggingface/pytorch-image-models/pull/2918)** and **[PiT](https://github.com/huggingface/pytorch-image-models/pull/2927)** weights load at a new image size.

---

### Projects
- **[Photo Scanner](https://github.com/SaurabhCodes-16/photo-scanner)** · [live demo](https://saurabhcodes-16.github.io/photo-scanner/): scan old printed photos in a phone browser with OpenCV.js. Live edge detection, sub-2 px corner refinement that tells a white border from a shadow, perspective correction and enhancement, all on the device.
- **[SteVe](https://github.com/SaurabhCodes-16/SteVe): spatio-temporal scene graphs for video QA.** YOLOv8 + ByteTrack produce per-frame `(subject, predicate, object)` triplets, and an LLM reasons over them. LoRA fine-tuned Qwen2.5-1.5B on the STAR benchmark: **69.6% → 81.6%** accuracy, after finding and removing answer leakage from the ground-truth action labels.
- **[renaissance-ocr](https://github.com/SaurabhCodes-16/renaissance-ocr): OCR for 17th-century printed Spanish.** OpenCV page cleanup and line segmentation, a CRNN trained with CTC on synthetic degraded lines, and an LLM post-correction step that rejects replies that rewrite too much of a line.
- **[Document Q&A API](https://github.com/SaurabhCodes-16/Document-Retrieval):** RAG backend (FastAPI, BGE embeddings, Gemini) built for the HackRx hackathon.


### Let's Connect
<p align="center">
  <a href="mailto:spssgzp4@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/saurabh-tiwari-902ba327b"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://twitter.com/saurabh_dev"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" /></a>
</p>
