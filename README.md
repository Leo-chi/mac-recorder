# 录音机 · Recorder

**把一场中文访谈，从第一句录音整理成可以回查的纪要。**

我们把录音机当作一个独立项目来做，围绕中文访谈和会议重新设计了整个工作区。原来分散的录音、导入和搜索都收进左侧栏，去掉了独立笔记页和重复的导入按钮。打开一条录音，眼前就是转写稿和总结。

## 主要功能

- **录音与导入**　新建录音、继续录音，或一次导入多个本地音频文件。
- **从钉钉选取听记**　授权后按条勾选音频、转写文字或两者。已导入的内容会标记出来，缺少的部分可以单独补齐。
- **校对转写稿**　按发言人阅读对话，批量替换发言人名称，结合时间定位原话。
- **一段录音，三种写法**　按讲述顺序整理，保留发言人和时间。按主题总结，合并散落在各处的讨论。选择「聊天收获」，用第一人称写个人复盘。三份结果分别保存。
- **整理与导出**　用搜索找回录音，处理完即可归档。取消归档时恢复原来的文件夹位置。默认导出 TXT 转写稿。

## 下载与使用

在 [Releases](https://github.com/Leo-chi/mac-recorder/releases) 下载适用于 Apple 芯片 Mac 的 ZIP，解压后将「录音机.app」移入「应用程序」。需要 macOS 15 或更高版本。本构建使用临时签名，未经 Apple 公证。

转写和总结需要可用的模型或服务。使用云端服务前，请确认录音内容适合交给所选服务处理。

## 项目来源

本项目基于 [Loofah](https://github.com/bart6114/loofah) 0.43.2 深度改造，独立维护中文界面、导入流程、总结模板和归档功能。感谢原作者及贡献者。原项目的 MIT 许可及版权声明随应用保留。

---

# Recorder

**Turn a Chinese-language interview into meeting notes you can trace back to the recording, starting with the very first word.**

We built Recorder as an independent project and redesigned the entire workspace around interviews and meetings in Chinese. Recording, import and search now share the left sidebar. We removed the separate notes page and duplicate import buttons. Open a recording to see the transcript and summary right away.

## Key features

- **Record and import** — Start a recording, resume one or import multiple local audio files at once.
- **Select recordings from DingTalk** — Once you authorize access, choose audio, transcript or both for each item. Previously imported content is marked so you can import just the missing parts.
- **Review transcripts** — Read the conversation by speaker, replace speaker names in bulk and use timestamps to find the original words.
- **Summarize one recording three ways** — Follow the conversation in order with speakers and timestamps, group scattered discussions by topic or choose “Chat Takeaways” for a first-person reflection. Each version is saved separately.
- **Organize and export** — Search for recordings and archive them when you’re done. Unarchiving restores each recording to its original folder. Transcripts export as TXT by default.

## Download and use

Download the ZIP for Macs with Apple silicon from [Releases](https://github.com/Leo-chi/mac-recorder/releases), unzip it and move `录音机.app` to Applications. Requires macOS 15 or later. This build uses an ad hoc signature and has not been notarized by Apple.

Transcription and summarization require an available model or service. Before using a cloud service, make sure the recording is appropriate to share with that provider.

## Project origins

Recorder is an extensive redesign of [Loofah](https://github.com/bart6114/loofah) 0.43.2. We independently maintain the Chinese interface, import workflow, summary templates and archiving features. Thanks to the original author and contributors. The app retains the original MIT license and copyright notices.
