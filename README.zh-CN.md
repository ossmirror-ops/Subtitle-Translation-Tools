<div align="center">

# Subtitle Translation Tools

<p>基于 FastAPI 与大模型的 SRT 字幕并发翻译、两阶段上下文润色与本地语音转写工具。</p>

<p>
<img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Framework-FastAPI-009688?style=flat-square" alt="FastAPI">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

</div>

---

## 项目简介

面向高质量影视与视频字幕的本地工作台，结合 OpenAI 兼容接口（默认适配 xAI Grok）并发翻译与全篇剧情档案两阶段润色，保持人物称呼、语气与前后文高度一致。

## 核心特性

| 模块 / 能力 | 说明 |
|---|---|
| **SRT 字幕工作台** | 支持浏览器内导入、在线逐行编辑、对照与导出标准 `.srt` 文件。 |
| **并发流式翻译** | 支持 OpenAI 兼容接口与 xAI Grok 高并发翻译，WebSocket 实时回填进度。 |
| **两阶段语境润色** | 先提取全篇角色与背景档案，再结合场景上下文二次润色口语表达。 |
| **断点续翻与转写** | 支持跳过已译条目继续任务，并集成无字幕视频的本地语音转写。 |

## 快速开始

```bash
git clone https://github.com/ossmirror-ops/Subtitle-Translation-Tools.git
cd Subtitle-Translation-Tools
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## 安全披露

如发现安全漏洞，请参阅 [SECURITY.md](SECURITY.md) 或发邮件至 `security@ossmirror.org`。

## 开源协议

本项目基于 [MIT 许可证](LICENSE) 发布。Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)。
