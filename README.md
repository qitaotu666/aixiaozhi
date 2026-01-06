# aixiaozhi
基于 VocaLink 引擎的高性能小智（XiaoZhi）协议后端实现。支持全语音角色定制、流式 ASR/TTS，具备极低延迟与超轻量资源占用。 

High-performance backend for XiaoZhi protocol powered by VocaLink Engine. Features voice-driven role switching, streaming ASR/TTS, ultra-low latency, and minimal resource footprint.

# VocaLink XiaoZhi Server | VocaLink 小智服务器

VocaLink XiaoZhi Server is a high-performance backend implementation for the "XiaoZhi" protocol, built from the ground up with Rust.
VocaLink 小智服务器 是专为“小智（XiaoZhi）”开源协议深度定制的高性能后端实现，采用 Rust 语言全自研开发。

## 🚀 Live Demo | 在线测试

Experience the speed of VocaLink directly in your browser:
您可以直接在浏览器中体验 VocaLink 的响应速度：

🔗 [Online Test Page / 在线测试地址](https://www.ok985.cn/test/test_page.html)


## 🌟 Core Features | 核心特性

### ⚡ Extreme Performance | 极致性能

* VocaLink Driven: Leverages memory safety and zero-cost abstractions to maintain low CPU and RAM usage even under high concurrency.
* 基于 VocaLink 驱动：利用内存安全和零成本抽象特性，在高并发场景下依然保持极低的资源占用。


* Ultra-Low Latency: Optimized asynchronous I/O model significantly reduces the "User Speak to Robot Respond" wait time.
* 超低延迟：深度优化的异步 IO 模型，显著缩短交互响应时间。


* Low Requirements: Runs smoothly on entry-level cloud servers, saving expensive computing costs.
* 对服务器要求低：入门级云服务器即可流畅运行，告别高昂成本。



### 🎭 Voice-Only Role Customization | 全语音角色定制

* Seamless Switch: No web UI needed. Simply tell XiaoZhi "Switch to Lin Daiyu" or "Become a Tsundere Programmer."
* 语音随心换：无需后台操作，直接通过语音指令瞬间完成性格与音色切换。


* Infinite Library: Supports unlimited customized roles with independent System Prompts and voice parameters.
* 海量角色库：支持定制无限量角色，每个角色拥有独立的提示词与交互偏好。


* Immersive Experience: Deeply restores unique personalities from tone to response style.
* 沉浸式体验：从语调到风格，深度还原每一个定制角色的独有个性。



### 🛠️ Protocol & Reliability | 深度协议支持

* Native XiaoZhi Support: Fully compatible with XiaoZhi WebSocket protocol, supporting streaming ASR and TTS.
* 原生协议支持：深度优化 WebSocket 交互协议，支持流式识别与输出。


* Independent Intellectual Property: Fully self-developed core logic, enabling fast adaptation to new protocol features.
* 自主知识产权：全自研核心逻辑，非二次封包，快速适配新特性。



## 🌟 Core Features | 核心特性

### 🦀 Powered by Rust | Rust 驱动的卓越性能

* Memory Safety & Efficiency: Leveraging Rust's ownership model to ensure zero memory leaks and minimal RAM footprint.
* 内存安全与高效：利用 Rust 的所有权机制，确保零内存泄漏，在高并发下依然保持极低的内存占用。


* Fearless Concurrency: High-speed asynchronous processing powered by `Tokio`, handling thousands of voice streams simultaneously without breaking a sweat.
* 无畏并发：基于 `Tokio` 的高性能异步架构，轻松应对成千上万个语音流并发，系统稳如磐石。



### ⚡ Extreme Low Latency | 极致低延迟

* Optimized Pipeline: Rust's zero-cost abstractions allow us to process audio packets at near-hardware speeds.
* 优化流水线：利用 Rust 的零成本抽象，以接近硬件的速度处理语音数据包。


* Fast Response: Significantly reduces the wait time from "Speech to Response."
* 秒速响应：显著缩短从“用户说话”到“机器人回应”的感知延迟。

## 🛠️ Technology Stack | 技术底座

* Language: Rust (Edition 2021)
* Async Runtime: Tokio
* AI Engine: VocaLink Voice Engine
* Protocol: WebSocket + JSON (XiaoZhi Standard)
* LLM Support: DeepSeek, GPT-4, Qwen, etc.


## 💼 Why Choose VocaLink? | 为什么选择 VocaLink？

Compared to traditional implementations, our Rust-based server offers:
相比传统的服务器实现，我们的 Rust 语音服务器 具有以下优势：

1. Lower Costs (低成本): Same performance on a 1-core cloud server that would normally require a 4-core machine. (同样的性能，入门级云服务器即可胜任)。
2. Higher Stability (高稳定): Zero runtime crashes thanks to Rust's strict compile-time checks. (得益于 Rust 严格的编译检查，杜绝运行时的莫名崩溃)。
3. Voice-Driven (全语音控制): Everything is customizable via voice commands. (一切配置，开口即得)。


## 💻 在线测试地址 https://www.ok985.cn/test/test_page.html


## 💻 Installation | 安装指南

### Connecting XiaoZhi Terminal (ESP-IDF)

To connect your XiaoZhi terminal to the VocaLink server, follow these steps:

1. Enter Menuconfig:
`idf.py menuconfig`
2. Modify OTA URL:
* Navigate to `Xiaozhi Assistant` -> `Default OTA URL`.
* Change the address to: `https://www.ok985.cn/api/aixiaozhi/ota`

3. Save & Exit:
* Press `S` to save and `Esc` to exit.


4. Flash:
`idf.py clean`
`idf.py build flash monitor`

## 💼 Contact Us | 联系我们

📧 Email: qitao@ok985.cn

🌐 Website: [www.ok985.cn](https://www.ok985.cn)

📱 WeChat:qitaotu
