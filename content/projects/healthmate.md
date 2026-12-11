---
title: "HealthMate"
date: 2026-12-11T18:45:00+08:00
draft: false
status: "已上线"
tags: ["Flutter", "Android", "隐私优先", "开源项目"]
description: "本地加密个人健康档案与双引擎 AI 病历整理助手，所有档案与检验报告通过 SQLCipher 加密保存在手机本地。"
github: "https://github.com/illtree/HealthMate"
---

<div class="project-showcase-box">
  <div class="project-showcase-info">
    <h3>项目状态与开源信息</h3>
    <ul>
      <li><strong>运行状态</strong>：已开源（v1.0.1），支持 Android（<code>minSdk &gt;= 26</code>，<code>arm64-v8a</code>）</li>
      <li><strong>开源协议</strong>：MIT License</li>
      <li><strong>开源地址</strong>：<a href="https://github.com/illtree/HealthMate" target="_blank" rel="noopener">GitHub - illtree/HealthMate</a></li>
    </ul>
  </div>
</div>

# 本地加密个人健康档案与双引擎 AI 病历整理助手

**HealthMate（健康助手）** 是一款**隐私优先（Local-First）**的个人健康记录与病历管理工具（基于 Flutter / Android 构建）。所有档案、检验报告、处方用药与病历照片均通过 **SQLCipher** 加密保存在手机本地，无任何后台追踪、无云端强制同步，也无需内置高体积离线 OCR 引擎。

## 核心特性

### 1. 本地加密存储与多档案管理
- **端侧加密与密钥隔离**：使用 `sqflite_sqlcipher` 对本地数据库进行 AES 加密，数据库密钥与 API Key 均存放于系统安全存储（`flutter_secure_storage`）。
- **家庭多档案切换**：支持多份独立健康档案一键切换，记录姓名、性别、出生日期、血型、过敏史、慢性病/诊断、正在用药、体内植入物与紧急联系人。
- **离线紧急医疗卡**：内置离线紧急医疗卡，关键时刻可免解锁快速展示核心医疗信息。

### 2. 双引擎 AI 整理与交叉核实（BYOK + 免费外部 AI）
- **内置 AI 直连模式（BYOK）**：支持自行配置 OpenAI、Google Gemini、Anthropic Claude、通义千问（Qwen）、DeepSeek 或任意兼容 OpenAI 接口的端点、模型与 API Key；支持多图直接识别、自动拆分报告、生成时间轴标题与同步档案建议，并支持 AI 综合问诊与多模型交叉核实。
- **免费外部 AI 协作模式**：无需 API Key，拍照后自动在后台完成方向修正、安全缩放与隐私脱敏（`PrivacyScrubber` 剔除姓名、电话、住址与医院推广页脚），通过独立任务栈分享给外部 AI；复制外部 AI 返回的 `【HEALTHMATE_IMPORT】...【/HEALTHMATE_IMPORT】` 结构化结果切回 App 即可一键导入时间轴并合并档案建议。
- **独立 `HMAI1:` 共享口令**：档案导出包（`.hmshare.json`）严格不包含任何 API Key；若需在多台设备间授权共享 API 额度，可通过设置页中的 `HMAI1:` 口令手动导入导出。

### 3. 中英双语与适老化可读性
- 支持跟随系统、简体中文与 English 界面及 AI 提示词切换。
- 提供标准 / 较大 / 超大字体档位与本地语音播报（TTS），兼顾长辈日常阅读与使用体验。

---

## 免责声明

HealthMate 仅用于个人健康记录整理、检索与信息辅助整理，**不构成任何医疗诊断、处方或临床治疗建议**。AI 解析结果可能存在误差，任何检查判读与用药调整请务必遵从执业医师指导。
