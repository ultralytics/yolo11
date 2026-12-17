<div align="center">
  <p>
    <a href="https://www.ultralytics.com/yolo/yolo27?utm_source=github&utm_medium=social&utm_campaign=yolo27-launch-2026&utm_content=banner" target="_blank">
      <img width="100%" src="https://raw.githubusercontent.com/ultralytics/assets/main/yolov8/banner-yolov8.png" alt="Ultralytics YOLO banner"></a>
  </p>

[中文](README.zh-CN.md) | [한국어](https://docs.ultralytics.com/ko) | [日本語](https://docs.ultralytics.com/ja) | [Русский](https://docs.ultralytics.com/ru) | [Deutsch](https://docs.ultralytics.com/de) | [Français](https://docs.ultralytics.com/fr) | [Español](https://docs.ultralytics.com/es) | [Português](https://docs.ultralytics.com/pt) | [Türkçe](https://docs.ultralytics.com/tr) | [Tiếng Việt](https://docs.ultralytics.com/vi) | [العربية](https://docs.ultralytics.com/ar) <br>

<div>
    <a href="https://github.com/ultralytics/ultralytics/actions/workflows/ci.yml"><img src="https://github.com/ultralytics/ultralytics/actions/workflows/ci.yml/badge.svg" alt="Ultralytics CI"></a>
    <a href="https://clickpy.clickhouse.com/dashboard/ultralytics"><img src="https://static.pepy.tech/badge/ultralytics" alt="Ultralytics Downloads"></a>
    <a href="https://discord.com/invite/ultralytics"><img alt="Ultralytics Discord" src="https://img.shields.io/discord/1089800235347353640?logo=discord&logoColor=white&label=Discord&color=blue"></a>
    <a href="https://community.ultralytics.com"><img alt="Ultralytics Forums" src="https://img.shields.io/discourse/users?server=https%3A%2F%2Fcommunity.ultralytics.com&logo=discourse&label=Forums&color=blue"></a>
    <a href="https://www.reddit.com/r/ultralytics/"><img alt="Ultralytics Reddit" src="https://img.shields.io/reddit/subreddit-subscribers/ultralytics?style=flat&logo=reddit&logoColor=white&label=Reddit&color=blue"></a>
    <br>
    <a href="https://console.paperspace.com/github/ultralytics/ultralytics"><img src="https://assets.paperspace.io/img/gradient-badge.svg" alt="Run Ultralytics on Gradient"></a>
    <a href="https://colab.research.google.com/github/ultralytics/ultralytics/blob/main/examples/tutorial.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open Ultralytics In Colab"></a>
    <a href="https://mybinder.org/v2/gh/ultralytics/ultralytics/HEAD?labpath=examples%2Ftutorial.ipynb"><img src="https://mybinder.org/badge_logo.svg" alt="Open Ultralytics In Binder"></a>
</div>
</div>
<br>

[Ultralytics](https://www.ultralytics.com) [YOLO11](https://docs.ultralytics.com/models/yolo11) is available
through the official [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) package. It supports object
detection, instance segmentation, image classification, pose estimation, oriented object detection, and tracking in a
fast, accurate, and easy-to-use Python and CLI workflow.

This repository is a lightweight discovery page for YOLO11. The canonical implementation, package releases, model
downloads, issues, and pull requests are maintained in [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics).

<a href="https://platform.ultralytics.com/ultralytics/yolo11" target="_blank">
  <img width="100%" src="https://raw.githubusercontent.com/ultralytics/assets/7e06a3828d40a70b0e377f160bd2644d724bd0da/yolo11/performance-comparison.png" alt="YOLO11 COCO mAP versus GPU latency on NVIDIA RTX PRO 6000">
</a>

<div align="center">
  <a href="https://github.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-github.png" width="2%" alt="Ultralytics GitHub"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://www.linkedin.com/company/ultralytics/"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-linkedin.png" width="2%" alt="Ultralytics LinkedIn"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://twitter.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-twitter.png" width="2%" alt="Ultralytics Twitter"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://www.youtube.com/ultralytics?sub_confirmation=1"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-youtube.png" width="2%" alt="Ultralytics YouTube"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://www.tiktok.com/@ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-tiktok.png" width="2%" alt="Ultralytics TikTok"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://ultralytics.com/bilibili"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-bilibili.png" width="2%" alt="Ultralytics BiliBili"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="2%" alt="space">
  <a href="https://discord.com/invite/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-discord.png" width="2%" alt="Ultralytics Discord"></a>
</div>

## 📄 Documentation

See below for quickstart installation and YOLO11 usage examples. For comprehensive guidance on training, validation,
prediction, and deployment, refer to the full [Ultralytics Docs](https://docs.ultralytics.com).

<details open>
<summary>Install</summary>

Install the `ultralytics` package in a [Python>=3.8](https://www.python.org/) environment with
[PyTorch](https://pytorch.org/get-started/locally/).

[![PyPI - Version](https://img.shields.io/pypi/v/ultralytics?logo=pypi&logoColor=white)](https://pypi.org/project/ultralytics/)
[![Ultralytics Downloads](https://static.pepy.tech/badge/ultralytics)](https://clickpy.clickhouse.com/dashboard/ultralytics)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/ultralytics?logo=python&logoColor=gold)](https://pypi.org/project/ultralytics/)

```bash
pip install ultralytics
```

</details>

<details open>
<summary>Usage</summary>

### CLI

```bash
yolo predict model=yolo11n.pt source="https://ultralytics.com/images/bus.jpg"
```

### Python

```python
from ultralytics import YOLO

# Load a pretrained YOLO11n model
model = YOLO("yolo11n.pt")

# Run inference on the sample image
results = model("https://ultralytics.com/images/bus.jpg")

# Display the annotated results
results[0].show()
```

</details>

## ✨ Models

YOLO11 models are available for detection, segmentation, classification, pose estimation, and oriented object detection.
All model weights download automatically from the latest Ultralytics assets release on first use.

<a href="https://docs.ultralytics.com/tasks" target="_blank">
    <img width="100%" src="https://cdn.ul.run/i/c99d914c3958d0755b5a3d7204b6f24a.avif" alt="Ultralytics YOLO supported tasks">
</a>

| Model                                                              | Example Weights                                                                                                                                                                                                                                                                                                                                                                                                                               | Task                                                                | Train | Val | Predict | Export |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ----- | --- | ------- | ------ |
| [YOLO11](https://platform.ultralytics.com/ultralytics/yolo11)      | [`yolo11n.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11n) [`yolo11s.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11s) [`yolo11m.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11m) [`yolo11l.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11l) [`yolo11x.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11x)                                                   | [Detection](https://docs.ultralytics.com/tasks/detect)              | ✅    | ✅  | ✅      | ✅     |
| [YOLO11-seg](https://platform.ultralytics.com/ultralytics/yolo11)  | [`yolo11n-seg.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11n-seg) [`yolo11s-seg.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11s-seg) [`yolo11m-seg.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11m-seg) [`yolo11l-seg.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11l-seg) [`yolo11x-seg.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11x-seg)           | [Instance Segmentation](https://docs.ultralytics.com/tasks/segment) | ✅    | ✅  | ✅      | ✅     |
| [YOLO11-cls](https://platform.ultralytics.com/ultralytics/yolo11)  | [`yolo11n-cls.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11n-cls) [`yolo11s-cls.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11s-cls) [`yolo11m-cls.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11m-cls) [`yolo11l-cls.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11l-cls) [`yolo11x-cls.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11x-cls)           | [Classification](https://docs.ultralytics.com/tasks/classify)       | ✅    | ✅  | ✅      | ✅     |
| [YOLO11-pose](https://platform.ultralytics.com/ultralytics/yolo11) | [`yolo11n-pose.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11n-pose) [`yolo11s-pose.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11s-pose) [`yolo11m-pose.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11m-pose) [`yolo11l-pose.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11l-pose) [`yolo11x-pose.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11x-pose) | [Pose Estimation](https://docs.ultralytics.com/tasks/pose)          | ✅    | ✅  | ✅      | ✅     |
| [YOLO11-obb](https://platform.ultralytics.com/ultralytics/yolo11)  | [`yolo11n-obb.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11n-obb) [`yolo11s-obb.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11s-obb) [`yolo11m-obb.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11m-obb) [`yolo11l-obb.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11l-obb) [`yolo11x-obb.pt`](https://platform.ultralytics.com/ultralytics/yolo11/yolo11x-obb)           | [Oriented Detection](https://docs.ultralytics.com/tasks/obb)        | ✅    | ✅  | ✅      | ✅     |

## 🧩 Integrations

Ultralytics integrations extend dataset labeling, training, visualization, deployment, and model management workflows.
Explore [Ultralytics Platform](https://platform.ultralytics.com) and the
[Ultralytics Integrations docs](https://docs.ultralytics.com/integrations) to connect YOLO11 with your AI stack,
including popular export formats like [TensorRT](https://docs.ultralytics.com/integrations/tensorrt),
[ONNX](https://docs.ultralytics.com/integrations/onnx),
[CoreML](https://docs.ultralytics.com/integrations/coreml), and
[TFLite](https://docs.ultralytics.com/integrations/tflite).

<a href="https://platform.ultralytics.com" target="_blank">
    <img width="100%" src="https://github.com/ultralytics/assets/raw/main/yolov8/banner-integrations.png" alt="Ultralytics active learning integrations">
</a>

## 🤝 Contribute

We thrive on community collaboration! Ultralytics YOLO would not be the SOTA framework it is without contributions from
developers like you. Please see our [Contributing Guide](https://docs.ultralytics.com/help/contributing) to get started.
For source changes, documentation improvements, bug reports, and feature requests, use the canonical
[ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) repository.

[![Ultralytics open-source contributors](https://raw.githubusercontent.com/ultralytics/assets/main/im/image-contributors.png)](https://github.com/ultralytics/ultralytics/graphs/contributors)

## 📜 License

Ultralytics offers two licensing options to suit different needs:

- **AGPL-3.0 License**: This [OSI-approved](https://opensource.org/license/agpl-3.0) open-source license is perfect for students, researchers, and enthusiasts. It encourages open collaboration and knowledge sharing. See the [LICENSE](LICENSE) file for full details.
- **Ultralytics Enterprise License**: For development and production use, this license enables seamless integration of Ultralytics software and AI models into business products and services, including internal tools, automated workflows, and production deployments, bypassing the open-source requirements of AGPL-3.0. To get started, please contact us via [Ultralytics Licensing](https://www.ultralytics.com/license).

## 📞 Contact

For YOLO11 usage guidance, start with the [YOLO11 documentation](https://docs.ultralytics.com/models/yolo11). Install
or upgrade the [Ultralytics Python package](https://pypi.org/project/ultralytics/) with `pip`, and review the
[canonical source code](https://github.com/ultralytics/ultralytics) for implementation details.

> [!IMPORTANT]
> Please submit bug reports and feature requests in the
> [ultralytics/ultralytics issue tracker](https://github.com/ultralytics/ultralytics/issues/new/choose), where
> maintainers triage them alongside the source code.

For questions, discussions, and community support, join our active communities on
[Discord](https://discord.com/invite/ultralytics), [Reddit](https://www.reddit.com/r/ultralytics/), and the
[Ultralytics Community Forums](https://community.ultralytics.com).

<br>
<div align="center">
  <a href="https://github.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-github.png" width="3%" alt="Ultralytics GitHub"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://www.linkedin.com/company/ultralytics/"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-linkedin.png" width="3%" alt="Ultralytics LinkedIn"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://twitter.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-twitter.png" width="3%" alt="Ultralytics Twitter"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://www.youtube.com/ultralytics?sub_confirmation=1"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-youtube.png" width="3%" alt="Ultralytics YouTube"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://www.tiktok.com/@ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-tiktok.png" width="3%" alt="Ultralytics TikTok"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://ultralytics.com/bilibili"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-bilibili.png" width="3%" alt="Ultralytics BiliBili"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://discord.com/invite/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-discord.png" width="3%" alt="Ultralytics Discord"></a>
</div>
