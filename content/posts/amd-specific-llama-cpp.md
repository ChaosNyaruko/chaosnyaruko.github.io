---
date: '2026-12-12T21:27:33+08:00'
draft: false
title: 'Amd Specific Llama Cpp'
tags:
  - hacker_news
  - repost
  - llama-cpp
  - AMD
---

# https://telegra.ph/0XpTbFx6zZ930dGXB-iJzA-11-26

# AI summary

针对 AMD 显卡的 Llama.cpp 专属优化补丁
Hacker News 摘要November 27, 2026

原标题：AMD Specific Patches for Llama.cpp

这篇文章介绍了适用于 AMD 显卡的特定优化分支项目 llama-cpp-rdna-boosts，并分享了作者的使用体验与性能测试对比。
背景与行业现状

作者指出，截至2026年11月，专门针对特定硬件的大语言模型推理引擎大量涌现。常见的通用推理引擎如 llama.cpp、SGLang 和 vLLM 注重广泛的兼容性，并未针对特定硬件进行极致优化，部分开发者也认为这些老牌引擎的更新迭代节奏开始变慢。

因此，市场上出现了一些新兴的定制分支项目，例如 Strata、Basalt 和 RustingStrata。这类项目通常具备以下特点：

   •  专门聚焦于特定的模型或特定的硬件设备。

   •  大量依靠顶尖大语言模型辅助编写代码。

   •  极度追求更高的 Token 生成速度。

以 Strata 为例，它能够在仅有 16GB 显存和 16GB 内存的设备上，以极快的速度运行 180B 参数的高量化版本 Qwen 3.8 Flash Next 模型。然而作者指出，这类项目在过度追求速度的过程中出现了一个令人担忧的趋势：优化手段逐渐偏离了纯粹的硬件底层调整，转而改变模型本身的思考机制。例如，Strata 会强制优先调用已经加载在显存中的专家模型，即使系统内存或硬盘中存储的专家模型原本才是更优的选择。这种做法虽然加快了推理速度，但可能会损害模型的输出质量。

作者还提到，曾出现过一个名为 vllm-radiance 的项目（针对 AMD 显卡打补丁的 vLLM 分支）。但由于构建步骤过于繁琐，且 vLLM 的架构对于个人开发者和单机环境来说过于冗杂，作者最终放弃并换回了原版 llama.cpp。
llama-cpp-rdna-boosts 的优势

相较于上述引擎，作者更推崇 llama-cpp-rdna-boosts。该项目通过在 llama.cpp 的固定版本提交上应用一套精简的补丁集来实现优化，并且持续跟随官方新版本重新应用这些变更。

作者认可该项目的核心原因包括：

   1. 基础稳定：继承了 llama.cpp 严谨、成熟的软件开发体系与代码审查标准。

   2. 易于维护：改动较小、补丁精简，系统运转组件少，降低了维护成本。

   3. 流程透明：尽管文档带有明显的 AI 辅助编写痕迹，但仍较为清楚地说明了所做的修改。
部署与配置方法

如果本地系统已安装 ROCm 运行库，可以直接自行编译镜像。作者选择使用项目维护者发布的现成容器镜像，通过 Podman 启动沙盒环境中的推理服务。

作者拉取的镜像为：ghcr.io/stew675/llama-cpp-rdna-boosts:server-rocm-10.1

运行容器的核心命令参数包括：

   •  开启网络共享：--network=host

   •  挂载显卡相关设备与权限：--device /dev/kfd、--device /dev/dri、--group-add video

   •  挂载本地模型存储路径：-v "$HOME/models:/models"

   •  最终传入镜像名称 ghcr.io/stew675/llama-cpp-rdna-boosts:server-rocm-10.1 并附加相关的启动脚本参数。后续升级只需重新拉取新镜像即可。
实测性能对比

测试环境为笔记本电脑外接显卡拓展坞（eGPU），显卡为 AMD R9700。测试所运行的模型为启用了 MTP（多 Token 预测）的 ukisai/Swift-1.5-Qwen3.8-27B-GGUF (Q6_K_L)。

优化补丁带来的性能提升非常明显：

   •  预填充速度（Prefill）：从原先的约 700 标记/秒提升至约 1300 标记/秒。

   •  Token 生成速度：从原先的约 35 标记/秒提升至约 55 标记/秒。

作者总结表示，不同硬件配置的实际提速效果可能有所差异，但相比那些黑盒且会牺牲模型逻辑的极端优化项目，llama-cpp-rdna-boosts 确实在保持系统稳定的同时，扎实地榨取了 AMD 显卡的硬件性能。

原文：https://devnull.land/amd-specific-llama-cpp

评论：https://news.ycombinator.com/item?id=50657265
Report content on this page

