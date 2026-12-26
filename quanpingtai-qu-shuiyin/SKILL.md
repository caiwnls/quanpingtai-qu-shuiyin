---
name: quanpingtai_qu_shuiyin
description: Build a video-downloader Space named "全平台去水印" in the user's own Muse — paste a TikTok, YouTube, Facebook, Bilibili, Instagram, X, or Douyin link to extract the original watermark-free video, with quality options up to 4K, delivered as an iPhone-ready MP4 (H.264 + AAC) that saves straight to the Photos library. Server-side yt-dlp + ffmpeg backend, 80MB max per video, public videos only. Use when the user asks to install or rebuild the 全平台去水印 tool from this package.
---

# 全平台去水印 — 视频链接下载工具

## 目的

用户粘贴 TikTok、YouTube、Facebook、Bilibili、Instagram、X 或抖音的视频链接 → 工具提取**无水印原视频**，可选画质，下载为可直接预览的 MP4，并存入下载历史方便重新下载。

工具以 **fullstack Space** 形式运行在用户自己的 Muse 里（有自己的后端和数据库）。每个安装者都有自己的一份，历史为空，运行在自己的账号下。

## 收到这个包的 Muse 要做的事

当用户发来这个仓库链接并要求安装/建造全平台去水印时：

1. 创建一个新的 **fullstack** web artifact：
   - 显示名称，逐字准确：`全平台去水印`
   - 建议 slug：`quanpingtai-qu-shuiyin`
   - 声明公开 web 读取能力，不需要任何 connector。
2. 按下面的界面、功能和硬规则建造。
3. 用一个真实公开链接验证（见验证部分）后再交付。

## 界面（原文照用）

- 大标题：**全平台**（黑色粗体）+ **去水印**（红色），同一行。
- 标题下介绍，原文：`粘贴链接就能提取原视频——无水印，可选最高画质。`
- 平台标签行：`TikTok` `YouTube` `Facebook` `Bilibili` `Instagram` `X` `DouYin`
- 链接输入框，占位文字原文：`粘贴链接...`
- 两个并排按钮：`粘贴链接`（从剪贴板粘贴）和红色按钮 `Save →`
- 解析后：结果卡片含封面图、标题、作者/频道、时长，以及画质单选列表，下载前可选。
- 历史区，标题原文：`下载历史`
  - 空状态原文：`还没有下载过视频，粘贴第一个链接试试。`
  - 每项含：封面、标题、文件大小、`保存 MP4`、`重新下载`、`删除` 按钮。
- 页脚原文：`由 yt-dlp + ffmpeg 驱动 · 单个视频最大 80MB · 只下载公开视频。`
- 界面语言：中文 / English 可切换，页面底部有语言选择（中文 / English），切换后全部文字和报错语言同步，选择保存到下次打开。英文标题：Snap Video（黑）+ No Watermark（红），介绍：Paste a link to extract the original video — watermark-free, up to 4K.，按钮：Paste link / Save →，历史：Download history。
- iPhone 优先（mobile-first），不横向溢出。

## 后端

- 用 **yt-dlp** 解析链接：标题、作者、封面、时长和格式列表（从低到高，源有则最高 4K）。
- **解析前规范化 URL：**
  - 跟随官方短链（`b23.tv`、`vm.tiktok.com`、`vt.tiktok.com`、Facebook 分享链、抖音短链）到真实地址。
  - 去掉 Bilibili URL 的语言前缀：`bilibili.com/<locale>/video/…` → `bilibili.com/video/…`，否则 yt-dlp 识别不了。
  - 去掉 tracking 参数（`spm_id_from`、`vd_source`、`utm_*` 等），保留必需参数。
- 下载选定格式；必要时用 **ffmpeg** 转码/合并为 MP4（H.264 + AAC），保证 iPhone 相册可存。
- 单个视频最大 **80MB**；超限时明确报错并建议降低画质。
- 只支持**公开视频**；私密/需登录的视频报真实原因，不报笼统错误。
- yt-dlp 在运行时丢失时自动重新安装自愈。
- 下载历史存入 Space 数据库：封面、标题、大小、文件引用，支持重新下载和删除。

## 硬规则

- 报错说真实原因：私密视频、平台拦截、文件过大、链接无效，分别说明。
- 不绕过付费墙、不下载私密内容、不处理 DRM 内容。
- 不把用户链接发给第三方下载站；全部在用户自己的 Space 后端处理。
- 抖音链接要尝试解析；若平台拦截，明确告诉用户被拦截，而不是假装成功。

## 验证

交付前用至少一个真实公开链接（如公开 TikTok 或 YouTube 短视频）完整走一遍：粘贴 → 解析出标题/封面/画质 → 下载 MP4 → 历史里出现记录。验证通过才交付，并告诉用户验证用的链接和结果。

## 限制

- 公开视频 only，80MB 上限。
- 短视频效果最好；长视频高画质可能要降画质。
- Bilibili CDN 可能拦截部分服务器 IP。
