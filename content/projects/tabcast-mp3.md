---
title: "TabCast MP3"
date: 2026-12-03T19:45:00+08:00
draft: false
status: "已上线"
tags: ["Chrome 扩展", "Web Audio", "开源项目"]
description: "在网页播放音视频时点击扩展图标，即可将当前标签页音频实时编码并导出为 MP3 的 Chrome Manifest V3 扩展程序。"
github: "https://github.com/illtree/tabcast-mp3"
---

<div class="project-showcase-box">
  <div class="project-showcase-logo">

![TabCast MP3 扩展图标](/images/tabcast-mp3-logo.png)

  </div>
  <div class="project-showcase-info">
    <h3>项目状态与下载使用</h3>
    <ul>
      <li><strong>运行状态</strong>：已开源，支持 Chrome / Edge 本地加载即用</li>
      <li><strong>下载压缩包</strong>：<a href="https://github.com/illtree/tabcast-mp3/archive/refs/heads/main.zip" target="_blank" rel="noopener">下载源码压缩包 (.zip)</a></li>
      <li><strong>开源地址</strong>：<a href="https://github.com/illtree/tabcast-mp3" target="_blank" rel="noopener">GitHub - illtree/tabcast-mp3</a></li>
    </ul>
  </div>
</div>

# 在播放网页音视频的同时，一键录制为 MP3

很多时候在浏览器里听播客、看教学视频或在线音乐，只想随手把当前标签页正在播放的声音保存为一段干净的 MP3 音频，而不想折腾系统虚拟声卡或桌面录屏软件。

**TabCast MP3** 是一个纯本地运行的 Chrome Manifest V3 扩展程序：打开任意音视频网页开始播放，点击工具栏扩展图标即可开始录制，再次点击自动编码并下载 `.mp3` 文件。

## 核心特点

- **一键开关，不打断原声**：基于 `chrome.tabCapture` 捕获当前标签页音频流，同时通过 `AudioContext` 直连扬声器，录制期间网页声音正常外放、互不干扰。
- **纯浏览器端实时 MP3 编码**：在 Offscreen Document 中通过 `AudioWorklet` 采集立体声 PCM 样本，并由本地 `lamejs` 实时编码为 MP3（支持 `128 / 192 / 320 kbps`），无需任何后端服务器。
- **自动跳过开头静音**：先点录音再按播放也不必担心开头出现空白，检测到有效音频信号后再正式写入 MP3 帧。
- **附带可视化构建工作台**：仓库内除开箱即用的 `extension/` 扩展目录外，还附带 React + Vite 编写的扩展生成器与在线编码测试台，可按需切换「一键开关」或「控制面板」模式并重新打包。

---

## 下载与安装使用指南

无需搭建开发环境，也不用上架 Chrome 商店，按以下 4 步即可在本地长期使用：

1. **下载并解压**：点击上方 [下载源码压缩包 (.zip)](https://github.com/illtree/tabcast-mp3/archive/refs/heads/main.zip) 并解压到本地文件夹（或直接 `git clone https://github.com/illtree/tabcast-mp3.git`）。
2. **打开扩展管理页**：在 Chrome（或 Edge）地址栏输入 `chrome://extensions/` 并回车，打开右上角的 **开发者模式** 开关。
3. **加载扩展文件夹**：点击左上角 **加载已解压的扩展程序**，选择解压目录中的 **`extension`** 文件夹。
4. **固定图标并开始录音**：点击浏览器右上角拼图图标，将 **TabCast MP3 Recorder** 固定到工具栏。播放网页音视频时点击一次图标开始录制（角标会实时显示红色计时），再次点击即自动保存 `.mp3` 文件。
