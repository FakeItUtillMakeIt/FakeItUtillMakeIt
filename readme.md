<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=220&section=header&text=Fake%20It%20Until%20You%20Make%20It&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=JinLi%20%7C%20C%2B%2B%20%7C%20Robotics%20Perception%20%7C%20Edge%20AI&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="header" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=667EEA&center=true&vCenter=true&width=650&lines=C%2B%2B+Perception+%26+Robotics+Engineer;LiDAR+%C2%B7+Fusion+%C2%B7+Edge+Deployment;LLM+Apps+%C2%B7+Voice+Agent+%C2%B7+MCP;Fake+it+until+you+make+it+%F0%9F%9A%80" alt="Typing SVG" />
</a>

</div>

## 👋 关于我

我是 **JinLi**（`FakeItUtillMakeIt`），一名坐标 **重庆** 的 C++ 开发者，专注于 **机器人感知** 与 **边缘端 AI 部署**，最近也在折腾 **LLM 应用**。

- 🔭 正在做：激光雷达感知流水线、模块化 AI 视频流处理框架
- 🌱 正在探索：语义占用网络、时空联合规划、LLM Agent 与语音交互
- 🛠️ 工程信条：把算法从论文一路搬到真实设备上（x86 GPU → RK3588 / Ascend / 地平线）
- 📝 博客：[fakeitutillmakeit.github.io](https://fakeitutillmakeit.github.io/)
- 💬 座右铭：*Fake it until you make it.* —— 先相信能做到，然后真的做到

## 🧰 技术栈

**语言**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**感知 & 部署**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![RKNN](https://img.shields.io/badge/RKNN-RK3588-FF6600?style=flat-square)
![PCL](https://img.shields.io/badge/PCL-点云处理-339933?style=flat-square)
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white)

**工程 & 工具**

![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🚀 代表项目

| 项目 | 简介 | 技术栈 |
| --- | --- | --- |
| [🎥 ai_stream_pipeline](https://github.com/FakeItUtillMakeIt/ai_stream_pipeline) | 模块化 AI 视频流框架：DAG 节点图 + HTTP API 动态构建管道，支持 x86 CUDA/TensorRT 与 RKNN/Ascend/地平线多后端，附可视化管道编辑器与 VLM 告警闸门 | `C++17` `CUDA` `TensorRT` `RKNN` |
| [📡 lidar_detection_pipeline](https://github.com/FakeItUtillMakeIt/lidar_detection_pipeline) | 激光雷达/视觉融合感知流水线：PointPillars 检测 + FlashOCC/SSC-RS 语义占用 + OC-SORT 跟踪 + 轨迹预测 + A* 时空规划，支持高斯自由视角回放 | `C++17` `TensorRT` `PCL` |
| [🚨 behavior_analysis](https://github.com/FakeItUtillMakeIt/behavior_analysis) | YOLO + VideoMAE 行为分析服务：入侵/安全帽/跌倒等 9 类场景检测 + 攀爬/打架识别，RTSP 实时告警（SSE）、多边形区域检测 | `Python` `PyTorch` `Flask` |
| [🎙️ chat_with_llm_local](https://github.com/FakeItUtillMakeIt/chat_with_llm_local) | LLM + MCP 本地语音助手：FunASR + ChatTTS 全离线、流式对话 + 随时打断、情绪匹配语气，接入企业微信 / Telegram | `Python` `FunASR` `ChatTTS` `MCP` |

## 📊 GitHub 统计

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=FakeItUtillMakeIt&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=FakeItUtillMakeIt&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&hide=Jupyter%20Notebook,HTML,CSS" height="165" alt="Top languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=FakeItUtillMakeIt&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FakeItUtillMakeIt/FakeItUtillMakeIt/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/FakeItUtillMakeIt/FakeItUtillMakeIt/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/FakeItUtillMakeIt/FakeItUtillMakeIt/output/github-snake.svg" />
  </picture>
</div>

---

<div align="center">

*You can do it! Cheer up!* 💪

[![Blog](https://img.shields.io/badge/Blog-fakeitutillmakeit.github.io-667eea?style=flat-square&logo=googlechrome&logoColor=white)](https://fakeitutillmakeit.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-FakeItUtillMakeIt-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/FakeItUtillMakeIt)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=120&section=footer" width="100%" alt="footer" />

</div>