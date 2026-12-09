<h1 align="center">Hi, I'm Saurabh Tiwari</h1>
<h3 align="center">Computer Vision & ML | Video Understanding | OpenCV Contributor</h3>
<p align="center">B.Tech IT @ Manipal Institute of Technology (2027) · Ex-Samsung PRISM (Samsung R&D Institute India)</p>

---

### What I do
I build vision systems that understand what happens in images and video: detecting and tracking objects, reading old documents, and turning scenes into structured data that models can reason over. I also work on the libraries underneath, mostly OpenCV's DNN engine. I like taking ideas from papers and making them actually work, then measuring honestly whether they do.

<p align="center">
  <img src="https://github.com/SaurabhCodes-16/SaurabhCodes-16/raw/main/assets/gojo.gif" width="360" alt="Gojo Satoru, Six Eyes">
</p>
<p align="center"><em>"Throughout every frame and every pixel, I alone am the one who sees."</em></p>
<p align="center">— <strong>Six Eyes (me)</strong></p>

---

### Open source
| Project | Contribution | Status |
|---|---|---|
| **OpenCV** | [Add the ONNX `MelWeightMatrix` operator](https://github.com/opencv/opencv/pull/31360) to the DNN engine, the mel filter bank behind speech models such as Whisper. Matches the ONNX reference on 20,000 random configurations and ONNX Runtime bit for bit, with [test models](https://github.com/opencv/opencv_extra/pull/1498) in opencv_extra. | ✅ Merged into `5.x`, ships in OpenCV 5.2 |
| **OpenCV** | [Restore Hu-moment accuracy tests](https://github.com/opencv/opencv/pull/30465) lost in the C-API cleanup: polynomial reference checks plus translation, scale, rotation and reflection invariance, validated with mutation testing. | ✅ Merged into `5.x` |
| **OpenCV** | [Handle empty M/N/K dimensions in the DNN GEMM layer](https://github.com/opencv/opencv/pull/31305), with 56 parameterized tests. | In review |
| **Hugging Face timm** | Resize position embeddings so pretrained [NesT](https://github.com/huggingface/pytorch-image-models/pull/2918) and [PiT](https://github.com/huggingface/pytorch-image-models/pull/2927) weights load at a new image size. | ✅ 2 merged |
| **sbi** (NumFOCUS) | [Give 1-D pairplot histograms the requested number of bins](https://github.com/sbi-dev/sbi/pull/2330). | In review |
| **nlohmann/json** | [Canonical JSON serialization per RFC 8785](https://github.com/nlohmann/json/pull/5871); passes all official test vectors and led to a design discussion on companion headers. | Waiting on the design |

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
- Learning: vision foundation models (DINOv2, CLIP, SAM), video transformers, edge deployment (ONNX / TensorRT)
- Ask me about: OpenCV, image processing, object tracking, OCR, scene graphs, PyTorch, LoRA fine-tuning

---

### Tech Stack
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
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
