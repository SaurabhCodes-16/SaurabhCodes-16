### Saurabh Tiwari

I work on computer vision, and a lot of that is fixing the libraries I use. I like the quiet bugs: a kernel that loses precision in float32, an argument that gets ignored, a test that stopped running years ago.

B.Tech IT at MIT Manipal, 2027. Previously an intern at Samsung PRISM.

<img src="assets/allmight.gif" width="280" alt="All Might, My Hero Academia">

#### Open source

**OpenCV**, DNN engine
- [`MelWeightMatrix`](https://github.com/opencv/opencv/pull/31360), the mel filter bank used by speech models such as Whisper
- [`Split` without an axis](https://github.com/opencv/opencv/pull/31754) now follows the ONNX default
- [Constant folding](https://github.com/opencv/opencv/pull/31832) skips layers that need block layout
- [Accuracy tests for Hu moments](https://github.com/opencv/opencv/pull/30465), restored

**Kornia**, Python and Rust
- [`guided_blur`](https://github.com/kornia/kornia/pull/7058) keeps its float32 precision on bright, smooth images
- u8 warps respect the interpolation mode, on the [CPU](https://github.com/kornia/kornia-rs/pull/1780) and on [CUDA](https://github.com/kornia/kornia-rs/pull/1892)

**timm**
- Pretrained [NesT](https://github.com/huggingface/pytorch-image-models/pull/2918) and [PiT](https://github.com/huggingface/pytorch-image-models/pull/2927) weights load at a new image size

#### Projects

- [photo-scanner](https://github.com/SaurabhCodes-16/photo-scanner): scans old printed photos in a phone browser, all on the device ([demo](https://saurabhcodes-16.github.io/photo-scanner/))
- [SteVe](https://github.com/SaurabhCodes-16/SteVe): answers questions about videos using scene graphs from YOLOv8 and ByteTrack
- [renaissance-ocr](https://github.com/SaurabhCodes-16/renaissance-ocr): OCR for 17th-century Spanish print

Mostly Python, C++ and Rust, with PyTorch, OpenCV, ONNX and CUDA.

[site](https://saurabht.netlify.app/) · [linkedin](https://linkedin.com/in/saurabh-tiwari-902ba327b) · [email](mailto:spssgzp4@gmail.com)
