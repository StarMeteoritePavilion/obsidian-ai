---
title: 图像重建：DLSS 与 FSR 的时序超分辨率
source: https://www.bilibili.com/video/BV1U33Z6gENo
author: 隔壁的程序员老王
published: 2026-08-06
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - 视觉与多模态
  - AI
  - 模型原理
  - 图像重建
  - DLSS
  - FSR
  - 资料摘要
---

# 图像重建：DLSS 与 FSR 的时序超分辨率

原始资料　[[raw/sources/模型原理/视觉与多模态/DLSS FSR 到底做了什么|DLSS FSR 到底做了什么]]

## 核心结论

4K UHD 的像素数是 1080p 的四倍。先以较低分辨率渲染，再重建目标画面，只有在重建和辅助数据的额外开销小于节省的渲染开销时，才有性能收益。单帧方法要推断缺失的细节，时序方法还可以利用前几帧在不同位置采集到的信息。

## 从单帧预测到时序重建

[[raw/sources/模型原理/视觉与多模态/DLSS FSR 到底做了什么#DLSS 1.0：从单帧低分辨率猜测高清细节|DLSS 1.0]] 用低、高分辨率图像对训练 CNN，每款游戏需要单独训练并覆盖多种场景。RTX 20 系列的 CUDA Core 承担基础渲染，Tensor Core 执行模型矩阵运算。这里的 Upscaling 从低分辨率重建高分辨率，传统 Super Sampling 则先高分辨率渲染再降采样。

[[raw/sources/模型原理/视觉与多模态/DLSS FSR 到底做了什么#亚像素抖动从连续帧积累细节|亚像素抖动]]让连续帧在一个像素内的不同位置采样，多帧合起来可以保留更多细节。物体移动时，按屏幕固定位置叠加会产生重影，[[raw/sources/模型原理/视觉与多模态/DLSS FSR 到底做了什么#运动矢量把移动物体跨帧对齐|运动矢量]]用于追踪同一内容在不同帧中的位置。

[DLSS 2.0 的网络输入说明](https://www.nvidia.com/en-us/geforce/news/nvidia-dlss-2-0-a-big-leap-in-ai-rendering/)列出当前低分辨率图像与运动矢量，用于和此前的高分辨率输出对齐。[FSR 2.2.1 的输入表](https://github.com/GPUOpen-Effects/FidelityFX-FSR2#input-resources)还要求深度缓冲，曝光纹理、Reactive Mask 和透明与合成遮罩为可选输入。

## 超分辨率与帧生成的版本演进

| 年份 | DLSS | FSR |
| --- | --- | --- |
| 2019 | 1.0 使用单帧 CNN | — |
| 2020 | 2.0 利用抖动采样、历史帧与运动信息 | — |
| 2021 | — | 1.0 使用固定算法 |
| 2022 | 3.0 加入帧生成 | 2.0 引入多帧积累、亚像素抖动与运动矢量 |
| 2023 | — | 3.0 加入帧生成 |
| 2025 | 4 为超分辨率、光线重建与 DLAA 提供可选的[[wiki/sources/多模态模型：ViT 图像分块与编码\|视觉 Transformer]] | 4 采用 AI 模型，发布配置面向 RDNA 4 |

比较[[raw/sources/模型原理/视觉与多模态/DLSS FSR 到底做了什么#DLSS 与 FSR 的后续路线|各版本]]的画质、帧率与延迟，需要统一硬件、游戏场景和输出设置。[[wiki/sources/AI 编程实践：游戏移植、重编译与验证边界#核心结论|跨平台 Shader 翻译]]负责程序兼容与着色器编译，仅凭移植项目支持 4K 无法判断它采用了哪种重建技术。
